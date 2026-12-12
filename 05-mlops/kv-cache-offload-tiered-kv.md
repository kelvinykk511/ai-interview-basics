# KV Cache Offload／分層 KV Store（GPU → CPU → SSD）

> 2026-12-12 · AI warm-up · 工程面試向  
> KV 分頁同 GPU 內 prefix cache 見 [paged-attention-prefix-kv.md](./paged-attention-prefix-kv.md)；KV 量化見 [kv-cache-quantization.md](./kv-cache-quantization.md)；P/D 分離見 [prefill-decode-disaggregation.md](./prefill-decode-disaggregation.md)；API 層 prompt cache 見 [prompt-caching-cost.md](./prompt-caching-cost.md)。**本篇講：GPU 顯存放唔落或者已經淘汰咗嘅 KV，點樣搬去 CPU 記憶體／本機 SSD／遠端儲存，下次命中時搬返嚟，慳返 prefill；點解佢唔係「加大顯存」，邊啲 KV 值得搬，同埋命中率、傳輸同隔離點驗。**

## 人話

LLM 每處理一段文字，會為每個 token 喺每一層計出 K、V 兩個向量，存低做 **KV cache**，之後生成唔使重計前文。KV cache 通常放 GPU 顯存。問題係：顯存有限。請求一多、context 一長，引擎會將舊嘅 prefix KV 淘汰，騰位畀進行中嘅請求。

好多流量其實會重複用同一段前文：多輪對話每輪都帶住成段歷史；agent 每一步都帶住同一段 system prompt、工具定義同之前嘅步驟；RAG 可能重複命中同一批文檔。如果上一次嘅 KV 已經被淘汰，下次就要重新 prefill，TTFT 同算力都浪費。

**KV cache offload** 就係喺 GPU 下面加多層較平、較大嘅儲存：CPU 記憶體、本機 SSD，甚至遠端物件儲存或共享 KV 服務。GPU 淘汰某個 prefix 之前，先將佢嘅 KV 寫落下一層；下次請求嘅前綴命中時，將 KV 搬返 GPU，只 prefill 未命中嗰段。

後端類比：似 cache 分層。GPU 係 L1，CPU 記憶體係 L2，SSD 係 L3。重點係 **用空間換重算**：命中就慳 prefill，但搬運要時間，而且搬運通道（PCIe、網絡）比 GPU 顯存慢好多。

## 面試短答

- **解決咩問題。** 擴充 prefix KV 嘅有效容量，令已被 GPU 淘汰嘅前綴仍然可以重用，減少重複 prefill，降低 TTFT，提高 prefill 吞吐。佢 **唔會令單個請求嘅進行中 KV 變細**，亦唔等於 GPU 顯存變大。
- **同 GPU 內 prefix cache 嘅關係。** PagedAttention 嘅 prefix cache 喺 GPU 顯存內共享同一前綴嘅 block，容量受顯存限制。Offload 係下一層：GPU 放唔落嘅 prefix 放到 CPU／SSD，容量大好多，但每次命中要搬。兩者通常一齊用：先查 GPU，miss 再查 CPU，再 miss 查 SSD。
- **同 KV 量化唔同軸。** 量化係將每個 KV 元素嘅位元數減少，同一塊顯存裝更多 token。Offload 係將 KV 搬去另一個儲存層。可以疊加，但 offload 出去嘅 KV 要記低佢係咩精度同格式。
- **同 P/D 分離唔同。** P/D 分離係將 prefill 同 decode 放到唔同 GPU，KV 由 prefill 卡傳到 decode 卡，係同一次請求內嘅交接。Offload 係跨請求、跨時間保存 KV 供之後重用。兩者都可以用類似嘅 KV 傳輸機制。
- **邊啲 KV 值得 offload。** 會再被用到嘅前綴：多輪對話歷史、固定 system prompt 同工具定義、熱門文檔前綴、agent 長軌跡。一次性、唔會再出現嘅請求 KV，搬出去只係浪費頻寬同儲存。
- **搬運成本決定值唔值。** 從 CPU 經 PCIe 搬 KV 返 GPU，或者從 SSD／遠端讀，都比直接喺 GPU 讀慢。要比較「搬返嚟嘅時間」同「重新 prefill 嘅時間」。前綴越長，重算越貴，搬運越著數；前綴短，可能重算更快。另外，傳輸可以同其他請求嘅計算重疊，唔一定全部串行加落延遲。
- **命中只可以係精確前綴。** KV 依賴之前所有 token。只有從第一個 token 開始完全一致嘅前綴先可以重用；中間有一個 token 唔同，之後嘅 KV 都唔能用。所以 prompt 佈局要「固定放前、變動放後」：system、工具定義、歷史放前，時間戳、request id 唔好放最前。
- **Key 要包含會改變 KV 嘅嘢。** 模型版本、tokenizer、LoRA adapter、KV 精度／量化設定、位置編碼設定。換模型或換 adapter 之後，舊 KV 唔可以再用，要分 namespace 或失效。
- **多租戶隔離。** Offload 儲存同 GPU prefix cache 一樣要防串台。共享只限內容完全相同而且允許共享嘅前綴；租戶私有內容嘅 KV 唔好放入跨租戶可命中嘅池，或者 key 帶租戶。SSD／遠端儲存上嘅 KV 同原文一樣敏感，要加密、權限同刪除。
- **淘汰同容量。** CPU／SSD 都有上限，要有淘汰策略（例如 LRU）同容量監控。遠端共享 KV 可以令多個副本共用命中，但加網絡延遲同一致性問題。
- **指標。** 各層命中率、從 offload 載入嘅 token 數 vs 重算 token 數、TTFT p50／p99、載入延遲、寫入頻寬、淘汰次數、GPU prefill 利用率。

