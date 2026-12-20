# Dual-Agent LAB 環境範本（Codex 指揮 Antigravity CLI）

在 Windows 上建置一個隔離的開發 LAB：**OpenAI Codex CLI** 擔任總指揮（分析需求、派工、審查、驗證），**Google Antigravity CLI（`agy`）** 擔任唯一的實作者。所有動作都在受限的 Windows 帳號與專案資料夾內進行，並有多層防護避免誤下刪除、格式化等危險指令。

```
你（人類管理者帳號，例如 royhu）
   │  以 aiagent 身分開視窗，執行 start-codex.ps1
   ▼
Codex CLI（總指揮）── 讀 AGENTS.md ──▶ 寫任務檔到 tasks\
   │  只能透過 run-agy.ps1 呼叫 agy
   ▼
run-agy.ps1（受控包裝腳本，aiagent 唯讀）
   │  檢查路徑與 Git → 加上角色聲明 → 呼叫 agy（headless）→ 檢查結果與 Git 變更
   ▼
Antigravity CLI（實作者）── 修改 workspace\<專案>\ 內的檔案
```

---

## 1. 需求

- Windows 10/11，可使用 winget（或自行安裝 Git、Node.js LTS、PowerShell 7）。
- 一個有管理員權限的人類帳號，用來執行階段 A。
- ChatGPT 帳號（Codex 登入）與 Google 帳號或 Gemini API key（agy 認證）。
- LAB 根目錄需為磁碟機下的子資料夾，**路徑不可含空白、單引號或特殊字元**。

## 2. 快速開始

### 階段 A：系統管理員 PowerShell（只做一次）

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\Setup-Dual-Agent-Admin.ps1 -HumanUser <你的帳號>
```

| 參數 | 說明 |
|---|---|
| `-HumanUser` | 平常登入、需管理 LAB 的人類帳號。**務必指定**，否則停用繼承後你自己會看不到 LAB 目錄。預設為執行者本人。 |
| `-Root` | LAB 根目錄，預設 `D:\AI-Development`。 |
| `-SkipWinget` | 已自行安裝 Git / Node.js / PowerShell 7 時使用。 |
| `-LockCodexConfig` | 另將 `codex-home\config.toml` 對 aiagent 設為唯讀（見第 6 節）。 |

腳本會建立目錄結構、寫入所有設定與工具、建立標準使用者 `aiagent`（會要求你設定密碼，請存入密碼管理員），並套用 ACL。腳本可重複執行，但會**覆寫** `tools\`、`codex-home\` 的設定檔與 AGENTS.md 範本，手動改過的內容請先備份。

### 階段 B：以 aiagent 身分執行使用者端安裝

在 PowerShell 內開 aiagent 視窗（`-WorkingDirectory` 不可省略，否則會沿用你的使用者資料夾而被拒絕存取）：

```powershell
$cred = Get-Credential -UserName "$env:COMPUTERNAME\aiagent" -Message "aiagent password"
Start-Process -FilePath "C:\Program Files\PowerShell\7\pwsh.exe" -Credential $cred -LoadUserProfile `
  -WorkingDirectory "D:\AI-Development\workspace" `
  -ArgumentList "-NoExit","-File","D:\AI-Development\tools\Setup-Lab-User.ps1"
