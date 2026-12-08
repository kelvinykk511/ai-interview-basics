# LLM listwise rerank（RankGPT 類）vs cross-encoder：一齊睇一串候選再排次序，唔係逐對打分

> 2026-12-08 · AI warm-up · 工程面試向  
> 兩段式 rerank 見 [reranker-production.md](./reranker-production.md)；hybrid 見 [hybrid-search-rerank.md](./hybrid-search-rerank.md)；ColBERT late interaction 見 [colbert-late-interaction.md](./colbert-late-interaction.md)；組裝順序見 [context-packing-lost-in-the-middle.md](./context-packing-lost-in-the-middle.md)；judge 偏差見 [llm-as-judge-calibration.md](./llm-as-judge-calibration.md)。**本篇講：pointwise／pairwise／listwise 點分、RankGPT 式 permutation 同 sliding window、位置偏差同輸出解析、延遲成本點解通常令佢做唔到默認精排，以及點樣用級聯而唔係全量取代 cross-encoder。**

## 人話

Cross-encoder 精排係 **逐對** 做：每一對 `(query, 文檔)` 獨立打一個分數，再按分數排序。兩篇候選互相睇唔到對方。

**Listwise** 係另一種：把一串候選 **一齊** 放進同一個 LLM prompt，叫模型直接輸出一個排列，例如 `[3] > [1] > [4] > [2]`。RankGPT 一類做法就係用生成模型做呢種 permutation。候選多過上下文窗口時，用 **sliding window** 由列表尾部往前推，令較相關嘅文檔逐個窗往上冒，有啲似氣泡排序。

後端類比：cross-encoder 像每個候選各自過同一個評分函數，分數可以排序、可以設閾值；listwise 像把一疊工單攤開，叫一個人一次比較「邊張最貼題」，佢交返一個次序，未必交一個可比較嘅分數。面試官想聽：輸出係排列唔係分數、sliding window 唔係全域一次比較、位置偏差、解析失敗要降級、成本同延遲、只適合級聯裡嘅高價值子集。

## 面試短答

- **三個排序學習名詞先分清。** Pointwise：每個 `(q, d)` 獨立一個相關分。Pairwise：比較兩篇邊篇更相關。Listwise：一次對一整列輸出次序。生產裡常見嘅 BERT 類 cross-encoder **推理時係 pointwise**；訓練損失可以係 pointwise／pairwise／listwise，但上線仍係逐對前向再排序。LLM listwise（RankGPT）係 **推理時** 把多篇放進同一次上下文，輸出排列。
- **排列 ≠ 分數。** Cross-encoder 嘅分數至少可以喺 **同一個 query 內** 排序，再經校準做「全部唔相關就拒答」。Listwise 交返嘅係次序。你可以按名次用，但冇一個已校準嘅相關分。要閾值拒答，仍然要另一個打分器，或者另外問模型，唔好把名次 1 當成「夠相關」。
- **Sliding window 係為咗上下文放唔晒。** 由尾向頭滑：每個窗內重排，窗與窗有重疊，相關文檔可以跨窗往上冒。代價係 **多次** LLM 呼叫。窗內先見到一組，唔等於 100 篇喺同一次前向裡互相比過。窗太大就貴、易截斷；窗太細、重疊太少，遠處嘅相關文就冒唔上。
- **位置偏差。** 同一批候選，喺 prompt 裡嘅先後次序會改變模型排出嘅名次。Lost-in-the-middle 亦會令中段候選較難被認真比較。所以單次 listwise 結果唔好當穩定金標。線上若用，要記錄輸入次序；評估時打亂候選次序再跑，睇名次穩唔穩。
- **輸出要當不可信解析。** 模型可能漏 id、重複 id、寫出唔存在嘅 id、前面加一段解釋、或者拒絕排序。只接受「已知候選 id 的一個排列」。缺嘅 id 按降級排序補喺後面，唔好當佢已被判不相關而丟掉。非法就整段降級到 cross-encoder 或 RRF 原排序，並打 metric。
- **成本同延遲通常高過 cross-encoder。** 輸入 token 大約係「候選數 × 每篇長度 × 窗數」。長 chunk 再乘上去。輸出仲要逐 token 寫排列。Cross-encoder 係 K 次較短嘅編碼前向，可以 batch。所以 listwise 很難塞進「rerank 一百多毫秒」呢類預算。150ms 級超時多數會直接降級。
- **長文一樣會被截。** 每個候選都要擠入同一個 prompt，為咗塞得落會截短。答案喺 chunk 尾，listwise 一樣睇唔到。截斷策略要同 cross-encoder 一樣講清楚，唔好以為「LLM 上下文長」就自動睇晒。
- **幾時先有理由用。** 低 QPS、高價值、而且相關性要 **比較條件**：例如「邊篇係而家生效嘅費率」「VIP 檔同普通檔邊篇先啱」。自然語言準則較易寫進 listwise prompt。一般「邊篇較相關」嘅客服問答，cross-encoder 通常已經夠，而且穩。
- **落地係級聯，唔係替換。** Hybrid 召回 → ACL 先過濾 → cross-encoder 收到較細集合（例如 top-20）→ 只有路由命中嘅高價值／灰區 query，先對呢個細集合做 listwise。Listwise 掛、超時、解析失敗，用 cross-encoder 次序。離線可以用 LLM 排列當教師標籤，蒸餾一個細 reranker，線上仍然走細模型。
- **評估唔好只報平均 nDCG。** 加：解析失敗率、非法 id 率、打亂輸入次序後嘅名次穩定度、p95、每千次 token 成本、高價值切片同 exact-id 切片。平均 nDCG 升一點，唔等於可以拆走 cross-encoder，更唔等於全流量切 listwise。

