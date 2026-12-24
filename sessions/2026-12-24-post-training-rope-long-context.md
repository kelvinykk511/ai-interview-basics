# 2026-12-24 AI warm-up

- [Post-training 對齊與強化學習（SFT vs DPO vs RLVR／GRPO 工程視角）](../05-mlops/post-training-sft-dpo-rlvr.md)
- [RoPE 與長上下文擴展（工程視角：位置編碼、YaRN 與 Effective Context）](../05-mlops/rope-long-context-extension.md)

練習：8B Text-to-SQL 方案入面用含 15% 過時 Schema 嘅髒數據做 SFT、RLVR Verifier 只驗 `EXPLAIN` 語法導致 Reward Hacking、單看同分佈 92% 缺回歸與拒答切片；32K 模型免訓練硬開 YaRN 拉去 128K、淨用單針 NIAH 驗收合規推理、把動態秒級時間戳放喺 100K 手冊最前徹底打爆 Prefix Cache。
