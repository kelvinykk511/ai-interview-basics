# Agent Sandbox 與代碼執行隔離設計（Code Interpreter / Tool Runtime）

> 2026-12-22 · AI warm-up · 工程面試向  
> 工具調用基礎見 [agent-tool-calling.md](./agent-tool-calling.md)；工具權限見 [agent-tool-authorization.md](./agent-tool-authorization.md)；Prompt Injection 見 [prompt-injection-guardrails.md](./prompt-injection-guardrails.md)；Durable Execution 見 [agent-durable-execution.md](./agent-durable-execution.md)。**本篇講：當 Agent 需要執行自己寫嘅 Python／Shell 代碼、跑數據分析或操作檔案時，點樣從內核隔離、網絡出口、憑證安全、冷啟動效能同資源配額去設計一個生產級 Sandbox。**

## 人話

比 Agent 寫代碼同跑 script（類似 Code Interpreter、Coding Agent、自動化數據分析）威力極大，但從後端安全角度睇，等同於**將「互聯網陌生人寫嘅不受信任代碼」放喺你公司伺服器上執行**——就算你信模型本身唔會使壞，只要模型讀咗一份含 Prompt Injection 嘅外部 PDF 或網頁，就可能被誘導寫出偷環境變數、掃描內網、甚至刪庫嘅代碼。

後端類比：以前你寫微服務，代碼係經過 PR review 先部署；而家 Agent 喺 runtime 現場寫代碼即刻跑。你唔可以只靠「喺 prompt 叫模型唔好做壞事」，而係要當佢係**多租戶不可信代碼執行平台**（好似 AWS Lambda／雲函數），靠底層隔離邊界兜底。

## 面試短答

- **隔離層級選型：唔好用裸 Docker Container 跑不可信 Agent 代碼。**
  - **普通 Container（Docker）：** 所有容器共用宿主機 Linux Kernel，一旦出現 kernel 漏洞或危險 mount／權限配置，逃逸就能攞到宿主机權限。只啱內部完全受信任工作負載。
  - **gVisor（用戶態內核）：** 攔截系統調用（syscall），大幅縮細內核攻擊面，啟動快，適合輕量 I/O 不算極端嘅腳本，但部分特殊 syscall 相容性同極致 I/O 效能有折衷。
  - **MicroVM（Firecracker / Kata Containers）：** 每個 sandbox 獨立輕量內核 + 虛擬化邊界（KVM），係業界跑不可信 Agent 代碼嘅主流強隔離方案；啟動可壓到數百毫秒，配合預熱池做到近乎即時。
- **憑證管理黃金法則：永遠唔好將業務 API Key／DB 密碼注入 Sandbox 環境變數。** 如果 sandbox 入面放咗 `OPENAI_API_KEY` 或交易所內部 token，一條 `os.environ` 或被誘導嘅代碼就可以直接打印或外傳。正確做法係 **Proxy／Broker 模式**：sandbox 內部冇真實憑證，需要調外部受控 API 時走宿主機側嘅 egress proxy，由 proxy 驗證請求白名單後再注入真實憑證。
- **網絡隔離：預設斷網（Default-Deny Egress），嚴防 SSRF。** 預設完全關閉外網同內網訪問；如果任務必須存取特定套件源或 API，只開放精細域名白名單，並**強制封鎖雲端 metadata IP（如 `169.254.169.254`）、RFC1918 內網段（`10.0.0.0/8` 等）同宿主机本地回環**，防止 Agent 掃描內網服務或偷 IAM 臨時憑證。
- **資源配額與防濫用（Blast Radius 控制）。** 每個 sandbox 必須綁死硬配額：CPU core／quota、記憶體上限（防 OOM 影響鄰居）、磁碟空間（防寫爆 disk）、PID 上限（防 fork bomb）、單次執行超時（如 30s）同整個 session 最大存活時間（TTL）。
- **冷啟動優化與生命週期：Warm Pool + 閱後即焚。** 每次現場冷起 VM＋裝 Python 套件太慢；生產通常用**預先打包好常用庫嘅鏡像快照（snapshot）+ 預熱池（warm pool）**，請求來到直接租借一個乾淨實例。任務完成或超時後**徹底銷毀（ephemeral）**，絕唔將用戶 A 用過嘅 sandbox 重用畀用戶 B（防跨租戶殘留資料或被植入後門）。
- **輸入輸出審計與檔案邊界。** 傳入 sandbox 嘅檔案只掛載該用戶有權限嘅副本（read-only 為主，輸出寫去獨立 `/output` 目錄），寫回外部前要掃描檔案大小、類型同敏感資料，所有執行過嘅代碼、stdout/stderr、退出碼同出站請求全數入審計日誌。

## 常見追問（連答案）

**Q1：如果 Agent 需要用 `pip install` 裝新套件，但我們又預設斷網，點解決？**  
A：兩個主流做法：（1）**預裝基礎鏡像**：將 95% 常用庫（pandas、numpy、matplotlib 等）直接打入 base snapshot，唔使 runtime 下載；（2）**受控私有鏡像代理**：只允許 sandbox 連向公司內部嘅 PyPI／npm proxy，proxy 只放行審核過嘅套件白名單，杜絕下載惡意套件或借安裝腳本（`setup.py`）外傳資料。

