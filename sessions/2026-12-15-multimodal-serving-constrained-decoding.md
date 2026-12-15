# 2026-12-15 AI warm-up

- [多模態 LLM Serving（視覺 token、prefill 成本、圖文混批、編碼器 cache vs prefix cache）](../05-mlops/multimodal-llm-serving.md)
- [結構化解碼／Constrained Decoding 深挖（文法遮罩、tokenizer 對齊、編譯 cache、jump-forward、格式啱≠內容啱）](../05-mlops/constrained-decoding-serving.md)

練習：圖片按個數限流、一律最高解析度、冇圖片上限、圖文共用池按請求數均衡、只睇平均延遲；structured output 後唔再校驗、任意複雜自訂 Schema、max tokens 過細、fallback 到唔支援 Schema 嘅模型、只睇 JSON parse。
