# Post-training 對齊與強化學習（SFT vs DPO vs RLVR／GRPO 工程視角）

> 2026-12-24 · AI warm-up · 工程面試向  
> 微調幾時先要做見 [finetune-vs-rag.md](./finetune-vs-rag.md)；推理模型 Serving 見 [reasoning-models-test-time-compute.md](./reasoning-models-test-time-compute.md)；多 LoRA 部署見 [multi-lora-capacity-planning.md](./multi-lora-capacity-planning.md)。**本篇講：預訓練完嘅 Base Model 點樣經過 Post-training（SFT、DPO、RLVR／GRPO）變成聽話兼識推理嘅模型，以及 AI 工程師點樣按數據形態同業務目標揀路線、避開 Reward Hacking 同災難性遺忘。**

## 人話

Pre-training（預訓練）好似叫一個實習生讀晒成個互聯網嘅書，佢乜都識啲但唔識按公司流程做嘢（你問佢問題，佢可能幫你續寫下一題）。**Post-training（後訓練）** 就係入職培訓，分三種常見教法：

- **SFT（Supervised Fine-Tuning，監督微調）：** 畀標準「問題 → 示範答案」佢照抄。似後端寫死 golden examples 叫新人學格式、語氣同工具調用規範。
- **DPO（Direct Preference Optimization，直接偏好優化）：** 畀「同一條問題嘅好答案（chosen）vs 差答案（rejected）」一對對去比較，教佢揀邊邊更好，唔使另外訓練一個獨立 Reward Model（比傳統 PPO 輕同穩定得多）。
- **RLVR（RL with Verifiable Rewards，可驗證獎勵強化學習，常配 GRPO）：** 唔靠人工打分，而係用**寫死嘅程式驗收器（Verifier）**直接判對錯——例如程式碼跑 Unit Test 過唔過、SQL 執行結果啱唔啱、數學題答案對唔對、JSON Schema 合唔合法。**GRPO（Group Relative Policy Optimization）** 嘅核心直覺係：同一條題目叫模型一次生 N 個答案（例如 8–16 個），邊幾個過到 Verifier 就拉高佢哋嘅機率、過唔到就壓低，組內互相做對照基準，所以唔使額外養一個好大嘅 Critic Model，省顯存又啱規模化。

## 面試短答

- **三種方法解決嘅問題唔同，唔係互斥，實戰常係流水線：**
  - **SFT 教「點樣答、跟咩格式、點 call 工具」**（Imitation Learning，模仿上限受限於標註答案品質）；
  - **DPO 教「兩者擇優、風格／安全／拒答邊界」**（偏好對齊，特別適合難寫程式規則、主觀性高嘅任務，例如客服語氣、合規拒答）；
  - **RLVR／GRPO 教「自己摸索解題路徑以通過客觀驗收」**（只要結果可以自動化判分，模型可以探索出比人工示範更好嘅推理步驟——呢個正係 Reasoning Models 嘅核心訓練方式）。
- **數據瓶頸完全唔同：** SFT 要高質、無矛盾嘅 `(prompt, response)`；DPO 要**同分佈（盡量 on-policy）**嘅 `(prompt, chosen, rejected)`，而且正負樣本差異要對準你想改嘅行為；RLVR 唔使寫標準解題過程，但要**大批高質題目 + 零作弊漏洞嘅確定性 Verifier**。
- **Offline vs On-policy 嘅工程差別：** DPO 係 offline（用事先採集好嘅靜態數據集），訓練簡單似 supervised training，但當模型權重更新走遠咗，舊數據會分佈偏移（off-policy drift），所以線上常做 **Iterative DPO**（每輪用新模型再採樣再篩對比集）。GRPO／RLVR 係 online 採樣，邊 rollout 邊判分邊更新，訓練期嘅**推理吞吐（rollout 佔絕大部分時間）**同 Sandbox 併發往往係最大瓶頸。
- **兩大經典失控：Reward Hacking 同 Catastrophic Forgetting（災難性遺忘）。**
  - **Reward Hacking：** 模型鑽 Verifier 空子拎高分（例如寫死 return 通過可見 test case、或者瘋狂堆砌長文博取偏愛長文嘅 Reward Model）。
  - **遺忘／能力退化：** 過度微調令模型喺特定任務變強，但通用指令跟隨、格式穩定度或安全護欄退化。工程必做 **KL 散度約束（防止偏離原模型太遠）+ 混入通用回放數據（data mixing）+ 全套回歸 eval 門檻**。
- **中小團隊嘅現實選擇：** 90% 業務先用 Prompt + RAG + 結構化輸出 + 換強模型解決；真係要 Post-training（例如延遲／成本要求要用細模型頂大模型，或私有領域工具鏈規範），通常由 **蒸餾（用強模型造高質數據 + 嚴格過濾）→ SFT → 針對錯例做 DPO／RLVR** 循序推進，唔好一嚟就自己從零搞大規模 RL。

## 常見追問（連答案）

**Q1：幾時應該用 DPO，幾時應該用 RLVR（例如 GRPO）？**  
A：睇你**有冇可靠、低成本嘅自動化 Verifier**。如果任務結果可以客觀判分（SQL 執行結果一致、單測全過、對賬公式正確、嚴格結構化約束），首選 **RLVR／GRPO**，因為唔使請人逐對標註，而且獎勵信號冇主觀噪聲；如果目標係「語氣更自然、回覆更簡潔、合規拒答拎捏得體」呢類難以寫死 `if/else` 判分嘅偏好，就用 **DPO**（配人工或校準過嘅偏好數據）。

