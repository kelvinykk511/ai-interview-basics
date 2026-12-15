# 多模態 LLM Serving：視覺 token、prefill 成本、圖文混批

> 2026-12-15 · AI warm-up · 工程面試向  
> serving 基礎見 [llm-serving-basics.md](./llm-serving-basics.md)；continuous batching 見 [continuous-batching.md](./continuous-batching.md)；KV offload 見 [kv-cache-offload-tiered-kv.md](./kv-cache-offload-tiered-kv.md)；視覺文檔檢索見 [../04-prompt-rag/colpali-visual-document-retrieval.md](../04-prompt-rag/colpali-visual-document-retrieval.md)；圖像注入見 [../07-system-design/visual-prompt-injection-doc-security.md](../07-system-design/visual-prompt-injection-doc-security.md)。**本篇講：多模態模型（VLM）上線時，圖片點樣變成「視覺 token」、點解一張圖可以等於幾百上千個 token 嘅 prefill 同 KV、圖文請求混喺同一個 continuous batch 會點樣互相拖慢、視覺編碼器輸出點樣 cache、同埋容量同延遲點驗。**

## 人話

文字 LLM 嘅輸入係 token。多模態 LLM 要睇圖，就要先將圖片變成模型識讀嘅向量序列。一般流程：

1. 下載／解碼圖片，按模型規則縮放、裁切或切塊（tile）。
2. 過 **視覺編碼器**（vision encoder），再經一個投影層對齊到語言模型嘅向量空間。
3. 得到一串 **視覺 token**（又叫 image token／視覺 embedding），插入到文字 token 序列入面。
4. 語言模型照常做 prefill，再逐 token decode 出答案。

關鍵係：**一張圖唔係一個 token**。視乎模型同解析度，一張圖通常會變成幾百到幾千個視覺 token。解析度越高、切塊越多，token 越多。

後端類比：似上傳檔案。用戶覺得「只係傳咗一張圖」，但伺服器要解碼、轉格式、按大小展開成一大段資料，之後每一步處理都要帶住呢段資料。圖片大小唔等於位元組數咁簡單，而係展開後佔幾多 token、幾多 KV。

## 面試短答

- **視覺 token 數由解析度同切塊決定。** 低解析度細圖 token 少；高解析度、動態切塊（按原圖比例切成多塊，再加一張縮略全圖）token 多好多。好多 API 亦提供「低／高解析度」選項，本質係控制 token 數同細節。具體換算每個模型唔同，要查該模型文件，唔好背一個固定數字。
- **成本主要喺 prefill 同 KV，唔係 decode。** 視覺 token 同文字 token 一樣要經過語言模型 prefill，亦一樣為每層留 KV cache。一張高解析度圖可能等於一篇長文。所以圖越多、越大，TTFT 越長，KV 顯存越快滿，併發上限越低。Decode 階段每步仍然只出一個文字 token，但每步 attention 都要讀晒前面嘅視覺 KV。
- **視覺編碼器本身亦係一段計算。** 圖片要先過 vision encoder。呢段通常喺 GPU 做，可以同語言模型分開睇：佢係「圖片前處理」，延遲同圖片數、解析度成正比。CPU 解碼、縮放亦可能成為瓶頸，要計入 TTFT。
- **重複圖片可以 cache 編碼器輸出。** 同一張圖（內容 hash 相同、同一模型同前處理設定）再出現時，可以重用視覺編碼器輸出，慳返編碼。但呢個 **唔等於** 慳晒語言模型 prefill：視覺 token 之後仲要喺語言模型入面計 KV，除非連語言模型嘅 prefix KV 都命中。
- **Prefix cache 對圖片要按內容識別。** 語言模型 prefix KV 重用要求前綴完全一致。圖片位置通常用佔位符表示，所以 cache key 要包含圖片內容 hash（同前處理、模型版本），否則兩張唔同圖可能被當成同一前綴，或者同一張圖冇命中。圖片前面有任何文字變咗，後面圖片嘅 KV 都唔能重用。
- **多輪對話會重複帶圖。** 如果每輪都將歷史圖片再傳一次，就要考慮編碼器 cache 同 prefix cache；如果歷史圖片被移走、縮細或換成描述文字，前綴會斷。
- **圖文混批會互相影響。** Continuous batching 每一步有 token 預算。一個帶幾張高解析度圖嘅請求，prefill 可能有幾千 token，會佔用該步預算，令同行 decode 請求嘅逐步延遲（ITL）抖動。做法：chunked prefill 將長 prefill 切塊；限制單請求圖片數同解析度；高圖片流量可以分流到另一個池。
- **Batch 內形狀差異大。** 圖片請求同純文字請求嘅序列長度差異好大，排程要按 token 數而唔係按請求數估負載。按請求數做限流會低估帶圖請求。
- **輸入限制同安全。** 限制圖片大小、尺寸、格式、數量；下載外部 URL 要防 SSRF、超時、過大檔案。圖片入面嘅字可以被當成指令（視覺 prompt injection），圖片同 OCR 文字當資料，唔放 system。
- **容量估算要用 token。** 將每張圖換算成視覺 token，再加文字 token，計 prefill 吞吐同 KV 顯存。配額同計費亦應按 token，而唔係按「一張圖」。
- **指標。** 每請求圖片數同視覺 token 數分佈、TTFT p50／p99（分純文字／帶圖）、ITL p99、視覺編碼器耗時、編碼器 cache 命中率、prefix cache 命中率、KV 使用率、因圖片超限被拒比例。

