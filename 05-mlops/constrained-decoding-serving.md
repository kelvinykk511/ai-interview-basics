# 結構化解碼／Constrained Decoding 深挖：文法遮罩、tokenizer 對齊、延遲同失敗模式

> 2026-12-15 · AI warm-up · 工程面試向  
> 應用層契約見 [../07-system-design/structured-output-json.md](../07-system-design/structured-output-json.md)；生成式檢索嘅約束解碼見 [../04-prompt-rag/generative-retrieval-semantic-ids.md](../04-prompt-rag/generative-retrieval-semantic-ids.md)；continuous batching 見 [continuous-batching.md](./continuous-batching.md)。**本篇講 serving 層：JSON Schema／正則／文法點樣喺每一步解碼變成 token 遮罩、點解 token 邊界同字元邊界唔對齊、文法編譯點樣 cache、遮罩計算會唔會拖慢整批、jump-forward、「格式啱但內容錯」、截斷，以及點樣驗收。**

## 人話

LLM 每一步會對詞表入面每個 token 計一個分數（logit），再揀下一個 token。**Constrained decoding（約束解碼／guided decoding）** 就係：根據「到目前為止已經生成咗乜」同「目標格式」，計出下一步邊啲 token 合法，將非法 token 嘅 logit 設成負無窮，模型就只可以喺合法 token 入面揀。

目標格式可以係正則、JSON Schema，或者更一般嘅上下文無關文法（CFG）。引擎會將佢編譯成一個狀態機：每生成一個 token，狀態機行一步，並話你知下一步允許邊啲字元。

後端類比：似一個串流 parser，一邊收輸入一邊檢查。分別係佢唔係等收完先拒絕，而係 **喺每一步預先封死** 會令之後無法合法完成嘅選擇。但佢只保證「格式合法」，唔保證「內容正確」。

## 面試短答

- **JSON mode ≠ Schema 約束。** JSON mode 一般只保證輸出係合法 JSON 語法；Schema 約束仲要管 key、類型、required、enum、巢狀結構。要穩定契約，用 Schema 或工具參數約束，之後仍然要喺應用層再校驗一次。
- **遮罩係逐步計嘅。** 每一步根據文法狀態，得出允許嘅 token 集合，做成 bitmask，套落 logits。狀態要跟住每個請求保存，因為 continuous batch 入面每個請求嘅格式同進度都唔同。
- **Tokenizer 對齊係核心難點。** 文法通常按字元定義，但模型一次輸出一個 token，一個 token 可能包含多個字元，亦可能跨越文法邊界。例如一個 token 係 `", "`，同時包含字串結尾、逗號同空白。引擎要判斷成個 token 放入去之後，狀態機能唔能夠行得通。唔處理好，就會錯誤禁止合法輸出，或者放行非法輸出。
- **編譯要 cache。** 將 Schema 轉成文法、再轉成狀態機同 token 遮罩索引，可能要時間，複雜 Schema 更明顯。相同 Schema＋相同 tokenizer 應該重用編譯結果。第一次請求遇到新 Schema 時，編譯延遲會加落 TTFT。Schema 可以由用戶傳入時，要限制大小同複雜度，防止編譯耗時或記憶體爆。
- **每步遮罩有 CPU 成本。** 計遮罩同更新狀態多數喺 CPU，GPU 做前向。如果遮罩計算慢，會拖慢整批每步時間。做法：預先計算狀態對應遮罩、將遮罩計算同 GPU 計算重疊、監控每步額外延遲。
- **Jump-forward／快速前進。** 如果某段輸出只有一條合法路徑，例如 JSON key 名已經確定，引擎可以一次過填入多個 token，慳步驟。但要確保填入嘅 token 切分同模型正常生成一致，否則可能影響機率或後續輸出。
- **格式啱唔等於內容啱。** 約束可以令 `amount` 係數字，但唔保證數字係啱嘅。Enum 可以令輸出係其中一個值，但唔保證揀啱。業務校驗、對源資料核對仍然要做。
- **約束會改變模型分佈。** 遮罩禁止咗模型本來想出嘅 token，模型可能被迫行去另一條路。複雜推理任務如果一開始就被格式綁住，品質可能下降。常見做法：容許先輸出推理欄位或先自由生成，再約束最終結果；或者分兩步，先答再抽取成 JSON。
- **截斷同未完成。** 達到 max tokens、超時或被取消時，輸出可能停喺未閉合嘅 JSON。應用要檢查是否正常結束（finish reason），唔好將半截 JSON 當成功。
- **同其他 serving 功能互動。** Speculative decoding 嘅草稿 token 都要符合文法，否則要拒絕；beam search、多個候選都要各自保存文法狀態。供應商 API 嘅 structured output 可能唔支援所有 JSON Schema 特性（例如部分關鍵字），要查支援範圍，fallback 模型亦要確認支援相同約束。
- **指標。** Schema 合法率、應用層校驗失敗率、編譯 cache 命中率同編譯耗時、每步遮罩耗時、TTFT／TPOT 對比冇約束、截斷率、內容正確率（唔只格式）、重試率。

