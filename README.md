# RabbitMQ in Practice · 課程導覽

課程以章節編號整理講義、Java 範例與操作筆記。從 [課程投影片](2%20-%20Slides%20and%20Code%20Download/RabbitMQ%2Bat%2BUdemy.pdf) 開始，或依下表選讀。

| 章節 | 主題與範例 |
| --- | --- |
| 23–24 | [RPC 請求與回應](23%20-%20Patterns%20RPC%20-%20Remote%20Procedure%20Call%20Hands%20On/RPCExample.java) · [一致性雜湊交換器](24%20-%20Custom%20Exchanges%20-%20Consistent%20Hash%20Exchange/) |
| 27 | 比較 [交易](27%20-%20Data%20safety%20-%20Transactions%20%26%20Publisher%20Confirms/TransactionsExample.java) 與 [發布確認](27%20-%20Data%20safety%20-%20Transactions%20%26%20Publisher%20Confirms/PublisherConfirmsExample.java) |
| 30–31 | [Lazy Queue](30%20-%20Lazy%20queues%20-%20memory%20optimization/LazyQueueExample.java) · [優先佇列](31%20-%20Priority%20Queues/PriorityQueueExample2.java) |
| 44–46 | [效能測試筆記](44%20-%20PerfTest%20Hands%20On/PerformanceTestSamples.txt) · [監控指標](46%20-%20Collecting%20metrics/) |

## 第 23 章的請求與回覆如何配對？

假設 [RPCExample.java](23%20-%20Patterns%20RPC%20-%20Remote%20Procedure%20Call%20Hands%20On/RPCExample.java) 的客戶端呼叫 `call(7)`，用 `C1` 代稱本次產生的 UUID、`Q1` 代稱專用回覆佇列。

1. 客戶端送出內容 `7`，在訊息屬性填入 `replyTo = Q1` 和 `correlationId = C1`。
2. 服務端執行 `dofun(7)`，把 `7 + 7 = 14` 送回 Q1，並沿用 C1。
3. 客戶端只把識別碼相符的回覆放進容量為 1 的佇列，`response.take()` 取得結果後取消消費者。

比對紀錄時要留意，服務端標成「correlation ID」的那一行實際印的是 `getDeliveryTag()`。依 [RabbitMQ 的 RPC 範例](https://www.rabbitmq.com/tutorials/tutorial-six-java)，跨請求與回覆應核對 `getCorrelationId()`，才能追到相同的 C1。

各章保留課堂使用的設定與工具版本。部分叢集練習包含 Windows 批次檔，請先核對環境，只在隔離的練習叢集操作。

本倉庫是 [bigdotsoftware/RabbitMQ-In-Practice](https://github.com/bigdotsoftware/RabbitMQ-In-Practice) 的 fork。
