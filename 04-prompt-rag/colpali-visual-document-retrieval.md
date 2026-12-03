# 視覺文檔／ColPali：頁當圖做 late interaction，唔係先 OCR 再當文本

> 2026-12-01 · AI warm-up · 工程面試向  
> 文本解析管道見 [document-ingestion-parsing.md](./document-ingestion-parsing.md)；ColBERT／MaxSim 見 [colbert-late-interaction.md](./colbert-late-interaction.md)；磁碟索引見 [diskann-disk-ann.md](./diskann-disk-ann.md)；組裝見 [context-packing-lost-in-the-middle.md](./context-packing-lost-in-the-middle.md)；hybrid + rerank 見 [hybrid-search-rerank.md](./hybrid-search-rerank.md)；何時仍要用版面解析／OCR／表還原見 [layout-aware-vs-colpali.md](./layout-aware-vs-colpali.md)；視覺文檔安全見 [../07-system-design/visual-prompt-injection-doc-security.md](../07-system-design/visual-prompt-injection-doc-security.md)。**本篇講：點解「先抽文字再 embedding」會喺表、印章、掃描件失手；ColPali 類模型點用 patch 向量打 MaxSim；同文本庫點分流、點引用、點算存储同生成成本。**

## 人話

客服同合規成日要查 PDF：費率表、公告截圖、掃描合約、帶章嘅聲明。傳統管道係 **解析（文字層／OCR／還原表）→ 切塊 → 文本 embedding**。字抽錯、欄左右串、章被當雜訊、圖表只剩一句空描述，後面檢索再準都救唔返——呢個係 ingestion 篇講過嘅坑。

**ColPali** 類方法（後來仲有 ColQwen 等）換一條路：把**每一頁當成圖**，用視覺語言模型產出每個圖像 patch 一條短向量（late interaction，同 ColBERT 一樣用 MaxSim，但對齊嘅係「問題裡嘅字」同「頁上嘅塊」，唔係文本 token）。用戶 query 仍然係文字，分開編碼。好處係版面、表格線、印章、手寫、截圖可以直接參與檢索，唔必先變成乾淨純文字。

後端類比：唔係先用易錯嘅 ETL 把圖表壓成備註，而係保留「原頁掃描件」做檢索鍵，命中之後再決定要裁圖給多模態模型，定係只對嗰一頁做 OCR。面試官想聽：同 ColBERT／單向量頁 embedding 嘅分別、存儲膨脹、唔好混進文本 HNSW、引用到頁同區域、以及唔能因為 SOTA 就關 BM25。

## 面試短答

- **要解決嘅係「頁面視覺結構本身就係內容」，唔係「用更好 OCR 再走舊路」。** 文本管道仍然適合有乾淨文字層嘅 SOP；掃描件、複雜表、章、水印、截圖先係視覺檢索嘅主場。兩條路要分流同融合，唔係誰取代誰。
- **ColPali 係多向量 late interaction，唔係 CLIP 式「一頁一條向量」，亦唔係先出 caption 再 embed。** 打分係每個 query token 對頁內 patch 取 MaxSim 再求和。把 patch **pool 成一條** 就回到單向量，精細表格格位會被平均掉，等於白付視覺編碼成本。
- **同 ColBERT 數學似、模態唔同。** ColBERT 依賴已抽出嘅文本；OCR 錯就一齊錯。ColPali 嘅 document 編碼器吃嘅係頁圖。Query 用對應嘅文本編碼器出 token 矩陣，**唔好把問題先渲染成圖再搜**（除非產品本身係「以圖搜圖」）。
- **存儲同索引都不能當普通文本庫。** 粗算：一頁約 1024 個 patch、投影到 128 維 fp16，就係 1024×128×2B = 256KiB／頁；十萬頁已約 25GB 未壓縮，百萬頁就上百 GB。呢啲 patch 向量**唔能**寫進文本 embedding 嗰個 HNSW（幾何、版本、距離都唔可比）。要專用多向量索引／壓縮／剪枝，規模再大就要同 DiskANN 類磁碟方案一齊規劃。
- **Ingestion 嘅貴在 GPU，唔只在解析器。** 每頁一次 VLM 前向，要異步隊列、冪等（`doc_hash + page + vision_retriever_version + 解析分辨率`）、失敗入死信。換視覺編碼器或改頁面渲染＝重建該庫。只重跑文本 chunk 唔會更新視覺索引。
- **生成同引用要以「頁」為單位做預算。** 檢索命中嘅係頁（同埋相關區域），唔係一段保證存在嘅文字 span。做法：裁出高 MaxSim 區域給 VLM、或只對命中頁 OCR 再交文本模型、或兩者並用。唔好一次默默附上 20 張全頁圖。Citation 寫頁碼＋框，界面最好出原頁；禁止引用模型根本冇見過嘅 OCR 句子。
- **ACL 仍然喺檢索層硬過濾。** 頁係權限單元；唔可靠「模型唔好睇呢張圖」。頁面內容同文本 RAG 一樣係不可信輸入，可能含隱藏字或對抗性指令，要隔離，唔好寫進 system。
- **評估一定要分 slice。** 乾淨文字 PDF、複雜表、掃描章、手寫批註、費率截圖分開報。只在 born-digital 語料上看平均 nDCG，會以為「文本已經夠」、又或者「視覺全面勝出」——兩種結論都可能係切片不夠。版本釘模型名、頁尺寸、投影維、索引類型；同文本路做 shadow，先證明先切流。