## 常見追問（連答案）

**Q1：開咗 structured output，仲使唔使校驗？**  
A：要。供應商支援嘅 Schema 子集可能有限；輸出可能因截斷而未完成；格式合法亦唔代表內容正確。閘道應做 Schema 校驗、業務校驗、finish reason 檢查，失敗就有限次重試或降級。

**Q2：點解話 tokenizer 令約束解碼變難？**  
A：文法按字元或語法單位定義，模型按 token 輸出。Token 可以跨越多個字元同文法邊界。判斷一個 token 是否合法，要模擬佢嘅字元逐個行過狀態機，並確認之後仍有機會完成。處理唔好會誤殺合法 token 或放行非法序列。

**Q3：第一個用某個 Schema 嘅請求特別慢，點解？**  
A：可能係文法編譯同建立遮罩索引未 cache。之後相同 Schema 同 tokenizer 可以重用。可以預先編譯常用 Schema，並監控編譯耗時。用戶自訂 Schema 要限制複雜度。

**Q4：約束解碼會唔會令答案變差？**  
A：有可能。格式限制會改變模型可選路徑；太早強制格式可能影響推理。可以讓模型先推理再輸出結果，或者兩步生成。要用任務正確率評估，唔好只睇 JSON 合法率。

**Q5：輸出係合法 JSON，但金額錯咗，係咪約束解碼失效？**  
A：唔係。約束解碼只保證結構同類型，唔保證數值來自正確來源。要將金額同權威資料或工具結果核對，錯就拒絕或轉人工。

**Q6：Fallback 到另一個模型時要注意咩？**  
A：確認後備模型支援相同嘅結構化輸出能力同 Schema 特性。如果不支援，可能退化成自由文字。能力矩陣要記錄，唔好靜默降級後將未校驗輸出交俾下游。

## 小練習

**題：** 風控服務要模型輸出 `{"decision":"pass|review|block","amount":number,"reasons":[...enum]}`。同事方案：「開供應商 structured output，保證 JSON 合法，就唔再校驗；用戶可以自訂任意複雜 Schema；max tokens 設細啲慳錢；失敗就 fallback 去一個唔支援 Schema 嘅細模型；驗收只睇 JSON 能唔能夠 parse。」你會點評同點改？

**參考答案：**

1. **仍然要校驗。** Structured output 唔保證內容正確，亦可能截斷。閘道檢查 finish reason、Schema、enum、業務規則；`amount` 要同交易資料核對。
2. **限制自訂 Schema。** 限制大小、巢狀深度、支援關鍵字；編譯結果按 Schema＋tokenizer cache；監控首次編譯延遲。
3. **max tokens 唔好過細。** 太細會截斷 JSON。按輸出長度分佈設上限，截斷當失敗，唔好交半截結果。
4. **Fallback 要睇能力。** 後備模型唔支援 Schema 時，要明確處理：用另一個支援約束嘅模型、加強 prompt 後嚴格校驗，或者安全降級為 `review`，唔好靜默當成功。
5. **品質。** 如果格式約束影響判斷，可以先推理再輸出結果，並用標註集比較決策正確率。
6. **失敗處理。** 有限次修復重試，仍失敗就 `review` 入人工隊列。
7. **驗收指標：** Schema 合法率、業務校驗失敗率、決策正確率、截斷率、重試率、編譯 cache 命中、TTFT／TPOT 增量、fallback 後未校驗輸出為 0。只睇 JSON parse 成功率唔夠。
