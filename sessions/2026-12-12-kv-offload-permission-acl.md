# 2026-12-12 AI warm-up

- [KV Cache Offload／分層 KV Store（GPU → CPU → SSD、慳重複 prefill、精確前綴、版本 key、租戶隔離）](../05-mlops/kv-cache-offload-tiered-kv.md)
- [RAG 權限感知檢索／Document-level ACL（身份來源、pre/post-filter、各檢索路徑、衍生資料、撤權、存在性洩漏）](../07-system-design/rag-permission-aware-retrieval-acl.md)

練習：offload 所有 KV、時間戳放 prompt 最前、所有租戶共用 offload 池、只睇 GPU 顯存；向量 top-20 後過濾、BM25 冇 ACL、答案快取只按問題、全庫社區摘要、每日同步撤權、冇結果時透露受限文件存在。
