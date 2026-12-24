# RoPE 與長上下文擴展（工程視角：位置編碼、YaRN 與 Effective Context）

> 2026-12-24 · AI warm-up · 工程面試向  
> Sliding Window Attention 見 [sliding-window-attention-serving.md](./sliding-window-attention-serving.md)；長上下文 vs RAG 見 [long-context-vs-rag.md](../04-prompt-rag/long-context-vs-rag.md)；Context Packing 見 [context-packing-lost-in-the-middle.md](../04-prompt-rag/context-packing-lost-in-the-middle.md)。**本篇講：Transformer 點靠 RoPE（Rotary Position Embedding）知道字詞順序、點解唔可以隨便改 config 拉長 `max_position_embeddings`、YaRN／NTK 擴窗係點做，以及生產長上下文嘅有效長度（Effective Context）同 Serving 坑。**

## 人話

Self-Attention 本身似一個無序嘅 HashSet：你把「張三轉賬給李四」同「李四轉賬給張三」塞入去，如果冇位置資訊，模型睇落完全一樣。現代開源 LLM（Llama、Qwen、DeepSeek、Mistral 等）幾乎全部用 **RoPE（旋轉位置編碼）** 嚟標記次序。

你可以把 RoPE 想像成**一組唔同轉速嘅鐘錶指針**：每個 token 嘅 Query 同 Key 向量都會按佢嘅位置 $m$ 旋轉一個角度（高頻維度轉得快，記近距離細節；低頻維度轉得慢，記遠距離順序）。做 Attention 內積時，兩個向量嘅夾角只取決於佢哋嘅**相對距離 $m - n$**。

咁點解訓練時係 8K 上下文嘅模型，唔可以喺部署 config 度直接改 `max_model_len = 131072` 就當 128K 用？因為指針轉超過訓練見過嘅圈數（**位置外推 Out-of-Distribution**），注意力分數會即刻崩潰、亂吐亂碼。所謂 **PI（位置插值）／NTK-aware／YaRN**，本質就係**將錶盤刻度調密或者調慢低頻指針轉速**（再配少量長文本繼續訓練），令原本 8K 嘅刻度可以塞得落 128K 嘅距離。

## 面試短答

- **點解主流 LLM 用 RoPE 而唔係早期嘅絕對位置編碼？** 因為 RoPE 喺 Attention 計算內積嗰陣天然體現**相對位置距離（$m - n$）**，同時唔會佔用額外可學習參數，而且兼容 KV Cache（每個 token 生成時按自己位置旋轉一次就存低，後續唔使重算）。
- **唔好以為改大 `max_model_len` 或開 RoPE scaling 就無痛變 128K：**
  - **直接外推（無 scaling）：** 超出訓練長度即刻出現 PPL（困惑度）爆炸同重複亂碼；
  - **線性插值（PI）：** 將所有頻率等比例壓縮，雖然唔會爆，但高頻維度被壓太密，會傷咗近距離細節辨識；
  - **NTK-aware／YaRN（主流方案）：** 分頻處理——**保留高頻維度唔壓（保近距離精準度），只拉慢低頻維度（擴遠距離容量）**，再加上注意力溫度縮放（attention temperature scaling）同少量長文持續訓練（continue pretraining），先至可以穩定擴窗。
- **標稱 Context Window ≠ 有效上下文（Effective Context Length / Context Rot）：** 模型 API 寫支援 128K 甚至 1M，唔代表塞滿 128K 都仲答得準。實測好多模型去到 32K–64K 之後，多跳推理、精確指令跟隨、搵衝突條件嘅準確率就開始斷崖下跌（所謂 **Context Rot**）。**大海撈針（NIAH）單針測試過到唔代表多跳推理過到**，評測一定要用你業務真實長度嘅多事實對照集。
- **Serving 側嘅雙重暴擊：Prefill 二次方算力 + KV Cache 線性暴漲。** Full Attention 下，128K prompt 嘅 prefill 計算係 $O(L^2)$，單條長請求可以霸住 GPU 幾秒甚至幾十秒，拖垮同機短請求 TTFT（必須靠 **Chunked Prefill** 同 **Prefill-Decode 分離** 緩解）；同時 KV Cache 顯存同長度成正比，單條 128K 請求可能食晒幾十 GB 顯存，直接壓低併發度。
- **KV Cache Prefix 命中同 RoPE 位置係死綁嘅：** 因為 Key 向量已經旋轉咗絕對位置 $m$，只有**前綴完全一模一樣（由位置 0 開始連續相同）**先可以直接複用 KV Cache；如果中間插入或刪改咗前面 10 個字，後面所有 token 嘅位置編號 $m$ 全部偏移，成段 KV Cache 都要重算。

## 常見追問（連答案）

