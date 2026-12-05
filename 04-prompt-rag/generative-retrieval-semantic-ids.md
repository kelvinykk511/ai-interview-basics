# 生成式檢索／Semantic IDs：模型直接「寫出」文件編號，唔係先 embed 再 ANN

> 2026-12-05 · AI warm-up · 工程面試向  
> 向量庫見 [embeddings-vector-db.md](./embeddings-vector-db.md)；ANN 取捨見 [vector-index-tradeoffs.md](./vector-index-tradeoffs.md)、[diskann-disk-ann.md](./diskann-disk-ann.md)；HyDE／改寫見 [hyde-query-rewriting.md](./hyde-query-rewriting.md)；hybrid 見 [hybrid-search-rerank.md](./hybrid-search-rerank.md)；新鮮度見 [rag-freshness-index-lag.md](./rag-freshness-index-lag.md)、[../05-mlops/embedding-refresh-drift.md](../05-mlops/embedding-refresh-drift.md)；多租戶見 [multi-tenant-rag.md](./multi-tenant-rag.md)。**本篇講：生成式檢索同雙塔＋ANN 有何不同、Semantic ID／RQ-VAE 解決咩、約束解碼同碰撞、以及新鮮度／權限點解令它很難單獨取代傳統檢索。**

## 人話

平時 RAG 係：query → embedding → HNSW／DiskANN 搵近鄰 → 攞 `doc_id` 再取正文。生成式檢索（generative retrieval，DSI、TIGER 一類）唔走這步最近鄰。佢把「文件／物品編號」當成要生成嘅 token 序列：模型讀完 query，逐個 token 寫出一個識別碼，再用呢個碼去取文檔。推理時通常冇外置 ANN。

識別碼可以係隨便嘅流水號（`doc_12345`），但模型就要逐份死記，新文檔幾乎猜唔中。所以實務多用 **Semantic ID**：先把文檔 embed，再用 RQ-VAE／殘差量化編成一串短碼，好似分層目錄（大類／細類／殘差）。相似文件共享前綴，模型可以類推，而唔係背電話簿。

後端類比：ANN 係外置索引；生成式檢索係把索引「烤進權重」，再加一棵只允許合法 ID 嘅前綴樹做外鍵校驗。面試官想聽：同 HyDE／query rewrite 唔係同一樣、一定要約束解碼、碰撞同新鮮度點處理、權限過濾難做成 ANN 嗰種 pre-filter、唔好未評估就關 BM25／dense。

## 面試短答

- **生成式檢索係「query → 生成 doc identifier」，唔係「query → 向量 → ANN」。** Top-k 靠約束 beam search 產出 k 條合法 ID。DSI 把可微搜索索引烤進 seq2seq；TIGER 等系統用 Semantic ID 做生成式檢索／推薦。評估仍然用 Recall＠k／Hit＠k，唔只睇一條 ID 是否完全命中。
- **Semantic ID ≠ 業務主鍵。** 對外仍用穩定 `doc_id`。Semantic ID 係量化碼，設計目標係：內容相近嘅文檔共享前綴。RQ-VAE 對 embedding 做多層殘差量化，每層一個 codebook，由粗到細。換 codebook／encoder＝全庫 ID 都變，要同生成模型一齊釘 `sid_version`。
- **Atomic ID 同 Semantic ID 嘅取捨。** 流水號無語意、未見過嘅編號難泛化。Semantic ID 可類推，但會碰撞、碼本可能塌縮（大量 code 用唔到）、中間層可能出現「hourglass」（少數字被過度使用）。碰撞通常在碼後加消歧 token，並維護 SID → item 映射；未消歧時，單階段生成模型無法區分兩個 item。
- **一定要約束解碼。** 唔約束，模型會寫出唔存在嘅 ID。用全部合法 ID 嘅前綴樹／FSM，每步把非法續碼嘅 logits 置為 `-inf`。刪文檔要從樹摘掉；取文時已刪／未知 ID 當 miss，唔好當成功召回。
- **新鮮度係最大工程坑。** ANN 新文係 encode＋插入。生成式索引要教模型一個未見過嘅 ID，對舊文仲可能 catastrophic forgetting（DSI++ 就記錄過微調新文會蝕舊文）。實務：新文增量分配 SID（盡量唔改已有碼）、必要時回放舊文偽 query，並且 **新文先走 dense／BM25 兜底**，再定期重訓生成模型。增量插入研究方案要獨立驗證，唔好假設「寫進映射表＝模型已學會」。
- **唔係 HyDE，亦唔係 query rewrite。** HyDE 生成假段落再 embed 做 ANN；改寫仍然係為傳統檢索服務。生成式檢索生成嘅係標識符。三者可並行，但 log、版本同評估要分開，假文尤其唔能當 citation。
- **更新、刪除、改碼本。** 正文小改：可保留同一 SID 只更新 payload；語意大變時舊碼可能過時。刪除：約束樹失效，模型仍可能生成已刪 ID。重建 codebook 等於換命名空間，要藍綠切 `sid_version`＋生成模型，唔好把舊樹同新碼混用。
- **延遲同 k。** 延遲大致係 ID 長度 × beam 寬度嘅解碼步。要 Top-100 往往要夠寬嘅 beam，通常貴過一次 ANN；短碼較便宜，樹若喺 CPU、模型喺 GPU，樹查詢都可能成為瓶頸。傳統檢索留作兜底同寬召回。
- **權限、多租戶、精確標識。** ANN 可以 pre-filter 或後濾 tenant／ACL。生成式路徑唔自然支持複雜 filter：按租戶做子樹或生成後再丟。後過濾可能令有效結果變空，亦要小心「生成咗但隨即丟」嘅存在性洩漏。訂單號／txid 仍然走 BM25／精確索引，唔好指望 Semantic ID。
- **落地姿態。** 多數當互補召回路，同 BM25＋dense 融合，而唔係直接取代。切片必備：新文檔／新幣冷啟動、刪改後、exact-id、多租戶隔離、碰撞率、非法 ID 率。平均 Hit 升唔等於可以關舊路。