```

> 不要在 PowerShell 裡用 `runas /user:aiagent "\"...\""`，引號規則與 cmd 不同，會只印出說明。要用 runas 請在 cmd.exe 內執行。

`Setup-Lab-User.ps1` 會設定 `CODEX_HOME`、安裝 Codex 與 agy（agy 安裝腳本會先下載，讓你檢視後再執行）、寫入 agy 設定、設定 Git，並可選擇登入 Codex。

### 階段 C：驗證（**重開**一個 aiagent 視窗）

```powershell
pwsh -NoProfile -File D:\AI-Development\tools\Test-Lab.ps1           # 不耗 API 額度
pwsh -NoProfile -File D:\AI-Development\tools\Test-Lab.ps1 -Smoke    # 含 agy 端對端，會消耗額度
```

必須全部 PASS 才可正式使用。環境變數（PATH、`CODEX_HOME`）的變更只在**新開的視窗**生效。

## 3. 腳本不處理的手動步驟

1. **agy 登入**：以 aiagent 在 agy 互動模式完成 Google 帳號登入，或改用 API key（`Setup-Lab-User.ps1` 會詢問）。
2. **指定 agy 模型**（選用）：以管理員建立 `tools\agy-model.txt`，內容為 `agy models` 顯示的模型名稱。檔案不存在時使用 agy 預設模型。aiagent 對 tools 唯讀，無法自行換模型。
3. **安裝專案需要的執行環境**：例如 Python 要由管理員 `winget install --id Python.Python.3.12 -e --scope machine`。依賴套件請自行預先安裝，因為 AGENTS.md 禁止 Agent 擅自安裝，Codex 規則也會對 `pip install` / `npm install` 要求確認。
4. **Codex 登入**：`codex login`（有困難時可試 `codex login --device-auth`）。

## 4. 日常使用（aiagent 視窗）

```powershell
pwsh -NoProfile -File D:\AI-Development\tools\New-Project.ps1 -Name myapp      # 建專案：git init + AGENTS.md + 基準 commit
pwsh -NoProfile -File D:\AI-Development\tools\start-codex.ps1 -Project myapp   # 以固定的安全參數啟動 Codex
```

**一律用 `start-codex.ps1` 啟動 Codex**，不要直接打 `codex`。它會固定 `CODEX_HOME`、沙箱模式與核准政策，並確認工作目錄在 workspace 內。

之後在 Codex 內用自然語言下需求即可，例如：

```
請依 AGENTS.md 流程處理：在專案根目錄新增 add.js ……請透過 Antigravity 實作，完成後審查並回報。
```

Codex 會把任務寫成 `tasks\*.md`，呼叫 `run-agy.ps1`，再用 Git 審查結果。包裝腳本的摘要有 `exit_code`、`status`、`denied_actions`、`new_changes`：`SUCCESS` 但 `new_changes` 為 0，代表什麼都沒做，不是完成。

## 5. 目錄結構

```
<Root>\
  workspace\          專案（每個專案一個 Git repo），aiagent 可寫
  tasks\              Codex 寫給 agy 的任務檔，aiagent 可寫
  logs\               每次 agy 執行的紀錄（before/after/diffstat/json），aiagent 可寫
  codex-home\         Codex 設定與登入資料
    config.toml         沙箱與核准設定
    AGENTS.md           全域指示（如何呼叫 run-agy.ps1），aiagent 唯讀
    rules\default.rules 危險指令規則，aiagent 唯讀
  tools\              aiagent 唯讀
    run-agy.ps1         受控的 agy 呼叫入口
    start-codex.ps1     固定參數啟動 Codex
    New-Project.ps1     建立專案
    Setup-Lab-User.ps1  階段 B
    Test-Lab.ps1        階段 C 驗證
    agy-settings.template.json  agy 權限範本
    AGENTS.template.md  專案 AGENTS.md 範本