## 常見追問（連答案）

**Q1：KV offload 係咪等於加大 GPU 顯存？**  
A：唔係。進行中請求嘅 KV 仍然要喺 GPU，先可以逐 token decode。Offload 主要保存已經唔喺 GPU、但之後可能重用嘅 prefix KV，命中時搬返嚟慳 prefill。併發上限仍然受 GPU KV 顯存限制。

**Q2：幾時 offload 命中反而比重新 prefill 慢？**  
A：前綴短、重算本身好快時；或者儲存層慢（SSD、遠端網絡擁塞）、同時好多請求搶同一條傳輸通道時。要量測載入延遲同 prefill 時間，必要時設門檻：前綴太短就唔 offload 或唔從慢層載入。

**Q3：多輪對話點解特別適合？**  
A：第 N 輪嘅 prompt 通常包含前面所有輪次，係上一輪前綴嘅延伸。如果上一輪 KV 仲喺 CPU／SSD，就可以載入，只 prefill 新增部分。但前提係歷史冇被改寫：如果中間做咗摘要、截斷或重新排序，前綴就唔一致，命中會斷。

**Q4：RAG 場景有咩坑？**  
A：如果每次檢索到嘅文檔或排序唔同，放喺前面嘅文檔一變，後面所有內容嘅前綴都斷。可以將固定 system 放最前，或者對穩定文檔用固定順序；但唔好為咗 cache 命中而犧牲檢索品質或 context packing 嘅順序策略。文檔更新後，舊 KV 對應舊內容，要跟知識庫版本失效。

**Q5：換咗 LoRA adapter 或 KV 量化設定，舊 offload KV 仲用得嗎？**  
A：一般唔用得。Adapter 會改變模型計算，KV 內容唔同；KV 精度或格式唔同亦唔能直接混用。Key 或 namespace 要包含模型版本、adapter、KV dtype 等，切換時失效或分開存。

**Q6：Offload 到 SSD 或遠端有咩安全問題？**  
A：KV 可以由反演或模型行為洩露前文資訊，應視為同 prompt 同級敏感。要加密、限制存取、設定保留期；用戶要求刪除時，GPU、CPU、SSD、遠端各層都要刪。多租戶 key 要防錯誤共享。

## 小練習

**題：** 交易所內部客服 agent，自建推理引擎。每一步都帶住約 6k token 嘅 system prompt＋工具定義，再加對話歷史同工具結果，一個任務平均十幾步。監控顯示 GPU prefix cache 命中率低，因為併發高、KV 經常被淘汰，TTFT p99 高。同事方案：「開 KV offload 到 CPU 同 SSD，所有請求嘅 KV 都寫出去；prompt 最前面加每次唔同嘅時間戳方便排查；所有租戶共用一個 offload 池；上線只睇 GPU 顯存有冇下降。」你會點評同點改？

**參考答案：**

1. **唔好所有 KV 都寫出去。** 只 offload 會重用嘅前綴（固定 system＋工具定義、多步 agent 軌跡、多輪歷史）。一次性 KV 寫出去浪費 PCIe／SSD 頻寬同容量。
2. **時間戳唔好放最前。** KV 重用要求從頭開始精確一致，最前面一個 token 唔同，後面全部 miss。時間戳、request id 移到後面，或者放入日誌而唔放入 prompt。固定 system＋工具定義放最前。
3. **分層查找。** 先 GPU prefix cache，再 CPU，再 SSD；量測每層載入延遲對比重算時間，短前綴或慢層命中可能唔著數。傳輸盡量同計算重疊。
4. **租戶隔離。** 共用 system＋工具定義可以共享；含租戶資料、對話歷史、工具結果嘅 KV 唔好跨租戶可命中，key 帶租戶或分開池。SSD 上 KV 加密、有保留期，刪除要覆蓋各層。
5. **Key 包含版本。** 模型、tokenizer、LoRA adapter、KV 精度設定；知識庫或工具定義改版要失效。
6. **歷史改寫要留意。** 如果 agent 中途摘要或截斷歷史，前綴會斷，命中率會跌，要喺指標度分開睇。
7. **驗收指標：** 各層命中率、載入 vs 重算 token 比例、TTFT p50／p99、載入延遲、寫入頻寬、淘汰次數、跨租戶錯誤命中為 0。GPU 顯存下降唔係目標，TTFT 同 prefill 節省先係。
