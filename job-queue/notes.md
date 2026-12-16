# Job Queue

互動網頁：[index.html](index.html)。切換 Redis／SQS／Postgres 三種實作，看 job 在一次成功、重試、DLQ、worker 當機、毒訊息五種情境下怎麼移動。

## 全貌

Job queue 把「不需要在這次 request 裡做完的事」移到 request 之外，交給別的程序之後再做。用在三種情況：太慢（轉檔、產 PDF）、會失敗要重試（打第三方 API）、要定時或延遲做。

```
[Producer] ──放入──▶ [Broker / Queue] ──取出──▶ [Worker × N]
(API server)          (Redis / SQS / DB)           (可獨立擴縮)
```

每一種實作都在做同一套狀態機：

```
pending ──取出並上鎖──▶ running ──成功──▶ done
   ▲                      │
   │                      ├─ 失敗，還能重試 → 等 backoff ─┐
   │                      ├─ 失敗，次數用完 → dead（DLQ）  │
   │                      └─ 鎖過期（worker 當機）─────────┤
   └──────────────────────────────────────────────────┘
```

前端對照：event loop 的 task queue（但要跨機器、要持久化）、`fetch` 失敗自己 retry（改由 broker 統一管）、`setTimeout`（要撐過重新部署）。

---

## Redis、SQS、DB 怎麼選？

**一句話**：先看手上已經有什麼，再看量和功能。

| | Redis（BullMQ） | SQS | Postgres |
|---|---|---|---|
| 最大優勢 | 快、功能多 | 不用維運、量再大都撐得住 | 可以跟業務資料寫在同一個 transaction |
| 主要弱點 | 資料在記憶體，沒開 AOF 的話重啟會遺失最近一次快照之後的 job | 延遲最多 15 分鐘、標準佇列會重複投遞 | 量大時輪詢給 DB 帶來負擔 |

- 量不大、已經有 Postgres → DB，少一個會壞的元件。
- Node 專案、需要延遲或優先權 → Redis + BullMQ。
- 在 AWS、量大或不想維運 → SQS。

**為什麼重要**：選錯不會馬上壞，但會在量大或出事時才發現少了某個保證。

**我原本以為**：三個是同一種東西的不同品牌，選哪個差不多。

---

## 冪等：為什麼同一個 job 跑兩次，結果要跟跑一次一樣？

**一句話**：「做完」和「回報做完（ack）」是兩個步驟，中間一定有空隙；worker 在空隙裡當機，job 就會重跑。這個空隙沒辦法消除。

會讓 job 跑兩次的情境：晚回 ack（超過 visibility timeout）、做完後 ack 前當機、ack 在網路上遺失、producer 不確定放進去沒有又放一次、SQS 標準佇列本身就可能重複投遞。

所以系統只能保證「至少一次」，冪等把它變成「效果上剛好一次」。

**為什麼重要**：寄信、扣款這類有副作用的動作，重跑一次就是使用者收到兩封信、被扣兩次款。

**怎麼做**（網頁底部有程式碼）：

- 副作用是 DB 寫入：把「記錄做過了」和寫入放在同一個 transaction。
- 副作用是外部呼叫（寄信、金流）：優先用對方的 idempotency key；沒有的話先做、成功後才記錄，接受極小機率的重複。
- **不要「先記錄再做」外部呼叫**：紀錄 commit 之後、真的寄出之前當機，重跑會以為做過了，信永遠寄不出去。這是把「至少一次」變成了「最多一次」。

**我原本以為**：只有 worker 晚回 ack 才會重跑。

---

## 順序：全域有序和實體內有序差在哪？

**一句話**：全域有序是所有 job 排成一列，只能一個 worker 處理；實體內有序只保證同一個使用者的 job 有順序，不同使用者之間可以平行處理。

做法是 `hash(userId) % 分區數` 決定 job 進哪個分區，每個分區只有一個 worker 依序處理。Kafka 就是這個模型。

**為什麼重要**：A 改暱稱兩次，平行處理時第二次可能先完成，最後存到的是第一次的值。但 A 和 B 誰先誰後沒人在意，真的需要全域有序的情況很少。

**我原本以為**：「同一個使用者進同一個分區」看不出在解決什麼問題。

---

## Heartbeat 是什麼？

**一句話**：worker 在執行期間定期告訴 broker「我還活著」，broker 收到就把鎖（visibility timeout）往後延。

它解決的兩難：timeout 設短，長任務會被當成死掉、交給第二個 worker；timeout 設長，worker 真的死了要等很久才有人接手。Heartbeat 讓「跑很久」和「死了很快被發現」同時成立。

- BullMQ 自動續期（lock renewal）。
- SQS 要自己呼叫 `ChangeMessageVisibility`。上限是從第一次收到訊息起 12 小時，續期不會重置這個上限。
- Postgres 自己 `UPDATE locked_until`。

**為什麼重要**：沒有它，長任務只能在「重複執行」和「當機後等很久」之間選一個。

**我原本以為**：不知道這是什麼。前端類比是 WebSocket 的 ping/pong。

