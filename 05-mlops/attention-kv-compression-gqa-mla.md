# Attention KV 記憶體壓縮架構（MHA vs MQA vs GQA vs DeepSeek MLA 工程視角）

> 2026-12-26 · AI warm-up · 工程面試向  
> PagedAttention 見 [paged-attention-prefix-kv.md](./paged-attention-prefix-kv.md)；KV Cache 量化見 [kv-cache-quantization.md](./kv-cache-quantization.md)；RoPE 位置編碼見 [rope-long-context-extension.md](./rope-long-context-extension.md)。**本篇講：點解 LLM Decode 階段會被 KV Cache 顯存同頻寬卡死、Attention 點由 MHA 演進到 GQA 再到 DeepSeek 嘅 MLA（Multi-head Latent Attention），以及多卡 TP 部署同 Weight Absorption 嘅工程坑。**

## 人話

LLM 生成回覆嘅 Decode 階段，本質係 **Memory-bandwidth bound（記憶體頻寬受限）**，唔係 GPU 算力唔夠。你可以類比後端查 Redis：每生成 1 個新字，GPU 都要把前面幾萬個字嘅 **KV Cache（Key / Value 快取）** 由 HBM 顯存成塊搬一次入計算單元。KV Cache 越大，搬運越慢（每字延遲 ITL 飆高），同時單張卡塞得落嘅併發請求數（Batch Size）亦越少。

為咗縮細 KV Cache，模型架構演進咗四代：

- **MHA（Multi-Head Attention，早期標準）：** 例如 32 個 Query Head，每個都各自存一套獨立嘅 Key 同 Value。好似 32 個微服務各自 copy 一份完整嘅用戶大寬表——資料最全，但顯存同頻寬最爆。
- **MQA（Multi-Query Attention）：** 所有 32 個 Query Head **共用同一套** KV（1 份）。最慳顯存，但表達能力容易跌、訓練唔夠穩。
- **GQA（Grouped-Query Attention，Llama 3 / Qwen 主流）：** 折衷方案——把 32 個 Query Head 分成 8 組，每組 4 個頭共用 1 套 KV。KV 體積即刻縮到 1/4（甚至 1/8），品質幾乎無損。
- **MLA（Multi-head Latent Attention，DeepSeek-V2/V3/R1 代表）：** 換咗條思路——唔係靠「少存幾組頭」，而係**把每個 token 嘅 K 同 V 聯合壓縮成一個極短嘅低維潛在向量 $c_{KV}$（Latent Vector）存入 KV Cache**（好似 Redis 只存壓縮過嘅 512-byte 精簡快照，而唔存 16KB 全量欄位）。推理解碼時再利用矩陣乘法結合律做 **Weight Absorption（權重吸收）**，直接喺低維空間同 Query 計 Attention，連「解壓回大寬表」嘅頻寬都慳返。

## 面試短答

- **點解縮細 KV Cache 係 Serving 降本提速嘅第一槓桿？** Decode 階段每個 token 嘅計算量好細，但要讀取全部歷史 KV Cache；KV 體積縮細 4–10 倍，意味住**單卡可以同時跑多幾倍併發請求**，而且讀取 HBM 嘅時間大幅縮短，直接同時改善 **吞吐（Throughput）同 ITL（Inter-Token Latency）**。
- **MHA → MQA → GQA → MLA 嘅核心取捨：** 本質係「**用少量額外計算量，換取大幅 HBM 顯存容量與頻寬節省**」。GQA 實現簡單、生態最成熟；MLA 壓縮率更高（同級表現下 KV Cache 可比 MHA 縮細超過 90%），喺長上下文＋高併發場景優勢最明顯。
- **MLA 兩大必考工程細節：**
  1. **Weight Absorption（權重吸收）：** 推理 Decode 時唔會把低維 $c_{KV}$ 還原成完整多頭 K/V 再算（否則頻寬依然爆），而係把上投影矩陣 $W^{UK}$ 預先乘入 Query 權重 $W^Q$，直接用低維 $c_{KV}$ 算 Attention。
  2. **Decoupled RoPE（解耦旋轉位置編碼）：** 如果直接喺 $c_{KV}$ 上面加 RoPE，依賴位置編號 $m$ 嘅旋轉矩陣夾喺中間會破壞矩陣結合律，令權重吸收失效。所以 MLA 專登抽出一小段獨立維度專門載 RoPE（$k^R$），主體部分就保持無位置旋轉、順利吸收。