## 常見追問（連答案）

**Q1：有咗 ColPali，OCR、版面解析同 BM25 可唔可以全關？**  
A：唔可以作為預設。乾淨文字層＋表頭還原喺精確條款、錯誤碼、可複製引文上仍然穩同便宜；費率類最好仍有結構化表可查。視覺路補嘅係「字抽唔出或抽錯」嘅切片。用路由或融合，按 slice 決定權重。

**Q2：同「一頁一條向量」或者「VLM 生成描述再檢索」點比？**  
A：單向量／caption 實現簡單、庫細，但係對「表中某一格、章上某個名」容易糊。ColPali 貴在多向量同 MaxSim，換嚟細粒度對齊。可以先單向量粗召回再多向量精排，但唔好只上 caption 就宣稱已經做咗視覺 RAG。

**Q3：query 要唔要一齊當成圖？編碼失敗點辦？**  
A：純文字客服問題用文本 query encoder。編碼器版本必須同庫匹配。視覺編碼失敗（壞頁、加密、超大圖）入死信，嗰頁回退文本管道或標未入庫，唔好整單 ingestion 靜默跳過又當成已索引。

**Q4：命中之後點餵給生成模型？會唔會爆 token？**  
A：要有 packing 預算。優先裁區域或降分辨率，而唔係按檢索分把全頁圖全塞。若生成模型係純文本，只對命中頁做 OCR／表格還原，並且註明「文字係從該頁抽出」。圖同抽出文字都當資料而唔係指令。

**Q5：文檔更新同多租戶點做版本？**  
A：一頁內容變就要重渲染、重編碼嗰頁，按 `doc_id + page + version` 原子替換，避免新舊頁並存。Alias 帶 `vision_retriever_version`。租戶／ACL metadata 跟頁走，變更要即時反映喺過濾層，同文本庫同一套隔離紀律。

## 小練習

**題：** 同事要把全部公告 PDF、掃描合約同費率截圖只走 ColPali：關 OCR、關 BM25、關文本 dense；把每頁 patch 平均成一條向量，寫進而家嘅文本 HNSW；生成時把 top-20 全頁圖 prepend 進 system，話「模型可以當規則睇圖」；引用寫文本 chunk id（其實已冇文本塊）；無 slice eval，只喺有文字層嘅 SOP 上看平均 nDCG 升就全量切；換咗視覺編碼器只重嵌文本庫。你會點評，同埋會點落地？

**參考答案：**

1. **唔好 pool 成單向量，更唔好混入文本 HNSW。** 保留 patch 矩陣，用獨立多向量索引（必要時配壓縮／磁碟 ANN）。
2. **文本＋BM25 要留底**，尤其乾淨條款同精確標識；視覺路主攻掃描／表／章／截圖，兩路融合並按 slice 評估。
3. **生成唔能 20 張全頁塞進 system**；裁區域或只對命中頁抽文字，正文當不可信資料，citation 用頁碼＋框。
4. **換視覺編碼器要重建視覺庫**，唔係只重嵌文本。
5. **評估要包含表、掃描、印章、截圖**，唔能只用乾淨 SOP 嘅平均 nDCG 做全量開關。