**Q1：點解話『單針大海撈針（Needle-in-a-Haystack, NIAH）全綠』喺工程選型上好容易誤導人？**  
A：NIAH 只係叫模型喺大堆無關廢話入面搵出一句明顯異類嘅密鑰（純檢索式記憶），好容易攞 99%。但真實業務（例如塞 10 份交易所合規制度同用戶流水去核對邊條規則衝突）係**多針推理 + 干擾項排除 + 邏輯聚合**。工程選型要跑 RULER／NoLiMa 呢類多跳長文評測，或者直接用自己業務嘅長文對賬／合規題按長度分桶（8K／32K／64K／128K）測退化曲線。

**Q2：喺 vLLM／SGLang 部署開源模型時，有人建議直接喺啟動參數開 `rope_scaling: yarn` 把 32K 模型硬拉去 128K，有咩風險？**  
A：兩個大坑：（1）如果該模型權重本身冇喺 YaRN 配置下做過長文續訓，**免訓練（zero-shot）開 YaRN 喺短文本上可能已經輕微傷品質，而且長文本尾端依然會嚴重退化**；（2）`rope_scaling` 改變咗位置編碼分佈，開咗之後必須把成條 benchmark（包括短文本回歸 + 長文本切片）重跑一次，同時重算 KV Cache 顯存上限，否則單條 128K 請求直接觸發 OOM 或驅逐晒其他併發請求。

**Q3：既然 RoPE 綁死咗位置編號，如果我有 5 份文件做 RAG，每次順序唔同，點解 Prompt Caching 命中率咁低？**  
A：就係因為 RoPE 令每個 token 嘅 Key 依賴佢由第 0 位數起嘅絕對位置。就算 5 份文件內容完全一樣，排成 `[A, B, C]` 同 `[B, A, C]` 嘅前綴已經由第 0 位開始唔同，Prefix Cache 完全 miss。工程做法係：**靜態系統提示詞 + 工具定義放最前，多文件按穩定規則（例如 `doc_id` 排序）固定順序**，動態用戶問題同時間戳放最後。

**Q4：長上下文模型越嚟越平，係咪以後可以直接把所有文件塞入 200K 上下文，唔使做 RAG？**  
A：唔係二選一，而係**互補**。文件量細且固定（例如幾萬 token 嘅單份合約／程式碼模組），直接塞長上下文配 Prompt Caching 簡單又少切塊丟語境問題；但面對海量動態知識庫（百萬級工單、每日更新嘅交易所公告同費率表）或者嚴格文件級 ACL 權限隔離，全塞入去唔單止會撞 Context Rot、拉高 TTFT 同成本，仲做唔到細粒度權限與版本控制，所以主流依然係 **RAG 粗篩到精準幾篇 → 長上下文精讀推理**。

## 小練習

**題：** 團隊部署咗一個原生支援 32K 嘅開源 70B 模型做內部合規文件審查。業務方想一次塞入 100K 嘅合規手冊，有工程師提出三個改動：（1）直接喺 vLLM 啟動參數開 YaRN 把窗口拉去 128K，完全唔做續訓亦唔跑短文回歸；（2）用「喺 100K 廢話入面藏一個 6 位數字密碼叫模型搵返出嚟」做驗收，見到 100% 命中就決定上線；（3）每次請求將「當前精確到秒嘅時間戳」放喺 System Prompt 第一行，後面再貼 100K 手冊。請指出三個問題嘅根因同改法。

**參考答案：**

1. **免訓練硬開 YaRN 兼無回歸測試：** 32K 原生模型未經長文續訓就硬拉 4 倍去 128K，唔單止 64K–128K 區間容易出現嚴重 Context Rot，仲可能拖低原本 8K–32K 短請求嘅準確率，而且單條 100K 請求會暴食 KV Cache 顯存同 prefill 算力。  
   **改法：** 優先換原生支援 128K 嘅權重（或者先評估係咪用 RAG 檢索出相關章節而唔使全塞 100K）；若真要用 YaRN，必須分長度桶（8K／32K／64K／100K）跑齊短文回歸 + 長文壓測，並喺 serving 開啟 Chunked Prefill 同嚴格限制長請求併發配額。
2. **單針 NIAH 唔代表真實合規推理能力：** 搵 6 位密碼只係簡單檢索，合規審查需要跨章節對照條款、搵例外條件同衝突規則，兩者難度完全唔同。  
   **改法：** 用真實合規審查題做分長度 eval（例如故意喺唔同章節放互斥條款、例外清單、過期版本日期），同時檢查引用準確率同遺漏率。
3. **動態時間戳放最前徹底破壞 RoPE Prefix Cache：** 因為 RoPE 位置同前綴逐 token 鎖死，第 1 行每秒變一次，令後面 100K 手冊嘅 KV Cache 次次 0% 命中，每次都要重做幾十秒嘅 100K prefill，成本同延遲全部爆表。  
   **改法：** 將不變嘅 **System Prompt + 100K 靜態合規手冊放喺最前**，把「當前時間戳、用戶問題、動態變數」移到整個 prompt 嘅**最尾端**，先至可以最大化 Prefix Cache 複用率。