```

## 6. 安全模型與殘餘風險

由外而內的防護層：

1. **Windows 帳號與 ACL（最後一道、最可靠的防線）**：aiagent 是標準使用者，非系統管理員，無法 format、改系統。LAB 根目錄停用繼承，只有 workspace、tasks、logs、codex-home 可寫；tools 唯讀；磁碟機根目錄對 aiagent 明確拒絕寫入／刪除（非系統磁碟機的預設權限常讓一般使用者可寫，這點已實測發現並處理）。
2. **護欄唯讀**：Codex 的規則檔與全域 AGENTS.md 對 aiagent 唯讀，Codex 或 agy 無法改寫自己的規則。
3. **Codex 規則（`default.rules`）**：禁止刪除、格式化、磁碟、防毒／防火牆、提權、編碼指令、破壞性 Git 操作、`codex --yolo`、直接呼叫 `agy`；安裝套件、下載、`git commit/merge/tag` 需確認；只放行 `run-agy.ps1`。
4. **agy 權限引擎**：`settings.json` 的 allow／deny 清單與終端機沙箱；不使用 `--dangerously-skip-permissions` 或 `always-proceed`。
5. **包裝腳本**：限制專案必須在 workspace 內且為 Git repo、任務檔必須在 tasks 內、攔截明顯的破壞性字樣、檢查 exit code、`denied_actions` 與實際 Git 變更。
6. **AGENTS.md 行為約束**：含第 8 節破壞性指令保護，Codex 與 agy 都會讀到。

**殘餘風險（請知悉）：**

- 規則是前綴比對，可被 shell 包裝繞過；agy 的 deny 清單與 AGENTS.md 屬提示層級。真正擋得住的是第 1、2 層。
- aiagent 仍可**讀取**磁碟機上其他位置的檔案（刻意未拒絕讀取，以免 git、node 因無法讀取上層目錄而出錯）。敏感資料請勿放在 aiagent 讀得到的位置。
- agy 可修改專案內的任何檔案，包括專案根目錄的 `AGENTS.md` 與 `.codex\`。這些是 Git 追蹤的檔案，Codex 審查 diff 時要特別留意它們是否被改動。
- Codex 沙箱使用 `unelevated` 模式，隔離強度低於 `elevated`（標準使用者無法完成 elevated 所需的管理員佈建）。
- 預設**不**鎖 `config.toml`，因為 Codex 可能需要在其中記錄專案信任。若加 `-LockCodexConfig`，我們尚未驗證 Codex 在無法寫入時的行為；若新專案啟動時出現信任或設定寫入錯誤，請由管理員重跑腳本（不加該參數）。同理，Codex 無法再把「永遠允許」寫進規則檔，核准提示請選「只允許一次」。
- 使用 Gemini 免費層時，資料可能被用於改進產品；處理私有程式碼請確認目前條款或使用付費層。

## 7. 疑難排解

| 症狀 | 原因與解法 |
|---|---|
| 看不到 LAB 目錄 | 停用繼承後沒有授權人類帳號。以管理員執行 `icacls <Root> /grant "<帳號>:(OI)(CI)F" /T`，或重跑腳本並指定 `-HumanUser`。 |
| PowerShell 裡 `runas` 只印出說明 | 引號規則不同。改用 `Start-Process -Credential`，或在 cmd.exe 內執行 runas。 |
| `Test-Lab` 顯示可寫入磁碟機根目錄 | 非系統磁碟機預設權限過寬。重跑階段 A（會加上拒絕寫入）。 |
| agy 回 429，`limit: 0` | 該模型在免費層沒有配額。改用有配額的模型（`agy models`，寫入 `tools\agy-model.txt`），或為專案開通計費。 |
| agy 因 AGENTS.md 拒絕實作 | agy 也會讀 AGENTS.md。包裝腳本已固定加上角色聲明；請確認使用最新版 `run-agy.ps1`。 |
| 摘要 `denied_actions` 恆為 1 | 舊版 `@($null).Count` 陷阱，新版已過濾空值。 |
| Codex 報 `helper_unknown_error: setup refresh had errors` | 標準使用者無法完成 elevated 沙箱。確認 `config.toml` 的 `[windows] sandbox = "unelevated"`，並完全關閉後重啟 Codex。 |
| 新視窗找不到 `agy` | PATH 必須永久寫入使用者環境變數；新版 `Setup-Lab-User.ps1` 已處理。agy 位於 `%LOCALAPPDATA%\agy\bin`。 |
| `Project must be a git repository` | 看錯誤訊息中的 `Resolved`、`ProjectArg`、`User`。`-Project` 只能是資料夾名稱；專案須由 `New-Project.ps1` 建立。 |
| 包裝腳本成功但沒有檔案變更 | 看摘要 `new_changes`。為 0 表示 agy 沒做事（可能被拒絕或自行停下），查看 `logs\*.agy.json`。 |

## 8. 不可保存、不可複製

- `codex-home\auth.json`，以及 sessions、history、log：含登入憑證與對話內容。
- aiagent 使用者資料夾下的 `.gemini`（agy 登入快取）、`GEMINI_API_KEY`。
- aiagent 的密碼。
- ACL 匯出檔（SID 因電腦而異，由腳本重新套用）。

腳本與範本本身不含機密，可放進你自己的 Git 儲存庫。專案成果請用 Git 遠端備份，由人類帳號手動推送，不要讓 aiagent 推送。

## 9. 移植到新電腦的檢查表

- [ ] 複製 `Setup-Dual-Agent-Admin.ps1` 與本 README。
- [ ] 確認磁碟機與 `-Root` 路徑（不含空白）。
- [ ] 階段 A → B → C，依序完成。
- [ ] 完成第 3 節的手動步驟（agy 登入、模型、Codex 登入、執行環境）。
- [ ] `Test-Lab.ps1` 全部 PASS，且 `-Smoke` 通過。
- [ ] 用一個小專案跑完整流程（Codex → 任務檔 → agy → 審查）。
- [ ] 在下表記錄版本。

**版本記錄（在新環境填寫，用於日後比對差異）：**

| 項目 | 已驗證版本 | 新環境版本 |
|---|---|---|
| Windows | | |
| `codex --version` | | |
| `agy --version` | | |
| `node -v` | | |
| `git --version` | | |
| `pwsh -v` | | |
| agy 模型 | | |

agy 與 Codex 更新很快，旗標、設定格式、沙箱行為都可能改變。更新後務必重跑 `Test-Lab.ps1 -Smoke`，沒有全部通過就不要正式使用。