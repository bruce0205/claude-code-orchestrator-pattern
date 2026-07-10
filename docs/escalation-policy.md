# Escalation Policy

所有 agent 共用這套規則。目的：卡關時該往哪裡送、送之前要不要先重試、送的時候要附什麼資訊，全部標準化，避免每個 agent 自己土法煉鋼、也避免動不動就跳去最貴的 model。

## 兩種升級，不要混為一談

**Lateral handoff（平行轉交，不算升級）**
同一成本層級之間的交接，例如 code-reviewer 發現問題退回 backend-builder 修，或 backend-builder 發現其實是前端傳錯資料格式，轉給 frontend-builder。這不消耗升級額度，是正常工作流程的一部分。

**Vertical escalation（垂直升級，成本會跳一級）**
往更貴的 model 送。這才是需要節制的動作，必須符合下面的觸發條件跟重試次數才能做。

## 升級階梯

```
Explore / polish (haiku)
    │  任務超出唯讀搜尋或機械式修飾範圍
    ▼
backend-builder / frontend-builder / devops-engineer / test-engineer / code-reviewer (sonnet)
    │  觸發條件 A：同一問題重試 2 次仍失敗
    │  觸發條件 B：任務本質是架構/介面設計決策，不是實作細節
    ▼
architect (opus)
    │  觸發條件：架構規格已經明確，但實作端反覆失敗，問題疑似不是設計錯誤
    │  而是根因不明（間歇性、難重現、跨多檔案）
    ▼
deep-reasoner (fable)
    │  觸發條件：已排除設計問題，純技術根因調查，且前面至少一個 agent
    │  已明確回報「無法解決」並附上已嘗試清單
    ▼
人類（停止升級，回報給使用者）
```

## 重試次數規則

- haiku / sonnet 層 agent：同一任務最多重試 **2 次**才能升級，重試方式與原本方式不同（不要用同樣的做法重試第三次）
- architect：不是重試型工作，一次沒把規格定清楚就該直接承認「需要更多資訊」，回報給主線程要求澄清，而不是升級給 deep-reasoner
- deep-reasoner：是升級階梯的終點，本身失敗不再往上升級，而是停下來完整回報調查過程，交還給人類判斷

## 每次升級都要附的標準回報格式

任何 agent 要升級時，回報必須包含：

```markdown
## 升級回報

**任務目標**：（原始需求一句話）
**已嘗試方法**：
1. 方法 A → 結果／為何失敗
2. 方法 B → 結果／為何失敗
**已排除的可能性**：（哪些假設已經驗證是錯的，避免下一個 agent 重複做）
**建議升級對象**：architect / deep-reasoner / 人類
**建議理由**：（為什麼判斷是設計問題 vs 根因不明的技術問題）
```

沒有這份回報，接手的 agent（尤其是 deep-reasoner）等於要花 token 重新摸索一次，等同浪費了升級的成本優勢。

## De-escalation：解決後要往下放，不要停在高成本層

architect 或 deep-reasoner 找到根因/規格後，**實作工作要交回 sonnet 層執行**，不要自己動手做完整實作——architect 本來就沒有 Edit 權限、deep-reasoner 雖然有全部工具，但常規實作不需要它的推理深度。這一條寫進交接指令裡：「根因/規格已確認，請 backend-builder（或對應 agent）依此執行」。

## 停損點

deep-reasoner 也解不出來時，不再往上升級（沒有更高一層了），改成：
1. 完整列出已驗證排除的假設
2. 列出還沒驗證、但因為需要人類決策（例如「這是不是預期行為」「要不要接受這個效能上限」）而卡住的問題
3. 明確要求人類介入，不要無限重試消耗成本