## 常見追問（連答案）

**Q1：同 HyDE 或者 query rewrite 有何分別？**  
A：HyDE 產出假文當檢索鉤，索引仍係向量庫，假文唔能當答案或引用。Query rewrite 只改查詢，檢索器不變。生成式檢索產出嘅係文檔／物品 ID，而且必須存在、必須通過權限。名字都帶「生成」，管線完全唔同。

**Q2：點解唔直接用標題、路徑或 `doc_id` 當生成目標？**  
A：可以。文本 ID（標題、n-gram）對新文較易靠字面生成；流水 `doc_id` 實現簡單但難泛化。標題會改、會撞、長尾文件可能無穩定標題。Semantic ID 較穩、可共享前綴，但依賴碼本同碰撞處理。無論邊種，都要定義唯一性、約束樹同版本，唔能假設「模型寫出嚟就一定對得上庫」。

**Q3：新上幣公告今晚入庫，生成式檢索會唔會即時搵到？**  
A：唔保證。模型未學過呢個 SID／文檔，冷啟動通常差。正確係：分配（盡量唔改舊碼嘅）SID、寫入映射同約束樹，查詢側用 dense／BM25 兜底，並加「新文切片」探針。唔好只靠當日微調生成模型——忘記舊 FAQ 係真實風險。

**Q4：碰撞係咪加大 codebook 或者加長碼就得？**  
A：可以減，但唔保證零，亦唔係免費：更大／更長會改 ID 空間，通常要重編同重訓。日常要檢測碰撞、加消歧碼、監控碰撞率同碼本利用率。未消歧就上生成模型，兩個 item 會被當成同一個。

**Q5：可唔可以關 HNSW／BM25，只留生成式檢索？**  
A：預設唔可以。新鮮度、ACL filter、exact-id、延遲同冷啟動都仲要傳統路。當候選生成器之一做融合，用上述切片證明先加重權重，唔好用舊 FAQ 嘅平均 Hit 關舊路。

## 小練習

**題：** 同事要用 TIGER 式 Semantic ID＋生成模型，取代客服 RAG 嘅 HNSW 同 BM25。方案：RQ-VAE 編完碼就當唯一 ID，唔處理碰撞；推理唔做約束解碼；新公告只寫進 SID 映射表，唔更新模型、亦無 dense／BM25 兜底；所有租戶共用一棵 ID 樹，權限喺生成後再濾；費率同訂單號題一樣只走生成 ID；換咗 embedding／碼本只重編新文，舊 ID 留喺同一棵樹；只用舊 FAQ 平均 Hit＠10 決定全量切走傳統檢索。你會點評，同埋會點落地？

**參考答案：**

1. **碰撞要消歧**，並維護 SID↔`doc_id` 映射；推理做 **約束解碼**，非法／已刪 ID 當 miss。
2. **新文**：增量分配 SID（唔改舊碼）＋ BM25／dense 兜底＋冷啟動切片探針；映射表唔等於模型已學會。
3. **租戶／ACL** 要在約束側或隔離樹處理，唔好只靠事後丟；exact-id 保留 BM25／精確索引。
4. **碼本／encoder 版本藍綠**：全量重編同生成模型一齊切，唔把舊樹同新碼混用。
5. **同 BM25＋dense 融合先並行**；評估加新文、隔離、exact-id、碰撞／非法 ID。平均 Hit 唔能當關舊路嘅開關。