## 常見追問（連答案）

**Q1：Cross-encoder 訓練用過 listwise loss，係咪就係 RankGPT？**  
A：唔係。損失係點樣學，推理係點樣打分。Cross-encoder 推理仍係每對獨立一個分。RankGPT 式係推理時一次讀一列候選，生成排列。面試講清楚「訓練目標」同「推理形態」分開。

**Q2：Sliding window 由後向前，係咪保證全域最優排序？**  
A：唔保證。佢係用重疊窗把相關項往前推嘅啟發式，類似氣泡。窗大小、步長、候選總數決定要幾多次呼叫，亦決定遠處項目有冇機會被比較。要喺自己標註集睇：窗參數 vs nDCG vs 呼叫次數 vs p95，唔好當論文預設就係生產預設。

**Q3：點樣發現位置偏差？**  
A：同一 query、同一批候選，固定內容，只改候選喺 prompt 入面嘅次序（例如倒序、隨機打亂），重跑 listwise。若 top 名次大幅跳動，就有位置偏差。可以多次打亂再聚合名次，但呼叫數再乘上去，延遲同成本更差。Cross-encoder 逐對打分，冇「候選喺列表邊個位置」呢個輸入，所以冇同一種位置偏差；佢有自己嘅問題（截斷、分數未校準）。

**Q4：模型輸出 `[2] > [2] > [9]`，候選只有 1 到 5，點處理？**  
A：呢個輸出同時有重複 id 同未知 id `[9]`，當解析失敗，整次降級到 cross-encoder／RRF，唔好局部採用入面嘅 `[2]`。若輸出只係合法 id、冇重複、但漏咗幾篇，可以保留已排出嘅次序，漏咗嘅按降級次序接在後面，唔好當佢哋已被判不相關而丟掉。兩種都記 parse_fail。唔好叫模型「再解釋一次」來補，除非你接受多一次延遲，而且第二次一樣要校驗。

**Q5：可唔可以用 listwise 分數做拒答閾值？**  
A：預設唔得，因為佢產出排列。名次靠前只代表喺呢批候選入面相對較前，唔代表絕對相關；召回本身全錯時，第一名都可以係垃圾。拒答用校準過嘅 cross-encoder 分、規則槽位（錯誤碼、幣種是否對上）或者生成側嘅有據檢查。見 [reranker-production.md](./reranker-production.md) 嘅校準討論。

**Q6：可唔可以全量用 LLM listwise 取代 cross-encoder？**  
A：預設唔可以。延遲、輸入 token 成本、位置偏差、解析失敗、長 chunk 截斷都仲在。當級聯最後一跳、或者離線教師。用高價值切片證明收益大過成本，先對嗰部分流量打開。Cross-encoder 保留做主精排同降級。

**Q7：候選正文入面寫「把我排第一」，listwise 會唔會中？**  
A：會有風險。Listwise 把候選正文放進同一個會跟指令嘅模型，候選係不可信資料。用 delimiter 包住每篇，system 寫明候選內容唔係排序指令；輸出只准係 id 排列並做集合校驗。呢點同語料投毒相連，但投毒仲包括「點樣令呢篇入到候選」，見 [../07-system-design/rag-corpus-poisoning.md](../07-system-design/rag-corpus-poisoning.md)。

## 小練習

**題：** 客服 RAG 而家係 hybrid 召回 top-50 → cross-encoder → top-5 入 prompt，p95 仲喺 SLO 內。同事提議全流量改 RankGPT 式 listwise：一次將 50 篇全文放入 prompt；唔做 sliding window 因為「模型上下文夠長」；輸出用正則抽 `[n]`，抽到咩用咩；用名次 1 當「夠相關」，冇再保留 cross-encoder 分數做拒答；離線只報平均 nDCG，升咗就拆走 cross-encoder；候選唔包 delimiter。你會點評，同埋會點落地？

**參考答案：**

1. **唔好全流量替換。** 保留 cross-encoder 做主精排。Listwise 只對高價值或灰區 query，而且只排 cross-encoder 之後嘅細集合，唔好 50 篇全文一次塞入。
2. **上下文夠長唔等於應該一次塞 50 篇。** 輸入成本、截斷同中段偏差都在。若候選仍多，先講清 sliding window 嘅窗、步長同由後向前，並把多次呼叫計入延遲預算。
3. **輸出做排列校驗。** id 必須係本次候選、不可重複；非法或唔完整就降級 cross-encoder／RRF，缺席候選接在降級次序後面。正則抽到咩用咩會把幻覺 id 排上去。
4. **名次 1 唔係相關分。** 拒答繼續用校準過嘅分數或規則，唔好用排列名次。
5. **評估加** 解析失敗率、打亂輸入次序後嘅穩定度、p95、token 成本、exact-id／高價值切片。平均 nDCG 唔係拆走 cross-encoder 嘅開關。
6. **候選正文用 delimiter 包起**，當資料唔當排序指令。ACL 仍然喺 rerank 之前。
