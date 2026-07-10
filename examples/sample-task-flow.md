# Sample Task Flow

這份文件用實際任務展示 orchestrator 如何判斷路由、如何交接，以及何時需要升級。重點不是讓每個任務都跑完所有 agent，而是讓任務只經過必要角色。

## 閱讀方式

- `Orchestrator`：主線程，負責理解需求、拆解工作、彙整結果。
- `Explore`：唯讀搜尋與定位，不負責設計或修改。
- `architect`：需求模糊或跨模組取捨時，先產出規格。
- `backend-builder`、`frontend-builder`、`devops-engineer`：依任務類型實作。
- `test-engineer`：補測試或修復失敗測試。
- `code-reviewer`：合併或部署前做唯讀審查。
- `polish`：低風險收尾，例如命名、格式與註解。
- `deep-reasoner`：只有其他 agent 已明確失敗並附上升級回報時才使用。

## 範例 1：明確的後端 API

**使用者需求**

> 幫我新增 `POST /api/orders`，建立訂單後回傳訂單編號，並補測試。

**Orchestrator 判斷**

- 需求已經明確，不需要先找 `architect`。
- 需要先理解現有 API 與測試慣例，所以先派 `Explore`。
- 實作屬於後端工作，交給 `backend-builder`。
- 使用者明確要求補測試，實作後交給 `test-engineer`。
- 合併前交給 `code-reviewer` 檢查風險。

**路由流程**

```mermaid
flowchart LR
    U[User] --> O[Orchestrator]
    O --> EX[Explore]
    EX --> O
    O --> BE[backend-builder]
    BE --> O
    O --> TE[test-engineer]
    TE --> O
    O --> CR[code-reviewer]
    CR --> O
    O --> U
```

**交接摘要範例**

```markdown
## backend-builder 任務

目標：新增 `POST /api/orders`。

已知脈絡：
- `Explore` 找到現有 API 位於 `app/api/*/route.ts`。
- 測試慣例位於 `__tests__/api/*.test.ts`。
- 現有 response 格式為 `{ data, error }`。

完成條件：
- 建立訂單成功時回傳 `201` 與訂單編號。
- 驗證必要欄位。
- 不修改前端與部署設定。
```

**最終回報重點**

- 實作了哪些檔案。
- 測試新增了哪些情境。
- `code-reviewer` 是否仍有阻塞問題。

## 範例 2：跨前後端功能且需求不完整

**使用者需求**

> 幫會員中心加上「取消訂閱」功能。

**Orchestrator 判斷**

- 需求涉及前端 UI、後端 API、資料狀態與可能的付款供應商邏輯。
- 「取消訂閱」的業務規則不明確，例如立即取消或週期結束取消。
- 先派 `architect` 定義介面與行為，再分派實作。

**路由流程**

```mermaid
flowchart LR
    U[User] --> O[Orchestrator]
    O --> AR[architect]
    AR --> O
    O --> BE[backend-builder]
    O --> FE[frontend-builder]
    BE --> O
    FE --> O
    O --> TE[test-engineer]
    TE --> O
    O --> CR[code-reviewer]
    CR --> O
    O --> U
```

**architect 輸出摘要範例**

```markdown
## 規格摘要

取消策略：
- 預設採用「週期結束取消」，避免使用者立即失去已付費權益。

後端介面：
- `POST /api/billing/subscription/cancel`
- Request：`{ reason?: string }`
- Response：`{ subscriptionStatus, cancelAtPeriodEnd }`

前端行為：
- 在會員中心顯示取消訂閱按鈕。
- 點擊後顯示確認 dialog。
- 成功後更新訂閱狀態，不直接登出使用者。

測試重點：
- 已取消訂閱不可重複取消。
- 付款供應商失敗時要保留原狀態。
```

**後續分派**

- `backend-builder` 依規格實作 API 與狀態更新。
- `frontend-builder` 依規格實作 UI 與互動。
- `test-engineer` 補後端狀態測試與前端互動測試。
- `code-reviewer` 檢查付款狀態一致性與錯誤處理。

## 範例 3：部署失敗排查

**使用者需求**

> Cloud Run 部署失敗，幫我找原因並修好。

**Orchestrator 判斷**

- 任務明確屬於部署與基礎設施。
- 可先派 `Explore` 定位 Dockerfile、Cloud Build、部署腳本與錯誤 log 相關檔案。
- 實際排查與修正交給 `devops-engineer`。
- 若修正後會影響 build 行為，再交給 `code-reviewer` 做最後確認。

**路由流程**

```mermaid
flowchart LR
    U[User] --> O[Orchestrator]
    O --> EX[Explore]
    EX --> O
    O --> DO[devops-engineer]
    DO --> O
    O --> CR[code-reviewer]
    CR --> O
    O --> U
```

**devops-engineer 任務摘要範例**

```markdown
## devops-engineer 任務

目標：修復 Cloud Run 部署失敗。

已知脈絡：
- `Explore` 找到部署設定在 `cloudbuild.yaml` 與 `Dockerfile`。
- 錯誤訊息顯示 container 未監聽 `$PORT`。

完成條件：
- 修正 container 啟動指令或應用程式監聽 port。
- 本機 build 可通過。
- 不更動 Secrets、IAM 或 production 資源，除非使用者明確確認。
```

## 範例 4：疑難 bug 升級

**使用者需求**

> 偶爾 checkout 會重複扣款，但本機重現不了。

**Orchestrator 判斷**

- 問題可能跨前端重試、後端 idempotency、付款供應商 webhook 與資料庫 transaction。
- 先派 `architect` 判斷應有的資料流與一致性邊界。
- 實作端若依規格排查 2 次仍失敗，才允許升級到 `deep-reasoner`。

**路由流程**

```mermaid
flowchart LR
    U[User] --> O[Orchestrator]
    O --> AR[architect]
    AR --> O
    O --> BE[backend-builder]
    BE --> O
    O --> DR[deep-reasoner]
    DR --> O
    O --> BE2[backend-builder]
    BE2 --> O
    O --> TE[test-engineer]
    TE --> O
    O --> CR[code-reviewer]
    CR --> O
    O --> U
```

**升級回報範例**

```markdown
## 升級回報

**任務目標**：找出 checkout 偶發重複扣款的根因。

**已嘗試方法**：
1. 檢查後端 checkout API 是否重複呼叫付款 provider → log 顯示同一 `requestId` 只呼叫一次。
2. 檢查 webhook 是否重複建立訂單 → 發現 webhook 可能重送，但目前缺少 event id 去重。

**已排除的可能性**：
- 前端按鈕連點不是主要原因，因為後端已經記錄相同 session 只建立一次 checkout。
- 資料庫 transaction 失敗重試沒有造成重複扣款，重複發生在 webhook 到達後。

**建議升級對象**：deep-reasoner

**建議理由**：問題具備間歇性、跨付款 provider webhook 與資料一致性，需要整理多個時間序列 log 才能定位。
```

**deep-reasoner 回傳後的 de-escalation**

`deep-reasoner` 找到根因後，只回傳根因與修正策略；實作仍交回 `backend-builder`，避免高成本 agent 做常規實作。

## 反例：不需要拆 agent 的任務

**使用者需求**

> README 有一個 typo，幫我修掉。

**建議流程**

- 不需要 `architect`。
- 不需要完整測試流程。
- 可由主線程直接修改，或交給 `polish` 做低風險文字修正。

這類任務如果強制走完整流程，反而會增加延遲與成本。
