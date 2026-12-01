# DiskANN／磁碟 ANN：內存放壓縮碼，磁碟放圖同原向量

> 2026-12-01 · AI warm-up · 工程面試向  
> 內存索引總覽見 [vector-index-tradeoffs.md](./vector-index-tradeoffs.md)；IVF-PQ 見 [product-quantization-ivf-pq.md](./product-quantization-ivf-pq.md)；量化對照見 [binary-quantization-rabitq.md](./binary-quantization-rabitq.md)；reindex 作業見 [../05-mlops/embedding-reindex-ops.md](../05-mlops/embedding-reindex-ops.md)。**本篇講：點解唔能把 HNSW mmap 到 SSD 就算「磁碟索引」、DiskANN／Vamana 點把 I/O 當一等公民、RAM／SSD 各放咩、動態插入同過濾點樣打爆尾延遲。**

## 人話

向量庫一旦大過單機內存，float32 + HNSW 圖就放唔落。1 億條 768 維大約 307GB 原向量，仲未計圖邊。IVF-PQ 可以靠壓縮硬塞進 RAM，但高召回時要探好多桶，而且桶邊界容易漏。另一條路係：**接受熱路徑要讀 SSD，但把「每次查詢讀幾次盤、每次讀幾大」設計好。**

**DiskANN**（圖用 Vamana）嘅分工好明確：RAM 只放全庫嘅 PQ 壓縮碼，用嚟喺圖上快速估距、決定下一步走邊個鄰居；SSD 上把**原向量同鄰居表挨住存放**，最好一個節點對一次大約 4KB 嘅頁讀。搜尋係 beam search：候選隊列長度 `L` 越大，經過嘅節點越多，召回越高，I/O 同 P99 亦越高。走到嘅候選再用原向量精排。

後端類比：唔係把 InnoDB buffer pool 關咗、任由隨機頁面 fault；而係按磁碟頁大小重新設計聚簇布局，熱元數據留內存，冷詳情順序／預取讀盤。面試官想聽：IOPS 先決、唔好當 mmap HNSW、插入要緩衝合併、過濾同分片點影響尾延遲。

## 面試短答

- **磁碟 ANN 嘅預算單位係 I/O，唔係「同 HNSW 比 CPU」。** NVMe 隨機讀本身就要幾十到一百多微秒；一次查詢若串行踩 100 個節點，只係盤已經係十毫秒量級。布局、預取、同把 `L` 當延遲旋鈕，比再斟 HNSW 嘅 `M` 更關鍵。
- **RAM 放 PQ，盤放原向量＋圖，而且要共置。** 遍歷時用內存裡嘅近似距揀路；精排用盤上嘅高精向量。鄰居 id 同向量打進同一頁，先至可以「訪一個點 ≈ 一次 I/O」。把圖同向量分兩處亂跳，IOPS 會翻倍。
- **唔等於 mmap 一個為內存設計嘅 HNSW。** HNSW 多層、鄰居指針係為 RAM 隨機訪問寫嘅，頁面局部性差，併發下一堆 page fault，P99 會爛。Vamana 係單層、有界度（`R`）、構建時用 `alpha` 保留部分長邊，專門為「少次數、可預取嘅盤讀」服務。
- **亦唔等於「IVF-PQ 把原向量丟去 SSD」就完。** IVF 嘅 `nprobe` 係固定探桶，邊界同熱桶會漏或掃爆；圖遍歷會跟住 query 走。IVF 構建通常更快、運維直覺同分區更近；高 recall 同 IOPS 曲線上 DiskANN 成日更穩。用自己嘅 recall–P99–內存曲線揀，唔好背品牌。
- **靜態構建同線上插入係兩套作業。** 經典 DiskANN 擅長批量建庫。持續寫要用 FreshDiskANN 類設計：新點先入內存緩衝圖，刪除打標記，定期合併回盤上大圖。當普通 HNSW 咁逐條 insert、又唔排 consolidation，緩衝會脹、盤上圖會舊、召回同延遲一齊壞。
- **過濾會直接打爆 I/O 預算。** post-filter 之後候選唔夠，就要加大 `L`／over-fetch，讀盤次數近乎線性升；選擇率極低時仲可能變空結果。權限應優先 namespace／分區；要圖內過濾要用為標籤設計嘅索引，唔好假設「加個 payload filter」免費。
- **分片仍然要算尾延遲。** DiskANN 解決嘅係單機內存牆，唔係 fan-out。P99 ≈ 最慢那片 + 合併。熱點分片、合併時重建、同藍綠切 alias，同其他索引同一套紀律。
- **參數同版本要釘，而且唔好抄 HNSW 數字。** `R`、構建 `L`、`alpha`、PQ `m`／碼本、搜尋 `L` 都係 index version 一部分。換模、換碼本、改 `R`＝新庫。監控每查詢 IOPS、SSD 延遲、頁快取命中（實驗室暖快取數字唔等於生產冷啟動）。評估用 flat／高精度抽樣做真值，分 slice 睇，唔好只報庫平均 recall。