---

## 為什麼檔案格式壞掉不重試？

**一句話**：重試只對「下一次可能會不一樣」的錯誤有用。壞掉的檔案每次讀到的都是同樣的 bytes。

| 暫時性錯誤 | 永久性錯誤 |
|---|---|
| 網路逾時、503、被 rate limit | 格式壞掉、參數不合法、資料不存在 |
| 重試加 backoff | 直接標 failed |

永久性錯誤也重試的代價：使用者多等好幾分鐘才知道失敗、浪費 worker、retry 數字膨脹淹沒真正的問題。

**為什麼重要**：跟前端處理 HTTP status 是同一套判準：400 不重試、503 可以重試、429 看 `Retry-After`。

**我原本以為**：失敗就應該重試，多試幾次總比不試好。

---

## Redis、SQS、DB 各自怎麼實作佇列？

**一句話**：三者實作同一套狀態機，差別在每一步由誰負責。越往 DB 那邊，越多細節要自己寫。

| 步驟 | Redis | SQS | Postgres |
|---|---|---|---|
| 放進去 | `LPUSH q:wait` | `SendMessage` | `INSERT` |
| 取出並上鎖 | `BLMOVE` + `SET lock PX` | `ReceiveMessage` | `UPDATE … WHERE id = (SELECT … FOR UPDATE SKIP LOCKED)` |
| Heartbeat | `PEXPIRE lock` | `ChangeMessageVisibility` | `UPDATE locked_until` |
| Ack | `LREM` + `DEL lock` | `DeleteMessage` | `UPDATE status = 'done'` |
| Backoff | `ZADD q:delayed` | 改 visibility timeout | 改 `run_at` |
| 當機回收 | 背景程序檢查鎖 | 自動 | 背景程序檢查 `locked_until` |
| DLQ | 另一個 ZSET（failed） | 另一個 queue | `status = 'dead'` |

幾個關鍵細節：

- `BLMOVE` 是原子操作，兩個 worker 不會拿到同一個 job。
- SQS 沒有「失敗」API，**不刪除訊息就等於宣告失敗**。
- `SKIP LOCKED` 讓每個 worker 跳過別人鎖住的列，十個 worker 同時查也各拿各的。
- Postgres 的延遲和 backoff 都用 `run_at` 表示，時間沒到就選不到。

**我原本以為**：三種的實作原理完全不同。

---

## 上鎖是為了防止 job 被重複執行嗎？

**一句話**：對，但它防的不是「兩個 worker 同時取走同一個 job」（那是 `BLMOVE` 的原子性），而是「worker 還在做，回收程序卻把 job 交給別人」。

`q:active` 只記錄「job 被取走了」，看不出取走它的 worker 活不活著。鎖是存活證明：

```
job 在 active，鎖還在    → 有人在做，不要動
job 在 active，鎖不見了  → worker 停止續期了，可以回收
```

鎖的值寫 `worker-A` 還有第二個用途：ack 時確認 job 還屬於自己。卡住太久的舊 worker 醒來想 ack，會發現鎖已經不是自己的。這個確認要跟續期、刪鎖在同一個原子操作裡做（Redis 用 Lua 比對值再動作；Postgres 在 `UPDATE` 加 `AND locked_by = 'worker-A'`），分兩步做的話，中間鎖可能已經換人。

**為什麼重要**：沒有鎖，回收程序只能「從不回收」或「超過固定時間就回收」，兩個都錯。

**我原本以為**：鎖就是用來防止同時取走的。

---

## Worker 當機只救回了 job，那 worker 本身呢？

**一句話**：佇列只負責把 job 救回來。worker 本身由部署平台重啟（k8s、ECS、pm2），再加上監控告警。

實務上還要做三件事：

1. **Graceful shutdown**：部署時收到 SIGTERM，停止取新 job，手上的做完或主動放回佇列，不要依賴鎖過期。
2. **防毒訊息（poison message）**：某個 job 每次都把 worker 弄垮，它會永遠在 worker 之間輪流，因為 worker 每次都來不及執行「判斷要不要重試」的程式碼。所以**當機也要算一次**，到上限就進 DLQ。三種實作的做法：
   - BullMQ：用另一個計數器 `stalledCounter` 算 job 被回收幾次，超過 `maxStalledCount`（預設 1，第二次被回收就判失敗）就移進 failed。一般的 `attemptsMade` 是在失敗時才加，不會算到當機。
   - SQS：`ApproximateReceiveCount` 在每次 receive 時就加 1，超過 `maxReceiveCount` 時由 SQS 搬進 DLQ。
   - Postgres：取出那行 `UPDATE` 就 `attempts = attempts + 1`，回收程序看到次數到上限就改成 `dead`。
3. **做到一半的副作用**：靠冪等處理，佇列幫不上忙。

**為什麼重要**：毒訊息會讓所有 worker 輪流 crash loop，看起來像整個系統掛了。

**我原本以為**：鎖過期、job 被回收，當機的問題就處理完了。

---

## 「job 跟業務資料寫在同一個 transaction」是什麼意思？

