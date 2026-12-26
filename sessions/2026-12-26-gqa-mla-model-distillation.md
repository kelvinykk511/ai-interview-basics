# 2026-12-26 AI warm-up

- [Attention KV 記憶體壓縮架構（MHA vs MQA vs GQA vs DeepSeek MLA 工程視角）](../05-mlops/attention-kv-compression-gqa-mla.md)
- [Model Distillation（模型蒸餾工程：教師數據合成、Logit vs 軌跡蒸餾與上線陷阱）](../05-mlops/model-distillation-production.md)

練習：70B GQA（8 KV Head）硬開 `TP=16` 兼以為 vLLM 加 flag 就可以開 MLA；用商業閉源 API 無驗證全量蒸餾 8B（ToS 合規＋幻覺放大）、只睇驗證集平均 94% 就 100% 一刀切、簡單工單亦出現 800 字 Overthinking 拖爆延遲。
