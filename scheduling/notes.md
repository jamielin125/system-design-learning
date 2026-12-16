# 分散式排程

互動網頁：[index.html](index.html)。三個模擬器（重複觸發、錯過的排程、執行重疊），加上實作方式對照。

## 全貌

單台機器上，排程只是一行 crontab。部署成多台、遇到停機、執行時間又不固定時，會碰到三個問題：

| 問題 | 例子 | 要決定的事 |
|---|---|---|
| 重複觸發 | 三台機器各跑一次報表 | 誰負責觸發、重複了怎麼擋 |
| 錯過的排程 | 排程器停機 4 小時 | 恢復後補幾次 |
| 執行重疊 | 上一次還沒跑完，下一次就到了 | Allow／Forbid／Replace |

核心原則：**排程器只負責「到時間就放一個 job」**，執行、重試、DLQ 都交給佇列（見 [job-queue](../job-queue/notes.md)）。

---

## 分散式鎖和唯一鍵去重差在哪？

**一句話**：鎖在動作**之前**問「我可以做嗎」，去重在寫入的**那一刻**問「這筆已經存在嗎」。

正常情況結果一樣，差別在出錯時：

| 情況 | 分散式鎖 | 唯一鍵去重 |
|---|---|---|
| 搶到的那台在放 job 前當機 | **漏掉**：其他台看到鎖被拿走就放棄 | 沒影響：其他台照樣寫入 |
| 某台時鐘慢、很晚才觸發 | 鎖 TTL 過期後會重複 | 紀錄還在就擋得住 |
| 能保護什麼 | 任何動作 | 只能保護「寫入一筆有唯一鍵的資料」 |
| 對應的概念 | 互斥 | 冪等 |

鎖會漏掉，是因為「拿鎖」和「放 job」又是兩個系統的兩次寫入（dual write）。去重把檢查和寫入合成一個原子操作。

```js
// 去重：jobId 固定為「名稱 + 排程時間」
// BullMQ 的自訂 jobId 不能含「:」，ISO 時間字串裡就有冒號，所以用 epoch 毫秒
await queue.add('report', { scheduledAt }, { jobId: `report-${scheduledAt.getTime()}` })
```

```sql
INSERT INTO jobs (dedupe_key, payload) VALUES ('report:2026-12-16T02:00', '{}')
ON CONFLICT (dedupe_key) DO NOTHING;
```

注意：BullMQ 只在原本的 job 還存在時才擋得住。設了 `removeOnComplete` 立刻刪掉的話，晚到的機器會再放一次。

前端類比：鎖像送出後 disable 按鈕（重整就沒了）；去重像後端用 idempotency key 擋重複訂單。

**為什麼重要**：排程觸發的場景，去重比鎖少一個系統、也沒有「搶到鎖就當機」的洞。

**我原本以為**：兩個是同一件事的不同寫法。

---

## 為什麼去重和執行鎖要一起用？

**一句話**：去重保證「同一個排程時間只有一個 job」，鎖保證「同一時間只有一個在執行」。02:00 和 02:10 是兩個不同的 jobId，去重不會（也不該）擋它們重疊。

| 情況 | 只用去重 | 只用執行鎖 | 兩個一起 |
|---|---|---|---|
| 三台都觸發了 02:00 | ✓ | ✗ 依序跑 3 次 | ✓ |
| 02:00 沒跑完，02:10 到了 | ✗ 同時跑 | ✓ | ✓ |

三層保護各管一件事：

| 層 | key | 保證什麼 |
|---|---|---|
| 去重 | `report-<排程時間>` | 每個排程時間只有一個 job |
| 佇列的鎖 | `lock:{jobId}` | 同一個 job 只有一個 worker |
| 執行鎖 | `running:report` | 同一個排程的不同次執行不同時跑 |

**執行鎖不一定要**：只有「執行時間可能超過間隔」而且「同時跑會互相干擾」兩個條件都成立時才需要。

**我原本以為**：去重就已經防住重複了，不懂為什麼還要鎖。

---