- **架構屬性唔係部署開關：** GQA 定 MLA 係**模型預訓練時定死嘅權重結構**，唔可以喺 vLLM／SGLang 靠改一個啟動參數就把 GQA 模型變成 MLA。
- **正交疊加：** GQA／MLA 解決嘅係「架構層 KV 體積」，可以同 **PagedAttention（記憶體碎片管理與 Prefix 共用）**、**KV Cache FP8/INT8 量化（數值精度壓縮）** 疊加使用。

## 常見追問（連答案）

**Q1：GQA 模型做多卡 Tensor Parallelism（TP）部署時，KV Head 數同 TP 數有咩經典踩坑？**  
A：TP 會把 Attention 頭均分落唔同 GPU。如果一個 70B GQA 模型只有 **8 個 KV Head**，但你硬開 `TP=16`，每張卡分唔到整數個 KV Head，引擎要麼直接報錯，要麼要**跨卡複製（replicate）KV Head**——結果顯存冇再進一步平攤，仲多咗 16 卡 All-Reduce 通訊開銷，延遲反而變差。工程上 TP 數通常要**整除 KV Head 數**（8 個 KV Head 最多配 TP=8，想再加卡應改用 Data Parallel / 多副本或 PP）。

**Q2：既然 MLA 壓縮率咁高，係咪所有場景都一定比 GQA 快？**  
A：唔一定。MLA 嘅吸收計算路徑會增加少量 FLOPs，而且高度依賴推理框架有冇針對性寫好嘅優化 Kernel（例如 FlashMLA）。喺**短上下文、低併發**場景，瓶頸未必喺 KV Cache 顯存，MLA 同 GQA 差距唔大；去到**長上下文（32K–128K）＋高併發 Batch** 時，GQA 好快撞爆顯存被迫踢請求（Preemption），MLA 嘅高吞吐優勢先會完全拉開。

**Q3：點解 MLA 喺 Prefill 階段同 Decode 階段嘅計算路徑有時唔一樣？**  
A：因為 Prefill 係 **Compute-bound（算力受限）**，一次要算幾萬個 token 嘅 Attention，直接展開（標準 Attention 路徑）用 Tensor Core 矩陣乘反而 FLOPs 更少、更快；去到 Decode 階段係 **Memory-bound（頻寬受限）**，每次只算 1 個新 token，先切換去 **Weight Absorption 吸收路徑**，慳返讀取全量 K/V 嘅頻寬。現代推理引擎（如 SGLang / vLLM）會按階段動態揀路徑。

**Q4：有咗 GQA／MLA，仲使唔使做 KV Cache 量化（FP8）或 Prefix Caching？**  
A：要，三者互補唔衝突。GQA／MLA 減少每個 token 要存幾多個浮點數；FP8 量化把每個浮點數由 2 bytes 砍到 1 byte；Prefix Caching（RadixAttention / Automatic Prefix Caching）令多條請求共用相同系統提示詞嘅 KV 塊、連 Prefill 都慳埋。但要注意：MLA 嘅低維 $c_{KV}$ 已經高度壓縮，再做進取量化（例如 INT4）時**精度敏感度通常高過 MHA**，上線前必須跑長文回歸評測。

## 小練習

**題：** 團隊要部署一個原生 70B GQA 模型（32 個 Query Head、8 個 KV Head）服務內部工單分析系統。有工程師提出：（1）為咗壓低延遲，直接把單實例開到 `TP=16`（16 張卡跑一個副本）；（2）話「聽講 DeepSeek MLA 可以慳 90% KV 顯存，我哋喺 vLLM 啟動參數開個 MLA flag 就得」。請指出兩個問題同正確做法。

**參考答案：**

1. **`TP=16` 超出 8 個 KV Head 上限：** 8 個 KV Head 無法均分落 16 張卡，強行開 TP=16 會被迫複製 KV Head 兼放大跨卡（甚至跨節點）All-Reduce 通訊延遲。  
   **改法：** 單副本最多開到 `TP=8`（甚至視乎量化與顯存用 `TP=4`），多出嚟嘅 GPU 應該做 **Data Parallel（開多幾個獨立副本配 Load Balancer）** 嚟拉高總吞吐同容錯。
2. **MLA 係模型架構，唔係推理引擎開關：** GQA 權重根本冇訓練過低秩壓縮矩陣 $W^{DKV}$ 同解耦 RoPE，vLLM 冇可能靠一個 flag 把 GQA 模型變出 MLA。  
   **改法：** 喺現有 GQA 模型上要再慳 KV 顯存，應該用**同架構兼容嘅工程手段**：開 PagedAttention + Prefix Caching、測試 **FP8 KV Cache 量化**、或者喺業務層縮短無效歷史上下文；如果真係要食 MLA 嘅極致長文高併發紅利，就要選型本身採用 MLA 架構嘅模型（例如 DeepSeek 系列）並確認推理引擎已支援其專用 Kernel。
