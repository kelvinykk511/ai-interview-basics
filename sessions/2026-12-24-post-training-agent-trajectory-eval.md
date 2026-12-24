# 2026-12-24 AI warm-up

- [Post-training 對齊與強化學習（SFT vs DPO vs RLVR／GRPO 工程視角）](../05-mlops/post-training-sft-dpo-rlvr.md)
- [Agent 軌跡評估與根因定位（Agent Trajectory Eval）](../07-system-design/agent-trajectory-eval.md)

練習：8B Text-to-SQL 方案入面用含 15% 過時 Schema 嘅髒數據做 SFT、RLVR Verifier 只驗 `EXPLAIN` 語法導致 Reward Hacking、單看同分佈 92% 缺回歸與拒答切片；CEX 客服 Agent 評估直連可變 Staging 唔可重現、只靠文字 Judge 漏睇連 call 8 次風控 API 同亂開工單、單次平均分掩蓋 `pass^k` 穩定性與高風險誤操作。
