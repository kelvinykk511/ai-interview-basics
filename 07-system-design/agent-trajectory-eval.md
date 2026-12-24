# Agent 軌跡評估與根因定位（Agent Trajectory Eval）

> 2026-12-24 · AI warm-up · 工程面試向  
> 基礎評測見 [llm-evals.md](./llm-evals.md)；線上可觀測性見 [llm-observability.md](./llm-observability.md)；Tool Calling 設計見 [agent-tool-calling.md](./agent-tool-calling.md)；持久化執行見 [agent-durable-execution.md](./agent-durable-execution.md)；沙箱隔離見 [agent-sandbox-code-execution.md](./agent-sandbox-code-execution.md)。**本篇講：點解單純評估「最終答案啱唔啱」對 Agent 遠遠唔夠，工程上點樣評估成條執行軌跡（Trajectory）、拆解失敗類型，以及點樣做到可重現（Deterministic Replay）回歸測試。**

## 人話

普通 LLM 似一個純函數（input → output），你寫 unit test 驗返回值就夠；**Agent 係一個多步分散式工作流**（思考 → call 工具 A → 睇結果 → call 工具 B → 出錯重試 → 回覆用戶）。

如果只驗最終回覆啱唔啱，就好似你做後端測試只睇 HTTP status 係咪 200，完全唔理中間係咪重複扣咗兩次款、兜咗 15 個圈燒爆 DB 連線、或者撞彩撞中答案。**Trajectory Eval（軌跡評估）** 就係針對 Agent 成條「行為 Trace」（每一步揀咗咩工具、傳咗咩參數、點處理錯誤、總步數同成本）做分層驗收。

## 面試短答

- **Agent 評估要拆三層，缺一不可：**
  1. **Outcome Eval（最終結果）：** 任務有冇真正完成？副作用（DB 寫入、工單狀態、API 呼叫）係咪符合預期最終狀態（End-state assertion，唔止睇文字回覆）？
  2. **Trajectory／Process Eval（過程軌跡）：** 有冇 call 啱關鍵工具（Tool Selection）、參數啱唔啱（Argument Accuracy）、有冇多餘迴圈／幻覺參數、有冇違反安全邊界（例如未授權寫操作）？
  3. **Efficiency & Cost（效率與成本）：** 總步數（steps）、總 token、總 wall-clock 延遲、重試次數有冇超預算？
- **軌跡評分唔好死對「唯一標準路徑（Exact Match）」。** 現實中解同一條問題可以有多條合法路徑（例如先查訂單再查用戶，定先查用戶再查訂單）。工程上常用三種彈性規則：
  - **Subset／Required milestones：** 必須包含關鍵工具呼叫同必要參數；
  - **In-order / Dependency assertions：** 某步一定要喺另一步之後（例如先驗證權限／餘額，先可以發起操作）；
  - **Forbidden actions：** 絕對唔可以 call 邊啲工具或傳邊啲危險參數（零容忍硬門檻）。
- **點解一定要做 Tool Mock／Record-and-Replay？** 真實外部 API 數據會變（例如幣價、訂單狀態、風控列表），如果 eval 直接打真實環境，今日 pass 聽日 fail，根本分唔清係改壞 prompt 定係線上數據變咗。CI 回歸測試必須用 **確定性 Mock 工具層（或錄製返來嘅 fixture snapshot）**，甚至可以刻意注入故障（timeout、500、空結果、髒格式）去測 Agent 嘅錯誤恢復能力。
- **Agent 唔係得一次 Pass/Fail：要睇 `pass@k` vs `pass^k`（一致性）。**
  - `pass@k`：跑 k 次只要有 1 次成功（啱評估探索／Coding 類任務）；
  - **`pass^k`：跑 k 次全部成功**（例如單次 90%，連續 5 次全啱得 0.9^5 ≈ 59%）——面向客戶或金融運維 Agent，穩定性（`pass^k`）比偶爾撞中一次重要得多。
- **失敗歸因（Error Taxonomy）先係迭代加速器：** 唔好只報「成功率 72%」。要將失敗自動／半自動歸類到具體環節：（1）**Planning／Routing 錯**（揀錯工具）；（2）**Tool Args 錯**（參數型別／ID 幻覺）；（3）**Tool Execution 失敗**（工具本身報錯或描述不清）；（4）**Observation 誤讀**（工具回咗啱數據，模型睇錯）；（5）**Loop／Budget 耗盡**。按佔比最大嘅桶去修，先唔會盲目改 prompt。

## 常見追問（連答案）

**Q1：點解話『只靠 LLM-as-a-Judge 睇最終文字回覆』好容易被 Agent 呃到？**  
A：因為 Agent 好識「講得似層層」。例如用戶叫佢查一筆提幣失敗原因，工具超時返咗 error，模型冇重試反而憑空編造「因為鏈上擁堵所以延遲，請稍候」；純文字 Judge 睇唔到工具回傳嘅 error，會覺得呢句覆得好有禮貌而畀高分。解法係 **Code-based State Assertion（查實際工具日誌同目標狀態）優先**，Judge 必須睇到完整 tool call + tool response trace，而唔係只睇最後一段字。

