# Reasoning Models／Test-time Compute 工程設計與 Serving

> 2026-12-22 · AI warm-up · 工程面試向  
> Serving 基礎見 [llm-serving-basics.md](./llm-serving-basics.md)；成本路由見 [llm-cost-routing-cascade.md](./llm-cost-routing-cascade.md)；Token 限流見 [token-rate-limit-quota.md](./token-rate-limit-quota.md)；Streaming 見 [streaming-sse.md](./streaming-sse.md)。**本篇講：推理模型（如 o1／o3／DeepSeek-R1 類會先輸出隱藏或可見思考鏈嘅模型）喺生產 serving、延遲、成本、多輪對話同路由上同普通 LLM 有咩本質分別。**

## 人話

普通 LLM 好似一個反應好快嘅工程師，你一問佢即刻開始講答案；Reasoning Model（推理模型）就似叫工程師**先拎張草稿紙諗 30 秒再覆你**——呢種「推理階段多花算力換準確率」就係 **Test-time Compute（測試期算力擴展）**。

後端類比：以前你 call 一個 API，latency 大概係固定嘅（好似一次 index lookup）；而家你 call 嘅係一個**會自己決定跑幾多步迴圈先 return 嘅計算服務**。好處係複雜邏輯、debug、SQL／金融規則推演準好多；代價係 **思考 token（reasoning tokens）全數計 output 單價、佔 KV cache、拉長首個可見字延遲**，而且隨時會「諗死迴圈」燒爆預算。

## 面試短答

- **延遲指標要拆開睇：TTFT ≠ 首個可見字延遲（TTVT）。** 推理模型開始吐第一個 thinking token 可能好快（TTFT 正常），但佢可以喺背景諗足 10–30 秒先吐第一個畀用戶睇嘅答案字（Time-to-First-Visible-Token）。如果前端唔做進度反饋（例如顯示思考摘要或階段狀態），用戶會以為系統死咗而瘋狂重試，直接引發重試風暴。
- **Thinking token 係按 output token 收費，且直接佔滿 `max_completion_tokens`。** 最常見生產事故係沿用舊 LLM 嘅 `max_tokens = 1024`：模型思考用咗 1024 token，結果**真正答案 0 個字**（空回傳或截斷）。生產要單獨控 `reasoning_effort` / thinking budget，並確保總輸出上限遠大於思考預算。
- **多輪對話（Multi-turn）通常要剥離歷史 thinking tokens。** 將上一輪幾千字嘅思考草稿全部塞返落下一輪 prompt，唔單止浪費 input token 同 KV cache，仲容易干擾下一輪推理、降低 prefix cache 複用率。常見做法係**只保留上一輪嘅最終答案**（除非模型 API 明確要求保留加密簽名嘅 reasoning item，如部分 tool-calling 鏈路內嘅同輪工具調用）。
- **Serving 側嘅顯存同調度壓力更大。** 推理請求通常 output 特別長、變異極大（簡單問題諗 100 token，難題諗 15,000 token），長時間霸住 GPU KV cache slot，會令 continuous batching 嘅併發度暴跌，並拖慢同機短請求。工程上常做**獨立推理池（dedicated pool）或按預期長度分隊列**，並配嚴格超時同 token 熔斷。
- **唔好乜都用推理模型——路由（Cascade / Routing）係必須。** 簡單 FAQ、欄位抽取、分類、翻譯用普通快模型又快又平；只有多步邏輯、複雜程式碼、對賬規則排查、高價值決策先路由去推理模型，或者先用低 `reasoning_effort`、信心唔夠／校驗失敗先升級高 effort。
- **Prompt 寫法唔同。** 唔好再對推理模型寫冗長嘅「請一步步思考（Chain-of-Thought）」「先列十步再答」——佢內建已經會做探索同自我檢驗，強制指定微觀步驟反而可能干擾佢。重點改為講清**目標、硬約束、輸出格式、驗收標準同邊界條件**。

## 常見追問（連答案）

**Q1：如果推理模型喺思考階段陷入死迴圈（例如反覆講『等等，讓我再確認一次』），線上點防？**  
A：三層防護：（1）**硬上限**：設 reasoning budget / `max_completion_tokens` 同請求 wall-clock timeout，超時即中止；（2）**串流重複檢測**：喺 gateway 監控流式輸出嘅 n-gram 重複率或思考時間閾值，偵測到重複打轉即提前斷開；（3）**降級 fallback**：超時或思考耗盡時，唔好原樣無限重試同一高 effort，改為降一級 `reasoning_effort` 或切去非推理強模型加結構化重試，並記低 telemetry 追蹤難例。

