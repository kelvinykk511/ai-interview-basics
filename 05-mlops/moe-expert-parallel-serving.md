# MoE Serving／Expert Parallel：總參數大、每 token 只用一部分，但顯存同通訊唔會跟住細

> 2026-12-10 · AI warm-up · 工程面試向  
> serving 基礎見 [llm-serving-basics.md](./llm-serving-basics.md)；continuous batching 見 [continuous-batching.md](./continuous-batching.md)；P/D 分離見 [prefill-decode-disaggregation.md](./prefill-decode-disaggregation.md)；KV 量化見 [kv-cache-quantization.md](./kv-cache-quantization.md)；GPU 容量見 [gpu-capacity-autoscaling.md](./gpu-capacity-autoscaling.md)。**本篇講：MoE 係咩、總參數 vs 激活參數、點解顯存要放晒全部 expert、expert parallel 同 tensor parallel 點分、all-to-all 通訊、expert 負載不均、prefill／decode 對 MoE 嘅分別，以及容量規劃點樣估。**

## 人話

普通（dense）模型每一層嘅前饋網絡（FFN），每個 token 都要行晒全部參數。**MoE（Mixture of Experts）** 將 FFN 拆成多個「expert」，每個 token 由一個 router 揀其中少數幾個（例如 top-2 或 top-8）去計。所以模型可以有好大嘅 **總參數**（裝更多知識），但每個 token 實際用到嘅 **激活參數** 細好多（計得冇咁貴）。

Serving 嘅陷阱：激活參數細，**唔代表顯存細**。下一個 token 可能揀任何一個 expert，所以全部 expert 嘅權重通常都要放喺 GPU 顯存（或者至少好快拎到）。另外，如果 expert 分佈喺唔同 GPU（expert parallel），每個 token 要被送到擁有嗰個 expert 嘅 GPU，計完再送返嚟，呢個係 **all-to-all** 通訊。Router 揀 expert 唔平均時，某幾張卡好忙、其他閒住，成批要等最慢嗰張。

後端類比：似一個分片服務，分片鍵唔係你定，係模型內部 router 按 token 內容決定；而且分片負載會偏斜。總資料量（權重）要全部放喺叢集，每次請求只用其中幾個分片。

## 面試短答

- **總參數 vs 激活參數。** 例：Mixtral 8x7B 有 8 個 expert、每 token 揀 2 個，總參數大約 47B（attention 等共享部分唔重複計），每 token 激活大約 13B。DeepSeek-V3 總參數 671B，每 token 激活大約 37B。面試講：**計算量跟激活參數，顯存跟總參數**。
- **顯存要放晒 expert。** 除非做 expert offload（將冷 expert 放 CPU／SSD，用時再搬），但咁會加延遲。所以 MoE 模型嘅權重顯存通常遠大過同激活參數量嘅 dense 模型。KV cache 方面，MoE 通常只改 FFN，attention 仍然係 dense，所以 **KV cache 大小跟 attention 結構，唔跟 expert 數量**。
- **Expert parallel（EP）vs tensor parallel（TP）。** TP：將每一層嘅矩陣切開，每張卡計每個 token 嘅一部分，每層都要通訊（all-reduce）。EP：將唔同 expert 放唔同卡，token 按 router 結果送到對應卡（all-to-all），計完再合併。兩者可以組合：attention 用 TP，MoE 層用 EP，或者 expert 內部再 TP。
- **All-to-all 係 MoE serving 嘅主要通訊成本。** Token 數量多（prefill）時通訊量大；decode 每步每序列只得一個新 token，但併發高時 token 總數仍可觀。跨節點（冇 NVLink，只靠網絡）做 EP 會令通訊更貴，所以 EP 通常盡量放喺同一節點內嘅高速互聯，或者用專門優化嘅通訊庫。
- **Expert 負載不均。** Router 可能偏向某幾個 expert。訓練時有 load-balancing loss，但 serving 時實際流量分佈（例如大量同一語言、同一類問題）仍然可以令少數 expert 爆忙。結果係 straggler：一步嘅時間由最忙嗰張卡決定。緩解：複製熱門 expert 到多張卡、動態調整 expert 擺放、或者接受一定不均。
- **Prefill vs decode。** Prefill 一次好多 token，每個 expert 分到嘅 token 較多，GPU 利用率好，但 all-to-all 量大。Decode 每序列一個 token，如果併發低，每個 expert 只得幾個 token，矩陣乘變得好細，GPU 利用率差，通訊開銷佔比高。所以大 EP 度數喺低併發 decode 未必著數。
- **Continuous batching 仍然用，但每 expert 嘅 batch 被拆細。** 一個 batch 有 N 個 token，分去 E 個 expert，平均每個 expert 只有 N×k/E 個 token。Batch 唔夠大時，expert 計算效率低。所以 MoE serving 鍾意大 batch／高併發。
- **P/D 分離同 MoE。** Prefill 同 decode 對 expert 負載同通訊形態唔同，可以分開揀並行策略：例如 prefill 用較大 TP、decode 用 EP 加大 batch。但分離要傳 KV，要計埋。
- **量化。** Expert 權重佔顯存大頭，量化 expert（FP8、INT8、INT4）可以大幅減少卡數。要評估品質，尤其係 router 本身同少數 expert。
- **容量規劃要睇咩。** 權重顯存（總參數 × 位元組）、KV cache（併發 × 長度）、通訊頻寬、每 expert 負載分佈、TTFT／TPOT p99、吞吐。唔好用「激活參數」估卡數。