**Q2：點解話『喺 Prompt 禁止模型執行危險指令，再加個 regex 過濾 `rm -rf` 或 `curl`』唔算安全隔離？**  
A：因為代碼表達方式無窮無盡：Python 可以用 `base64` 解碼再 `exec()`、字串拼接、`__import__('os')` 或用 `urllib` 代替 `curl`，靜態黑名單同 prompt 約束極易被繞過。真正安全必須靠**執行期基礎設施邊界**（MicroVM／gVisor + 網絡 default-deny + 無憑證環境 + cgroups 配額），靜態檢查只能當輔助告警。

**Q3：有狀態（Stateful）Sandbox（例如 Jupyter kernel 連續跑幾步）同無狀態（Stateless）Sandbox 點揀？**  
A：如果係數據分析或 coding agent，用戶會連續追問「再畫張圖」「改下個欄位」，**session 級有狀態 sandbox** 體驗好得多（唔使每步重載 500MB CSV）。但狀態只限**單一用戶單一會話內**，並且要設 idle timeout（例如 15 分鐘無活動即快照或銷毀），絕對唔可以跨用戶共享；如果係高併發單次純計算（例如跑一段公式校驗），就用 stateless 執行完即棄。

**Q4：CEX 場景想畀內部風控／運營用 Agent 跑 Python 分析交易日誌，最大風險係乜？點設計？**  
A：最大風險係**敏感用戶資料外洩**同**越權訪問內網／數據庫**。設計要點：（1）sandbox 絕對唔可以直接連生產 DB，只由上游已驗證 ACL 嘅服務將脫敏後嘅指定查詢結果匯出成檔案掛載入去；（2）sandbox 完全斷網（連公網都唔開）；（3）所有輸出圖表同下載檔案經過 DLP／PII 檢查，且執行記錄關聯員工身份寫入不可篡改審計日誌。

**Q5：當 Sandbox 執行超時或者 OOM 被殺，Agent 層應該點處理？**  
A：將結構化錯誤（例如 `EXIT_CODE=137 (OOMKilled)` 或 `TIMEOUT after 30s`，截斷過長嘅 stderr）當成 tool result 返畀 Agent，讓模型知道「唔係系統壞咗，而係段 code 寫咗死迴圈或載入過大數據」，並限制同一任務最大自動重試次數（例如最多修 3 次），防止模型反覆寫爆資源同燒光 token。

## 小練習

**題：** 公司想做一個「AI 數據分析助手」，畀運營上傳 CSV 並讓 Agent 自動寫 Python 畫圖同計指標。工程師寫咗個 MVP：（1）直接喺後端業務 API 嘅同一台 Kubernetes Pod 入面用 `subprocess.run(["python3", "-c", code])` 跑模型生成嘅代碼；（2）為咗方便 Agent 查匯率同資料，容器開晒公網同內網訪問，並將 DB read-only 密碼放喺環境變數；（3）為咗防危險操作，寫咗個 regex 擋住 `os.system` 同 `rm`；（4）所有用戶共用一個常駐 Python 容器以節省啟動時間。請逐一點出呢四個設計嘅致命漏洞同正確改法。

**參考答案：**

1. **業務 Pod 內直接 `subprocess` 係最高危設計（零隔離）。** 一旦發生 Prompt Injection（例如 CSV 某個欄位藏惡意指令）或模型寫錯代碼，攻擊者直接喺業務容器執行任意代碼，可讀取業務記憶體、ServiceAccount token、甚至搞垮主服務。  
   **改法：** 抽離獨立嘅 **MicroVM（Firecracker / Kata）或 gVisor Sandbox 服務**，與業務 Pod 物理／節點級隔離。
2. **開內網＋環境變數放 DB 密碼等同門戶大開。** Agent 代碼可以直接 `print(os.environ)` 偷走密碼，或掃描內網服務、存取雲端 metadata IP（`169.254.169.254`）。  
   **改法：** **預設完全斷網（default-deny egress）**，封鎖內網同 metadata IP；sandbox 內**零憑證**。需要查匯率就改由上游提供受控 tool API，或經宿主机側白名單 egress proxy 代發。
3. **Regex 黑名單防唔住繞過。** `importlib`、`getattr`、base64 動態執行、`subprocess` 變體都可以輕鬆繞過字面過濾。  
   **改法：** 唔靠 regex 做安全邊界，靠**內核隔離 + 非 root 唯讀根檔案系統 + cgroups（CPU／RAM／PID／Disk／Timeout）硬配額**兜底。
4. **多用戶共用常駐容器會導致跨租戶資料洩漏同狀態污染。** 用戶 B 可以讀到用戶 A 留低喺 `/tmp` 或記憶體嘅 CSV 數據，或者被上一個 session 植入持久化惡意腳本。  
   **改法：** 採用 **Per-session 獨立隔離 + Warm Pool（預熱池）** 解決啟動速度，會話結束或閒置超時即徹底銷毀實例，絕不跨用戶復用。
