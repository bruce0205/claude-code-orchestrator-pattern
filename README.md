# Claude Code Orchestrator Pattern

## 為什麼需要這套模式

在單一 agent 處理複雜工程任務時,常見的問題是:

- **Prompt overlay**:所有職責塞進同一份 system prompt,指令互相干擾、模型難以聚焦
- **Context 膨脹**:不相關的歷史對話與工具結果持續累積,拉高每次呼叫成本
- **職責模糊**:規劃、實作、審查混在一起,錯誤難以定位是哪個階段造成

這個 repo 示範如何用 **orchestrator(統籌)+ subagent(專責角色)** 的方式拆解一個 AI 工程團隊,讓每個 agent 只在自己的職責範圍內運作。

## 架構總覽

```mermaid
flowchart TD
    U[User Request] --> O[Orchestrator]
    O -->|搜尋/定位| EX[Agent: Explore]
    O -->|架構決策| AR[Agent: architect]
    O -->|後端實作| BE[Agent: backend-builder]
    O -->|前端實作| FE[Agent: frontend-builder]
    O -->|部署/建置| DO[Agent: devops-engineer]
    O -->|測試| TE[Agent: test-engineer]
    O -->|審查| CR[Agent: code-reviewer]
    O -->|收尾| PO[Agent: polish]
    O -->|疑難升級| DR[Agent: deep-reasoner]
    EX -->|結構化輸出| O
    AR -->|結構化輸出| O
    BE -->|結構化輸出| O
    FE -->|結構化輸出| O
    DO -->|結構化輸出| O
    TE -->|結構化輸出| O
    CR -->|結構化輸出| O
    PO -->|結構化輸出| O
    DR -->|結構化輸出| O
    O -->|彙整結果| U

    style O fill:#6b46c1,color:#fff
    style EX fill:#2d3748,color:#fff
    style AR fill:#2d3748,color:#fff
    style BE fill:#2d3748,color:#fff
    style FE fill:#2d3748,color:#fff
    style DO fill:#2d3748,color:#fff
    style TE fill:#2d3748,color:#fff
    style CR fill:#2d3748,color:#fff
    style PO fill:#2d3748,color:#fff
    style DR fill:#2d3748,color:#fff
```

## 目錄結構

```
.
├── README.md                      # 本文件
├── CLAUDE.md                      # Orchestrator 層級的全域指令與專案慣例
├── .gitignore
├── .claude/
│   ├── agents/
│   │   ├── Explore.md             # 唯讀搜尋 agent（鎖定 haiku）
│   │   ├── architect.md           # 架構設計 agent（opus）
│   │   ├── backend-builder.md     # 後端實作 agent（sonnet）
│   │   ├── code-reviewer.md       # 程式碼審查 agent（sonnet，唯讀）
│   │   ├── deep-reasoner.md       # 疑難雜症升級 agent（fable）
│   │   ├── devops-engineer.md     # 部署/基礎設施 agent（sonnet）
│   │   ├── frontend-builder.md    # 前端實作 agent（sonnet）
│   │   ├── polish.md              # 收尾修飾 agent（haiku）
│   │   └── test-engineer.md       # 測試 agent（sonnet）
│   └── prompts/                   # （保留供自訂 prompt 使用）
├── docs/
│   ├── design-rationale.md        # 設計決策說明:為何拆分、如何降低成本
│   └── escalation-policy.md       # 升級規則:卡關時的標準處理流程
└── examples/
    └── sample-task-flow.md        # 實際任務路由範例
```

## Quick Start

1. 將 `CLAUDE.md` 與 `.claude/agents/` 複製到目標專案。
2. 啟動 Claude Code。
3. 用一個實際需求測試路由，例如：「幫我新增一個後端 API 並補測試」。
4. 觀察是否依序委派到 `backend-builder`、`test-engineer`、`code-reviewer`。

## AI 工程團隊

9 個 agent，涵蓋全端開發的完整流程，職責互不重疊，依難度分配到對應成本的 model。

## 路由表（成本由低到高）

| Agent            | Model  | 用途                                       | 觸發時機                               |
| ---------------- | ------ | ------------------------------------------ | -------------------------------------- |
| Explore          | haiku  | 唯讀搜尋、檔案定位                         | 需要先找到相關程式碼時，主線程自動委派 |
| polish           | haiku  | 命名、註解、格式化、型別標註               | 功能完成後的收尾                       |
| backend-builder  | sonnet | 後端實作（API、業務邏輯、Go/Node、Prisma） | 明確的後端功能需求                     |
| frontend-builder | sonnet | 前端實作（Next.js/React、樣式、表單）      | 明確的前端功能需求                     |
| devops-engineer  | sonnet | Dockerfile、Cloud Build、Cloud Run、IAM    | 部署/建置相關任務                      |
| test-engineer    | sonnet | 撰寫測試、修復失敗測試                     | 功能完成後補測試，或測試紅燈時         |
| code-reviewer    | sonnet | 唯讀審查（正確性/安全性/測試覆蓋）         | 合併/部署前最後把關                    |
| architect        | opus   | 架構設計、跨模組介面、破壞性變更評估       | 需求模糊、涉及多模組取捨時             |
| deep-reasoner    | fable  | 疑難雜症、間歇性 bug、多次嘗試仍失敗       | 其他 agent 明確回報無法解決後          |

## 為什麼這樣分（避免 prompt overlay 的設計原則）

1. **每個 agent 的 description 裡都寫「不做什麼」**，不只寫「做什麼」——這是避免 Claude 在自動委派時，兩個 agent 同時搶著處理同一件事的關鍵。
2. **架構決策（architect）跟實作（backend/frontend-builder）分離**：architect 沒有 Edit 權限，物理上無法動手實作，逼它只能產出規格。
3. **審查（code-reviewer）跟收尾（polish）分離且都是唯讀或近唯讀**：code-reviewer 連 Edit 都沒有，polish 只給 Edit 不給 Write（不能新增檔案，只能修改既有內容），避免兩者互相踩線。
4. **Explore 明確覆寫成 haiku**：內建 Explore 預設會「繼承主線程 model，但上限 Opus」，如果你主線程常態掛 Opus，內建 Explore 也會偷偷跑在 Opus。這個覆寫確保搜尋永遠是最便宜的 model。
5. **deep-reasoner 用 fable，但只在明確升級時才會被叫到**——description 寫明「只在其他 agent 已回報無法解決後使用」，靠這句話讓 Claude 不會把一般任務誤判成疑難雜症。

詳細設計理由與取捨,請見 [`docs/design-rationale.md`](docs/design-rationale.md)。

## Escalation Policy

卡關時的升級規則見 [`docs/escalation-policy.md`](docs/escalation-policy.md)。所有 agent 升級前必須先看過這份規則，附上標準回報格式再升級，不可略過重試次數直接跳最高層。

核心三條規則:

1. Lateral handoff 不算升級——同層級之間轉交 (例如 code-reviewer 退回 backend-builder) 不消耗成本層級,只有往更貴的 model 送才算「升級」
2. 垂直升級前要先重試 2 次,且第二次要換方法,不是重複同樣的做法
3. 升級時必須附標準回報格式(已嘗試方法、已排除的可能性、建議理由)——這條最容易被忽略,但少了它,deep-reasoner 接手時等於要花 token 重新摸索前面已經排除過的假設,直接抵銷升級的成本優勢