## 常見追問（連答案）

**Q1：內存仲塞得落 HNSW＋int8，仲使唔使上 DiskANN？**  
A：通常唔使。能全熱路徑留 RAM，P99 同運維都更簡單。DiskANN 係內存牆被撞穿（或多版本、多模、視覺多向量把 RAM 打爆）先上嘅。先用預算倒推，再對照曲線，唔好未算就「全部落盤」。

**Q2：點解唔直接把現有 HNSW 放去 mmap／NVM？**  
A：索引結構唔為頁對齊同預取而寫，跳躍係近乎隨機嘅 4KB 讀，QPS 一高尾延遲先爆。要嘅係「為 SSD 重新布局嘅圖」，而唔係換一個掛載方式。

**Q3：插入、更新、刪除點做？重建要停服嗎？**  
A：更新＝刪＋插。新點入內存緩衝，刪除標記跳過，定期合併到盤。合併用藍綠新目錄＋alias，舊庫可回滾；唔好原地改正在被搜嘅檔。高變更語料要預留合併窗口同寫放大。

**Q4：同 IVF-PQ 點揀？精排向量可唔可以刪？**  
A：先看召回目標同 IOPS。中等規模、要快建庫、分區直覺清晰，IVF-PQ 夠用。要更高 recall 而 RAM 只夠放 PQ 時，再比 DiskANN。兩種都應保留原向量做精排（可放同一塊 SSD）；刪掉之後近似距會直接進生成，費率／名單題最易「很近但答錯」。

**Q5：多租戶 ACL 同熱 key 點處理？**  
A：大租戶獨立分區，細租戶共享但選擇率唔可以靠盲目加大 `L` 硬濾。熱門 entry／熱向量可能留喺 OS page cache，令你低估冷查詢；容量規劃要當一部分讀係冷盤。跨分片查詢要對最慢分片設超時同降級。

## 小練習

**題：** 兩億條 1024 維 float32 客服／費率 chunk，單機 64GB RAM，目標 recall@10 ≥ 0.95、P99 < 40ms。同事方案：把現役內存 HNSW `mmap` 到 NVMe 就當 DiskANN；用 HNSW 嘅 `M`／`efSearch` 直接當 `R`／`L`；新公告逐條 insert 進盤上圖、永不合併；ACL 用 post-filter，濾完唔夠 10 條就當冇結果；PQ 估距 top-10 直接生成並刪除原向量；實驗室暖快取跑出 P99 20ms 就全量切。你會點評，同埋會點落地？

**參考答案：**

1. **mmap HNSW ≠ DiskANN。** 要 Vamana（或同等為盤設計嘅圖），向量同鄰居共置，RAM 只放 PQ。
2. **唔好抄 HNSW 參數。** 用抽樣 flat 真值畫 recall–IOPS／P99 曲線揀 `R`、`L`、PQ `m`。
3. **持續寫走緩衝＋定期合併**，藍綠切 alias，唔好當內存圖逐條改盤。
4. **ACL 先分區／namespace**；post-filter 要有 over-fetch 上限同空結果策略，唔可以靠無限加大 `L`。
5. **保留原向量精排**，唔用 PQ 分直接生成。生產用冷熱混合負載量 P99，唔好只信暖快取實驗室數字。內存若 int8／分片已達標，可以先唔上磁碟圖。