**Q2：一個多步 Agent 喺第 2 步就 call 錯參數，導致第 3–6 步全部跟住錯，點評估先唔會令數據失真？**  
A：要同時做 **End-to-end 評估** 同 **Step-level（單步隔離）評估**。End-to-end 睇真實複合成功率（反映用戶真實體驗）；Step-level 就係鎖定前面已經正確嘅歷史 trace，只測「去到第 k 步模型揀咩動作」，類似後端嘅 Integration Test vs Unit Test。咁樣改完第 2 步嘅工具描述，可以快速驗證有冇修好，唔使畀後面步驟嘅隨機性干擾。

**Q3：生產環境入面，點樣從真實流量持續補充 Agent Eval 數據集？**  
A：建立 **Trace-to-Eval Flywheel**：喺可觀測性系統（OpenTelemetry／Langfuse 類 Trace）入面，用規則自動撈高信號異常 trace——例如「步數超過 P95」「同一工具連續報錯重試 ≥3 次」「觸發 guardrail」「用戶負評／轉人工」——脫敏後打包成 `(初始輸入 + 當時工具回傳 snapshot)` 加入回歸測試集。每次改 prompt、換模型或改工具 schema，CI 自動重播呢批踩坑案。

**Q4：改咗某個工具嘅 Description 或 Schema 之後，要測啲咩？**  
A：工具定義本質上係 **Agent Prompt 嘅一部分**。改一個工具嘅描述，好容易引發「工具搶佔」（原本應該 call 工具 A 嘅查詢，因為工具 B 描述寫得太寬泛而誤觸 B）。所以回歸集一定要包含**負例／混淆對（confusable tools）**，驗證改完之後原有工具嘅召回同精確率有冇被搶走。

**Q5：CEX 運維／客服 Agent 做線上評估時，點測『寫操作（例如凍結／解凍、發起補單）』而又唔會真係改壞生產數據？**  
A：三層做法：（1）CI 用 **Stateful Mock／沙箱環境**（記憶體或臨時 DB），直接驗證最終表狀態有冇被改啱；（2）Pre-prod 用 **Dry-run／影子執行模式**，寫工具喺評估模式只做參數校驗同記錄「準備改咩」，唔真落庫；（3）真實生產對高風險寫操作加 **Human-in-the-loop（審批卡）**，評估指標就拆成「提交審批嘅參數準確率」同「審批駁回率」。

## 小練習

**題：** 團隊上線咗一個 CEX 客服排障 Agent（可查訂單、查鏈上 tx、查風控狀態、開工單）。佢哋寫咗一套自動化評估：（1）直接連 Staging 真實環境跑 30 條題；（2）只用另一個 LLM 睇 Agent 最後覆用戶嗰段文字打 1–5 分；（3）每條題只跑 1 次，見到平均分 4.3/5 就當過關。結果上線後發現：Agent 經常對住普通查詢連 call 8 次風控 API 拖垮下游，而且有 15% 情況明明查唔到訂單卻亂開錯誤工單。請指出呢套評估嘅三個問題同改法。

**參考答案：**

1. **直接連可變 Staging 環境導致結果唔可重現：** 數據隨時變、環境會抖，今日過唔代表聽日過，亦測唔到「工具報 500／超時」嘅降級行為。  
   **改法：** CI 改用**確定性 Mock 工具層（Record-and-Replay fixtures）**，並專門加入異常注入用例（工具超時、查無此單、回傳殘缺欄位）。
2. **只評最終文字，完全漏睇軌跡同副作用：** 文字 Judge 睇唔到中間連 call 8 次風控 API，亦唔知後台已經偷偷開咗錯工單。  
   **改法：** 補齊 **Trajectory + End-state Assertion**：（a）硬約束最大步數同單工具呼叫次數上限（例如風控 API 最多 1–2 次）；（b）查唔到訂單嘅用例設 **Forbidden Action**（嚴禁 call `create_ticket`）；（c）驗證實際開出嘅工單 payload 欄位，而唔係只讀回覆文字。
3. **單次平均分掩蓋穩定性風險（未睇 `pass^k` 同切片）：** 4.3/5 嘅平均分可以掩蓋 15% 嚴重錯開工單事故，而且單次跑測唔出非確定性抖動。  
   **改法：** 核心關鍵路徑改用 **二元硬門檻 + 多次重複（`pass^k`）**，高風險誤操作（亂開工單、越權調用）設為接近 0 容忍嘅獨立切片門檻，同時輸出 Error Taxonomy（揀錯工具／參數錯／重試死迴圈）方便定向修復。
