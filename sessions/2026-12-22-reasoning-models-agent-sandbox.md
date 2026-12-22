# 2026-12-22 AI warm-up

- [Reasoning Models／Test-time Compute 工程設計與 Serving](../05-mlops/reasoning-models-test-time-compute.md)
- [Agent Sandbox 與代碼執行隔離設計（Code Interpreter / Tool Runtime）](../07-system-design/agent-sandbox-code-execution.md)

練習：沿用 `max_tokens = 800` 被思考 token 食晒回空字串、TTVT 過長觸發重試風暴、跨輪塞舊 thinking tokens 令消耗暴增、簡單 FAQ 無路由硬走推理模型；業務 Pod 內 `subprocess` 零隔離、開內網加環境變數放 DB 密碼、regex 黑名單防唔住繞過、多用戶共用常駐容器跨租戶洩漏。