## 三個問題的結論（模擬器裡看得到的）

**重複觸發**：單點觸發（k8s CronJob、EventBridge Scheduler）＋唯一鍵去重當最後一道保險。Leader election 在 leader 當機到租約過期之間觸發的排程可能被漏掉。

**錯過的排程**：問「每一次執行處理的是自己那個時段，還是當下最新的資料？」

- 自己那個時段（每小時報表）→ 每一次都補，而且**要用排程時間（scheduledAt），不能用 now()**，否則四次補跑都處理同一個小時。
- 當下最新（同步庫存）→ 補一次就夠。k8s CronJob 只會補最近錯過的那一次。`startingDeadlineSeconds` 預設沒有期限；有設的話，超過期限就連那一次也不補。

**執行重疊**：

- Allow：互不相干的工作。
- Forbid：會改同一批資料的工作，最常用。注意 k8s 的 Forbid 不是純跳過：上一次結束後會依 `startingDeadlineSeconds` 判斷要不要補跑被擋掉的那次，而它預設沒有期限，所以常常是一結束就立刻補跑。要真的跳過得設這個值。
- Replace：只在意最新一次結果時。執行時間超過間隔就會一次都沒完成。

執行時間經常超過間隔時，要處理的是 job 本身或間隔，三種策略只是在選擇怎麼失敗。

---

## 補充：我沒問但該知道的

- **延遲任務和週期排程是兩件事**。「訂單 #42 在 30 分鐘後若未付款就取消」是延遲任務：一次性、綁定實體、數量多，放進佇列帶執行時間，不要為每筆訂單建一個 cron。不需要時（使用者付款了），最可靠的做法是 job 執行時先檢查訂單狀態，而不是去刪 job。
- **時區**：cron 預設用伺服器時區（通常 UTC）。有夏令時間的地區，春天某個時刻不存在、秋天某個時刻出現兩次；這時會跳過、補跑還是跑兩次，依實作而定（Linux cron 往前撥時立刻補跑、往回撥時避免重跑）。最省事的做法是排程本身用 UTC 寫。要注意的是：如果排程用本地時區，去重鍵改用 UTC 反而擋不住秋天那兩次，因為兩次本地 01:30 是兩個不同的 UTC 時刻。k8s CronJob 有 `spec.timeZone`，BullMQ 有 `tz`。
- **整點尖峰**：大家都寫 `0 0 * * *`，所有排程在同一秒觸發。錯開分鐘、加隨機延遲、靠 worker concurrency 讓佇列吸收尖峰。
- **最難發現的失敗是排程根本沒跑**。沒有錯誤、沒有 DLQ，要等人發現資料少了好幾天。解法是 dead man's switch：job 成功後送一個訊號，監控端在預期時間內沒收到就告警（Healthchecks.io、Cronitor 這類服務）。

## 進階閱讀

**先讀這些（文件）**

- [Kubernetes CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)：`concurrencyPolicy`、`startingDeadlineSeconds`、`timeZone`，以及它自己承認的限制（某些情況會觸發兩次或零次）。
- [BullMQ: Job Schedulers](https://docs.bullmq.io/guide/job-schedulers)：Redis 上的週期排程。
- [BullMQ: Job Ids](https://docs.bullmq.io/guide/jobs/job-ids)：用自訂 jobId 去重的行為。

**再讀這些（設計取捨）**

- [How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)（Martin Kleppmann）：為什麼單靠分散式鎖不夠安全，以及 fencing token 怎麼補上。
- [Is Redlock safe?](http://antirez.com/news/101)（antirez，Redis 作者）：對上一篇的回應。兩篇對照著讀，比只讀一邊更能理解鎖的邊界。
- 《Designing Data-Intensive Applications》第一版第 8 章：程序暫停（GC pause）時以為自己還持有鎖、時鐘不可信，這些是分散式排程出錯的根源。

**工具**

- [Healthchecks.io docs](https://healthchecks.io/docs/)：dead man's switch 怎麼運作，概念適用於任何監控工具。