**Q2：點解話『同一輪 Tool Calling 入面可能要保留 reasoning block，但跨用戶輪次通常要剝離』？**  
A：喺同一次 Agent 任務入面，模型思考完決定 call 工具 A，拿到工具結果後要接著剛才嘅推理脈絡繼續下一步；如果喺工具回傳之間刪咗佢剛才嘅思考狀態（或部分 API 要求回傳嘅 encrypted reasoning token），模型會「失憶」重新推演甚至重複 call 同一個工具。但一旦該輪任務結束、覆完用戶，到下一輪新對話就只留精簡最終答案，避免上下文雪球越滾越大。

**Q3：用 Reasoning Model 係咪代表唔使做 RAG 或 Evals？**  
A：完全唔係。Test-time compute 提升嘅係**推理同規劃能力**，唔會憑空變出你公司最新嘅費率表或用戶訂單狀態（知識時效問題仍靠 RAG／工具解決）。而且推理模型一樣會有幻覺，甚至會「講得頭頭是道咁錯」（overthinking / 過度合理化錯誤前提），所以仍然需要用業務規則、可執行校驗同 evals 把關。

**Q4：CEX／金融系統入面，邊類場景啱用推理模型，邊類絕對唔啱？**  
A：啱用：離線／非同步複雜工作，例如風控規則異常歸因分析、複雜 SQL／對賬差異排查、工單升級前嘅根因總結、程式碼 review。唔啱用：高併發低延遲主鏈路（如實時客服首句意圖分流、實時下單攔截、毫秒級風控打分），因為尾延遲不可控、成本高，而且唔可以取代確定性風控引擎。

**Q5：做容量規劃同 TPM 限流時，推理模型同普通模型有咩唔同？**  
A：普通模型可以大概按 input 長度估 output（例如 1:0.5）；推理模型嘅 output/input 比例可以去到 10:1 甚至更高。TPM 預扣（reserve-then-settle）如果照舊按小係數預估，會嚴重低估實際消耗，導致突發限流擊穿或 GPU KV cache OOM。應該按 `reasoning_effort` 分檔設唔同嘅預扣上限，並喺請求結束後按實際 `reasoning_tokens + output_tokens` 結算。

## 小練習

**題：** 團隊將原本嘅客服智能助手從普通 LLM 直接換成 Reasoning Model，諗住「模型更聰明、答得更準」。上線第一日出現四個問題：（1）系統沿用 `max_tokens = 800`，結果 30% 請求回傳空字串；（2）用戶以為當機狂撳重試，令 API 費用暴升 6 倍；（3）多輪對話去到第 5 輪時，token 消耗呈平方級暴增而且越答越慢；（4）簡單問「提幣幾時到帳」都要等 18 秒。請指出每個問題嘅根因同具體改法。

**參考答案：**

1. **空字串根因：** `max_tokens = 800` 被思考過程（reasoning tokens）全部食晒，未輪到生成可見答案就觸發 length limit。  
   **改法：** 調高總 `max_completion_tokens`（例如按場景設 4096–8192+），並顯式配置 `reasoning_effort`／thinking budget，監控 `finish_reason == "length"` 告警。
2. **重試風暴根因：** 模型喺背景思考 15 秒期間前端冇收到任何可見字（TTVT 太長），加上後端 HTTP client 設咗短 timeout（如 10 秒）自動 retry。  
   **改法：** 開啟 streaming 並向前端推送狀態／思考進度（如「分析中…」），拉長並分層配置 client timeout，對超時請求設冪等鎖同退避策略，避免用戶或網關盲目重試。
3. **第 5 輪消耗暴增根因：** 歷史紀錄連每一輪幾千字嘅 thinking tokens 一齊塞返落下一輪 messages，令 input 長度雪球式膨脹。  
   **改法：** 跨輪對話存儲與組裝 prompt 時**剝離舊輪次嘅 thinking blocks**，只保留用戶問題同最終可見答案（僅喺單輪內 tool calling 鏈路按模型規範保留）。
4. **簡單問題等 18 秒根因：** 無做意圖路由，所有低難度 FAQ 都硬走推理模型。  
   **改法：** 加前置路由／級聯（Router / Cascade）：簡單常見問題同標準工具查詢走快模型（或低 effort），只有複雜異常排查、多條件規則推演先路由去高 effort 推理模型。
