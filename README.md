# System Design Learning

從前端工程師的角度學系統設計。每個主題一個資料夾，裡面有兩樣東西：

- `notes.md`：用我自己問過的問題當骨架的筆記。
- `index.html`：互動模擬器，用瀏覽器直接打開就能操作。

## 主題

| 主題 | 筆記 | 互動網頁 | 狀態 |
|---|---|---|---|
| Job Queue | [notes](job-queue/notes.md) | [index.html](job-queue/index.html) | 2026-12-16 初版 |
| 分散式排程 | [notes](scheduling/notes.md) | [index.html](scheduling/index.html) | 2026-12-16 初版 |
| Feed 動態牆 | [notes](feed/notes.md) | [index.html](feed/index.html) | 2026-12-23 初版 |

## 怎麼打開互動網頁

- **本機**：直接用瀏覽器打開 `index.html`。網頁只從 Google Fonts 載入字型，其餘都寫在檔案裡；離線時字型會換成系統字型，功能不受影響。
- **GitHub Pages**：repo 設定裡開啟 Pages（來源選 `main` 分支根目錄），網址會是 `https://<帳號>.github.io/system-design-learning/job-queue/`。public repo 免費；private repo 要付費方案才能開 Pages。

## 筆記格式

每個問題寫三件事：

```markdown
## 問題

**一句話**：結論。

**為什麼重要**：不懂這個會出什麼事。

**我原本以為**：被修正之前的理解。
```

「我原本以為」最有價值：重讀時能直接想起當時卡在哪裡。初版筆記裡這一行是從問題推測的，讀過後改成自己的話。

## 主題之間共用的觀念

學完這幾個主題，反覆出現的其實只有幾件事：

1. **分散式系統只能保證「至少一次」**。做完和回報做完之間一定有空隙，所以每個會重跑的東西都要冪等。
2. **兩個系統的兩次寫入，中間一定可能停在一半**（dual write）。拿鎖再放 job、寫 DB 再放 Redis 都是這個問題。解法是讓它變成一次寫入（transaction、唯一鍵），或接受重複再用冪等處理。
3. **「還活著」要靠持續的訊號證明**。heartbeat、會過期的鎖、leader 的租約，都是同一個做法：停止續期，就推定它死了。推定不等於確定：GC 暫停或網路斷線的程序其實還活著，醒來後會以為自己還持有鎖。所以寫入的那一端還要檢查持有者（Postgres 的 `locked_by` 條件、Redis 用 Lua 比對值、Kleppmann 文章裡的 fencing token）。
4. **重試只對「下一次可能不一樣」的錯誤有用**。
5. **把成本從使用者在等的那一邊，搬到背景可以排隊的那一邊**。Feed 的推（fan-out on write）、job queue 把慢的事移出 request，都是同一個判斷；搬過去的工作量沒有變少，所以背景那一邊要能重試、要冪等、要監控堆積。

## 進階閱讀（跨主題）

- [Designing Data-Intensive Applications](https://dataintensive.net/)（Martin Kleppmann）。下面是第一版的章號，第二版章節有重排。
  - 第 8 章〈The Trouble with Distributed Systems〉：為什麼不能相信時鐘、為什麼程序會「以為自己還持有鎖」。
  - 第 11 章〈Stream Processing〉：queue 和 log（Kafka）的差別、投遞語意。
- [AWS Builders' Library: Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)：Amazon 自己怎麼設計重試。
- [How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)（Martin Kleppmann）與 Redis 作者的回應 [Is Redlock safe?](http://antirez.com/news/101)：兩篇一起讀，看分散式鎖到底能保證什麼。