## 常見追問（連答案）

**Q1：MoE 激活參數 13B，係咪一張放得落 13B dense 模型嘅卡就夠？**  
A：唔夠。顯存要放總參數，例如 Mixtral 8x7B 大約 47B 參數。FP16 大約 90GB 以上，未計 KV cache。要用多卡、量化，或者 expert offload（有延遲代價）。

**Q2：Expert parallel 同 tensor parallel 可以一齊用嗎？**  
A：可以。常見做法係 attention 部分用 TP（或者 data parallel），MoE FFN 用 EP；大 expert 內部仲可以再 TP。點組合睇模型結構、卡數、互聯頻寬同 prefill／decode 比例，要 profiling。

**Q3：點解 decode 階段 MoE 未必快？**  
A：Decode 每序列每步一個 token。併發唔高時，token 分散到多個 expert，每個 expert 得幾個 token，GPU 計唔飽，而 all-to-all 通訊同同步嘅固定開銷佔比高。高併發大 batch 先發揮到 MoE「計得少」嘅好處。

**Q4：Expert 負載不均點發現、點處理？**  
A：監控每個 expert 收到嘅 token 數、每張卡嘅 step 時間。發現某 expert 長期熱，可以複製嗰個 expert 到多張卡分擔，或者重新擺放 expert 令熱門嘅分散。訓練側嘅平衡 loss 唔保證 serving 流量平衡。

**Q5：MoE 會唔會令輸出唔穩定？**  
A：Router 嘅選擇可能受 batch 組合、數值精度影響，同一輸入喺唔同 batch 下可能揀唔同 expert，輸出有細微差異。加上 GPU 浮點本身非確定。所以回歸測試唔好逐字比對，用結構校驗同語義評分。

**Q6：幾時揀 MoE，幾時揀 dense？**  
A：MoE 適合要大容量、又有足夠併發令 batch 夠大、有高速互聯多卡嘅場景。低併發、單卡或少量卡、延遲極敏感，dense 細模型可能更簡單穩定。要按自己流量壓測，唔好只睇參數宣傳。

## 小練習

**題：** 團隊想將自托管客服模型由 13B dense 換成一個總參數約 47B、每 token 激活約 13B 嘅 MoE。同事估算：「激活參數同舊模型一樣，所以一張 80GB 卡夠；expert parallel 同 tensor parallel 冇分別；我哋 decode 併發低都冇所謂；唔使睇 expert 負載。」上線前你會點評，同埋會點做容量規劃？

**參考答案：**

1. **顯存跟總參數。** 47B FP16 大約 94GB，一張 80GB 放唔落，未計 KV cache。要多卡，或者量化權重（例如 FP8 大約一半），再重新計。
2. **EP ≠ TP。** EP 按 expert 分卡，token 要 all-to-all 送到 expert 所在卡；TP 切矩陣，每層 all-reduce。通訊模式同成本唔同，要講清楚用邊種組合。
3. **低併發 decode 要小心。** Token 分散到多個 expert，每個 expert batch 細，利用率差，通訊佔比高。壓測要包括低併發同高併發。
4. **睇 expert 負載。** 監控每 expert token 數同每卡 step 時間；客服流量可能集中某類問題，令少數 expert 熱。準備複製熱門 expert。
5. **容量規劃指標：** 權重顯存、KV cache（併發 × 長度）、通訊頻寬、expert 負載分佈、TTFT／TPOT p99、吞吐、品質回歸（MoE 輸出可能有細微非確定，唔逐字比對）。
6. **先 shadow／canary**，對比舊 dense 模型嘅品質同延遲，再決定切換。