**一句話**：寫訂單和放 job 是兩個動作。用 Redis/SQS 時兩者在不同系統，中間掛掉就會「訂單在、job 不在」或反過來；用 Postgres 當佇列時可以包成一個 transaction，要嘛都成功、要嘛都失敗。

這個問題叫 **dual write**。兩種順序都會出錯：

- 先寫訂單再放 job → 中間掛掉，使用者付了錢收不到確認信。
- 先放 job 再寫訂單 → 訂單寫入失敗，worker 拿到一個查不到訂單的 job。

**為什麼重要**：這種錯誤沒有任何錯誤紀錄，job 就是靜靜地不存在。

**我原本以為**：看不懂為什麼 Redis 和 SQS「做不到」。

---

## Outbox pattern 就是用一張表做到這個保證嗎？

**一句話**：對，但保證來自資料庫的 transaction，outbox 表只是把「要放一個 job」記在同一個資料庫，讓它能跟訂單一起 commit。

```
1. 同一個 transaction：寫 orders ＋ 寫 outbox
2. 轉送程序：讀 outbox → 送進 Redis/SQS → 成功才標記已送出
```

第 2 步是「至少一次」，可能重複、不會遺失，重複的由冪等處理。outbox 表本身就是一個用 DB 實作的小佇列，負責第一段。轉送也可以改讀資料庫變更紀錄（CDC，例如 Debezium 讀 Postgres WAL）。

**我原本以為**：Redis/SQS 就是沒辦法做到這個保證，只能接受。

---

## 補充：我沒問但該知道的

- **要監控「最老的 job 等了多久」，不只看佇列深度**。深度 1000 但每秒消化 500 沒事，深度 10 但卡了一小時就有事。SQS 的指標叫 `ApproximateAgeOfOldestMessage`。
- **Backoff 要加 jitter**。一批 job 同時失敗、同樣的間隔重試，會在同一秒再次打向下游。加隨機值把它們錯開。
- **Exactly-once 有適用範圍**。Kafka 的 exactly-once 預設只在 Kafka 內部成立（讀 Kafka、寫 Kafka）。worker 去呼叫外部 API、寫外部資料庫時，除非外部系統配合（例如輸出和 offset 寫在同一個 transaction），否則又回到「至少一次＋冪等」。
- **Backpressure**：佇列堆積時要決定 producer 怎麼辦（拒收、降級、告警），不能無限堆積。佇列吸收得了尖峰，吸收不了「長期處理量不足」。
- **大 payload 不要塞進佇列**。SQS 訊息有大小上限，Redis 吃記憶體。檔案放 S3，job 只帶路徑。
- **Workflow engine（Temporal、Step Functions）**：多步驟流程（扣庫存 → 付款 → 通知）中間任一步失敗要補償時，自己用佇列串會很痛苦，這時才需要它。

## 進階閱讀

**先讀這些（文件，有具體機制）**

- [Amazon SQS visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)：visibility timeout 講得最清楚的一份文件。
- [Amazon SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)：redrive policy 怎麼設定。
- [BullMQ: Stalled jobs](https://docs.bullmq.io/guide/workers/stalled-jobs)：Redis 版的鎖過期與回收。`maxStalledCount` 的預設值這頁沒寫，要看 API 文件的 WorkerOptions。
- [PostgreSQL SELECT（The Locking Clause 一節）](https://www.postgresql.org/docs/current/sql-select.html)：`FOR UPDATE SKIP LOCKED` 的官方說明。

**再讀這些（設計取捨）**

- [Designing robust and predictable APIs with idempotency](https://stripe.com/blog/idempotency)（Stripe）：idempotency key 的經典說明。
- [Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html)（microservices.io）：outbox pattern 的標準描述。
- [Transactionally Staged Job Drains in Postgres](https://brandur.org/job-drain)（brandur）：outbox 在 Postgres 上的實際做法。
- [Postgres Job Queues & Failure By MVCC](https://brandur.org/postgres-queues)（brandur）：用 Postgres 當佇列的陷阱，量大時會出什麼事。
- [Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)（AWS Architecture Blog）：為什麼要加 jitter，有模擬圖。
- [Avoiding insurmountable queue backlogs](https://aws.amazon.com/builders-library/avoiding-insurmountable-queue-backlogs/)（AWS Builders' Library）：佇列堆積之後怎麼救、怎麼預防。

**真實案例**

- [Scaling Slack's Job Queue](https://slack.engineering/scaling-slacks-job-queue/)（Slack Engineering）：Redis 佇列在大規模下出事，後來怎麼在前面加上 Kafka。

**工具**

- [pg-boss](https://github.com/timgit/pg-boss)：Node 的 Postgres 佇列函式庫，原始碼可以拿來對照網頁上的 SQL。
- [Debezium PostgreSQL connector](https://debezium.io/documentation/reference/stable/connectors/postgresql.html)：用 CDC 實作 outbox 轉送。
- [Temporal](https://docs.temporal.io/)：多步驟流程需要補償時的 workflow engine。