## 常見追問（連答案）

**Q1：用戶話「我只係傳一張截圖」，點解延遲同成本高咗咁多？**  
A：因為截圖會被展開成幾百到幾千個視覺 token。呢啲 token 要過語言模型 prefill，並佔 KV 顯存。高解析度截圖、多張圖，成本可以接近甚至超過長文本。要睇實際視覺 token 數，唔好用檔案大小判斷。

**Q2：Cache 咗視覺編碼器輸出，係咪就唔使再 prefill？**  
A：唔係。編碼器 cache 只慳「圖片 → 視覺 token」呢一步。視覺 token 進入語言模型之後，仍然要計 KV，除非 prefix KV cache（GPU 或 offload 層）命中，而且前綴從開頭完全一致。兩者係兩個 cache，要分開量命中率。

**Q3：點解帶圖請求會令其他用戶串流輸出一頓一頓？**  
A：Continuous batching 同一步會處理新請求 prefill 同舊請求 decode。帶圖請求 prefill 好長，會食咗該步大部分 token 預算，decode 被拖慢。可以用 chunked prefill、限制圖片 token、或者將重圖片流量分流。

**Q4：多圖 RAG（例如命中幾頁掃描件）點樣控制成本？**  
A：限制入 prompt 嘅頁數；按需要裁區域或降解析度；能用文字／OCR 回答就唔好全部塞圖；命中頁排序後只取前幾頁。引用要對應頁碼。費率、金額類問題最好走結構化資料，唔靠模型睇圖讀數。

**Q5：Prefix cache 對圖片有咩正確性風險？**  
A：如果只用佔位符而冇圖片內容，兩張唔同圖可能共用錯誤 KV，答案會錯。Key 要包含圖片內容 hash、前處理設定、模型版本。租戶私有圖片唔好跨租戶共享 cache。

**Q6：點樣做容量規劃？**  
A：收集流量中每請求嘅圖片數、解析度，換算視覺 token 分佈，加文字 token。用 p95／p99 token 數估 prefill 時間同 KV 佔用，再推併發。壓測要包含真實圖片比例，唔好只用純文字壓測。

## 小練習

**題：** 交易所客服準備上線多模態模型，用戶可以上傳 App 截圖、轉帳記錄截圖問問題。同事方案：「圖片當一個輸入單位計限流；全部用最高解析度，保證睇得清細字；唔設每請求圖片上限；同現有純文字聊天共用一個推理池，按請求數做負載均衡；上線只睇平均延遲。」你會點評同點改？

**參考答案：**

1. **按 token 計，唔按圖片數。** 一張高解析度圖可以等於大量視覺 token。限流、配額、負載均衡都要按文字 token＋視覺 token 估算。
2. **解析度按任務揀。** 最高解析度 token 最多、prefill 同 KV 最貴。可以預設較低解析度，只有需要讀細字嘅場景先提高；金額、交易號等關鍵數字最好引導用戶提供文字，或者用 OCR 後對賬，唔好只靠模型睇圖。
3. **設上限。** 每請求圖片數、尺寸、檔案大小、格式；外部 URL 要防 SSRF 同超時。
4. **保護純文字流量。** 帶圖長 prefill 會令共用池 ITL 抖動。開 chunked prefill；按 token 負載分流；圖片流量大時考慮獨立池。
5. **Cache。** 重複圖片用內容 hash 做編碼器 cache；prefix cache key 包含圖片 hash、前處理同模型版本；私有截圖唔跨用戶共享。
6. **安全。** 截圖入面可能有指令文字，當資料處理；截圖可能含個人資料，日誌、cache 要有保留期同刪除。
7. **驗收指標：** 分純文字／帶圖嘅 TTFT 同 ITL p50／p99、每請求視覺 token 分佈、編碼器耗時、兩個 cache 命中率、KV 使用率、超限拒絕率。平均延遲會掩蓋帶圖請求嘅尾延遲。
