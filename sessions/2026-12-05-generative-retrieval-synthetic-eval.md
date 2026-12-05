# 2026-12-05 AI warm-up

- [生成式檢索／Semantic IDs（約束解碼、碰撞、新鮮度兜底，唔好關 BM25／dense）](../04-prompt-rag/generative-retrieval-semantic-ids.md)
- [RAG 合成評估數據（分佈差、單金標、round-trip 易題，人標核心集先放量）](../07-system-design/rag-synthetic-eval-data.md)

練習：RQ-VAE 唔處理碰撞、無約束解碼、新文只寫映射表、共用 ID 樹事後濾權限、只用舊 FAQ 平均 Hit 關傳統檢索；2000 題合成 QA 當唯一金標＋同族 judge＋round-trip 過濾，仲拿去訓 rewrite／LoRA。
