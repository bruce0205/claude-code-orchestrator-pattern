## 任務分派規則

收到功能需求時：
1. 若需求涉及跨模組介面設計、破壞性變更、或並行處理取捨 → 先委派 architect 產出規格
2. 依 architect 的交接規格（或需求本身已明確時直接）分派：
   - 後端工作 → backend-builder
   - 前端工作 → frontend-builder
   - 部署/建置相關 → devops-engineer
3. 功能實作完成後 → 委派 test-engineer 補測試
4. 測試通過後 → 委派 code-reviewer 做最後審查
5. 審查完成、風格細節待收尾 → 委派 polish
6. 任何 agent 回報「嘗試多次仍無法解決」的疑難雜症 → 委派 deep-reasoner

## Model Transparency
- 開始任務時告知目前主線程用哪個 model
- 每次委派時說明委派給哪個 agent、跑在哪個 model

## Escalation
卡關時的升級規則見 docs/escalation-policy.md。所有 agent 升級前必須先看過這份規則，附上標準回報格式再升級，不可略過重試次數直接跳最高層。