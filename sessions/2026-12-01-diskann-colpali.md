# 2026-12-01 AI warm-up

- [DiskANN／磁碟 ANN（RAM 放 PQ、SSD 放原向量＋圖，唔好 mmap HNSW）](../04-prompt-rag/diskann-disk-ann.md)
- [視覺文檔／ColPali multi-vector（頁當圖做 patch MaxSim，同文本管道分流）](../04-prompt-rag/colpali-visual-document-retrieval.md)

練習：mmap HNSW 當 DiskANN、抄 M／ef 當 R／L、逐條 insert 永不合併、post-filter 空結果、PQ top-10 刪原向量、暖快取 P99 就切量；patch 平均後混入文本 HNSW、關 OCR／BM25、20 張全頁進 system、引用假 chunk id、只睇乾淨 SOP 平均 nDCG、換視覺編碼器只重嵌文本。