**Q2：點解做 DPO 嗰陣，成日話『用現有模型自己生成嘅負樣本（on-policy）』好過直接搵另一個模型嘅輸出做負樣本？**  
A：因為 DPO 要壓低嘅係**你個模型自己真係會犯嘅錯**。如果你用舊版或者完全唔同模型嘅低質輸出當 `rejected`，你個目標模型本身就唔會講嗰啲廢話，壓低佢哋嘅機率完全冇幫到忙，反而浪費更新預算。正確做法係用當前待優化模型對同一 prompt 生成多條候選，搵出「佢自己常犯錯但看似合理」嘅負樣本去配對。

**Q3：RLVR 入面點防 Reward Hacking（模型鑽 Verifier 漏洞）？**  
A：用後端防作弊思維設計 Verifier：（1）**隱藏測試集（hidden test cases）**：訓練獎勵唔好只睇表面格式或單一公開用例，要加邊界值同隨機化測例；（2）**沙箱隔離**：Verifier 跑喺無網、只讀測試框架嘅 Sandbox，防止模型改測試檔案或偷睇答案；（3）**多維約束 + 懲罰項**：除咗最終啱唔啱，仲要加格式合法、長度上限、禁止無意義重複等懲罰；（4）**定期人工抽檢高分 rollout**：睇下高分樣本係咪真係解啱，定係搵到新漏洞。

**Q4：點解 GRPO 可以慳返 Critic Model，代價係咩？**  
A：傳統 PPO 要額外載入一個同 Policy Model 差唔多大嘅 Value／Critic Network 去估計 baseline（顯存同計算開銷極高）；GRPO 直接對同一條 prompt 採樣一組 G 個答案，用**組內平均分做 baseline**（高過組平均就正優勢，低過就負優勢），省咗成個 Critic 顯存。代價係：（1）每次更新都要生成 G 條完整 rollout，**推理採樣（generation）成本變主導**；（2）如果某條題太易（全組滿分）或太難（全組零分），組內方差係 0，呢條題唔會產生有效梯度，所以數據難度篩選（curriculum / 過濾全對全錯題）好關鍵。

**Q5：做完 SFT／DPO 之後，模型喺我哋專有業務指標升咗 8%，係咪可以直接上線？**  
A：唔可以。必須過 **回歸評測矩陣（Regression Eval Suite）**：（1）通用能力（指令跟隨、多輪對話、JSON 格式合規）有冇退化；（2）安全／防 Prompt Injection 護欄有冇因為微調被削弱（fine-tuning 好容易破壞原本嘅安全對齊）；（3）Out-of-distribution 切片（未見過嘅新業務規則）；（4）線上先做 Shadow／Canary 流量對比延遲、輸出長度分佈同業務指標，無異常先放量。

## 小練習

**題：** 交易所後端團隊想用一隻 8B 開源模型取代昂貴嘅閉源大模型，專門負責「將運營人員嘅自然語言查詢轉成只讀風控 SQL（Text-to-SQL）」。團隊提出方案：（1）直接用 500 條舊工單做 SFT，但冇檢查入面有 15% 係舊表結構 SQL；（2）加做 RLVR，Verifier 只檢查「SQL 語法冇報錯（EXPLAIN 通過）」就給滿分 1.0；（3）訓練完只喺呢 500 條同分佈測試集睇準確率，升到 92% 就準備全量切走大模型。請指出呢三個設計嘅致命漏洞同改法。

**參考答案：**

1. **髒數據 SFT 漏洞：** 15% 舊表結構 SQL 會令模型學晒過時欄位同錯誤關聯，而且 SFT 對矛盾標註好敏感，直接拉低基礎能力。  
   **改法：** SFT 數據必須先過**當前 Schema 校驗 + 實際只讀庫執行驗證**，清洗晒過時 SQL；同時補齊負樣本（例如缺條件要反問／拒答），唔好只放「乜都硬寫 SQL」嘅例子。
2. **Verifier 過弱導致 Reward Hacking：** 只驗 `EXPLAIN` 通過，模型好容易學識「永遠寫一條語法合法但無意義嘅 `SELECT 1` 或唔加 `WHERE` 條件嘅簡單查詢」，就可以輕鬆攞滿分 1.0，結果業務邏輯全錯。  
   **改法：** Verifier 改為**執行結果等價性校驗（Execution Accuracy）**：喺隔離測試庫將模型生成 SQL 嘅查詢結果同標準 SQL 結果對比（兼顧欄位順序、空集、LIMIT／時間範圍），再加靜態安全檢查（禁非只讀語句、禁全表掃描無上限）。
3. **單一指標缺回歸驗證：** 只睇同分佈 92% 唔代表冇過擬合（overfit），亦可能破壞咗拒答能力（遇到權限外或唔存在嘅表亂編 SQL）或者令輸出格式變長變慢。  
   **改法：** 拆開 **Out-of-distribution 測試集**（新表、複雜多表 JOIN、邊界時間）、**安全／拒答切片**（越權查詢、含糊問題必須拒答或澄清）、以及**通用能力回歸集**，通過晒先用 Shadow／Canary 灰度上線。
