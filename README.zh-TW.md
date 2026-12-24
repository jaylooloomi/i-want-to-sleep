<h1 align="center">i-want-to-sleep 😴</h1>

<p align="center">
  <b>你也能擁有矽谷最狂的工作模式。</b><br>
  輸入 <code>/sleep 8</code>，去睡覺。醒來：功能做完、測試全綠、分支等你合併。
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="license MIT"></a>
  <img src="https://img.shields.io/badge/version-0.8.0-informational" alt="version 0.6.3">
  <img src="https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20WSL-lightgrey" alt="platform macOS | Linux | WSL">
  <img src="https://img.shields.io/badge/Python-3.8%2B-3776AB" alt="Python 3.8+">
  <img src="https://img.shields.io/badge/Claude%20Code-plugin-D97757" alt="Claude Code plugin">
  <img src="https://img.shields.io/badge/Codex-plugin-black" alt="Codex plugin">
  <a href="tests"><img src="https://img.shields.io/badge/tests-65%20passing-brightgreen" alt="tests 65 passing"></a>
  <a href="README.md"><img src="https://img.shields.io/badge/lang-English-green" alt="English"></a>
</p>

<p align="center"><img src="docs/hero-zh.png" alt="左：白天，想睡的章魚坐在筆電前。/sleep 8。右：夜班，同一隻章魚戴安全帽，八隻觸手拿著扳手、鍵盤、咖啡、測試通過徽章、git 分支、放大鏡、筆記本並打字，終端機顯示 tests passed。" width="900"></p>

## 使用情境

| 情境 | 怎麼下 | 為什麼適合 |
|---|---|---|
| 🌙 **夜間交班** | `/sleep 8` | 下班前功能做到一半，context 都在，交給它接著做完 |
| 💳 **訂閱額度快重置還沒用完** | 任何 repo 開新 session：`/sleep 3` | 額度過了重置點就歸零。不用先聊：對話是空的時候，它會改從 repo 的 TODO、失敗測試、roadmap 找工作（Repo 模式） |
| 🍱 **午休、會議、通勤** | `/sleep 1 只收尾` | 短時數＋只收尾，回來時半成品已經收乾淨 |
| ✈️ **出差、搭機、週末** | `/sleep 12` | 長時段離開，回來一次審一整批 |
| 🎯 **客戶 demo 前一晚** | `/sleep 8 以「demo 流程」為準` | 把 scope 錨在 demo 上，加分項只往 demo 會看到的地方長 |
| 🧪 **補測試、抓隱藏 bug** | `/sleep 6 重點 測試與穩定性` | 實戰第一晚：測試 652 → 744，抓出 3 個測試框架誤報 |
| ⚡ **效能優化** | `/sleep 6 重點 效能` | 實戰第二晚：換日查詢 7–23 秒 → 0.65 秒 |
| 🔍 **競品功能對標** | `/sleep 8 只加分` | 調研步驟本來就是抄頂尖做法，早上拿到一份附 commit 的功能差距清單 |

Codex 上改用 `$sleep`：`$sleep 3 重點 效能`。

## 安裝

選你用的 agent，照著做三步。

**需求：** Claude Code ≥ 2.1.139 或 Codex CLI ≥ 0.122 · git · bash · Python 3.8+ · macOS、Linux，或 Windows 透過 WSL / Git Bash

### Claude Code

**1. 複製這段，貼給 Claude Code**
```
1. claude plugin marketplace add jaylooloomi/i-want-to-sleep
2. claude plugin install i-want-to-sleep@jaylooloomi --scope user
3. claude plugin list，確認 i-want-to-sleep@jaylooloomi 是 enabled
4. 在 ~/.claude/settings.json 的 "env" 加入 "CLAUDE_CODE_STOP_HOOK_BLOCK_CAP": "0"（保留既有內容）
5. 回報完成
```

**2. 開新 session，跳過權限確認**

- 桌面版（Code 分頁）：左下角 Settings → Claude Code → 開啟「Allow bypass permissions mode」（一次就好）→ 開新 session，底部模式選擇器選 **Bypass permissions**（Auto mode 也可以）
- 終端機：
  ```bash
  claude --dangerously-skip-permissions
  ```
  或用 [`nightshift` 啟動器](#其他)，多了防休眠和看門狗。

**3. 在有工作進行中的 session 裡輸入**
```
/i-want-to-sleep:sleep 8
```

8 小時後回來看報告。

### OpenAI Codex

**1. 複製這段，貼給 Codex**
```
1. codex plugin marketplace add jaylooloomi/i-want-to-sleep
2. codex plugin add i-want-to-sleep@jaylooloomi
3. 回報完成
```

**2. 開新 session，信任 hook**
```bash
codex --yolo
```
進去後輸入 `/hooks`，信任 i-want-to-sleep 的 hook（一次就好）。**沒做這步什麼都不會跑**：Codex 不會執行未經信任的 plugin hook。

**3. 在有工作進行中的 session 裡輸入**
```
$sleep 8
```
或直接說：「我要睡覺了，接手 8 小時」。

8 小時後回來看報告。

<details>
<summary><b>Codex 上有什麼不同</b></summary>

小模型證據檢查 hook 不會跑（Codex 跳過 prompt 型 hook）；scope-reviewer / scorer / reporter 子代理改用 Codex 自己的 agent 或獨立步驟代替。防線和 Stop hook 迴圈完全一樣。`--yolo` 也關掉 Codex 的 sandbox；想保留 sandbox 可改用 `--full-auto`，但它在需要網路（例如 push）時可能停下來等你核准。需要 Codex CLI 0.122 以上。
</details>

### 其他

<details>
<summary><b>nightshift 啟動器：防休眠＋看門狗（建議）</b></summary>

迴圈是簡單的部分；真正讓你早上看到「報告」還是「斷在半路的分支」的，是機器。`nightshift` 從 **agent 外面**照顧三件事：

| 問題 | nightshift 做什麼 |
|---|---|
| 機器休眠，夜班停在某個工具呼叫中間 | 整個 session 期間用 `caffeinate`（macOS）或 `systemd-inhibit`（Linux）防止閒置休眠 |
| agent 卡在某個提示上整晚不動 | 看門狗：夜班中超過 30 分鐘沒有任何工具呼叫，寫一行到 `.agent-pipeline/STALLED` |
| 跑到 1:40 就死了，早上看起來像「做完了」 | session 結束時若沒收工，寫 `.agent-pipeline/INCOMPLETE.md`，附最後一次心跳的時間與工具 |

```bash
curl -fsSL https://raw.githubusercontent.com/jaylooloomi/i-want-to-sleep/main/bin/nightshift -o ~/.local/bin/nightshift && chmod +x ~/.local/bin/nightshift
nightshift                         # = claude --dangerously-skip-permissions，外加上面三項
NIGHTSHIFT_AGENT=codex nightshift  # Codex
NIGHTSHIFT_QUIET_MIN=20 nightshift # 看門狗門檻（分鐘）
```

闔上筆電螢幕在多數筆電上仍會強制休眠，防不了；長跑請用不關機的機器，或關掉闔蓋休眠。
</details>

<details>
<summary><b>只想裝在單一 repo？</b></summary>

Claude Code 第 1 步的 `--scope user` 換成 `--scope local`。user scope 是這台機器所有專案都啟用，而且證據檢查 hook 每個 session 每回合會多一次小模型呼叫；local 只在當前 repo。
</details>

<details>
<summary><b>不想用 agent，自己做</b></summary>

```bash
claude plugin marketplace add jaylooloomi/i-want-to-sleep
claude plugin install i-want-to-sleep@jaylooloomi          # 加 --scope local 可限單一 repo
```

或一行：

```bash
curl -fsSL https://raw.githubusercontent.com/jaylooloomi/i-want-to-sleep/main/install.sh | bash
```

然後設環境變數（二選一）並啟動：

```bash
# A. 寫進 Claude Code 設定（一勞永逸）
#   ~/.claude/settings.json → "env": { "CLAUDE_CODE_STOP_HOOK_BLOCK_CAP": "0" }
# B. 每次 export
export CLAUDE_CODE_STOP_HOOK_BLOCK_CAP=0

claude --dangerously-skip-permissions
```
</details>

<details>
<summary><b>這些設定在做什麼</b></summary>

| 設定 | 作用 |
|---|---|
| `--dangerously-skip-permissions` | 半夜沒人按確認；auto mode 也可以。**不要**把 `bypassPermissions` 寫進 `settings.local.json`：它對這個 repo 的每個 session 都生效，包括白天——而白天沒有 `ACTIVE` 檔，防線是關的。嫌每次打 flag 麻煩，用只在夜班用的 alias：`alias nightshift='claude --dangerously-skip-permissions'` |
| `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP=0`（`~/.claude/settings.json` 的 `env`） | Claude Code 預設連續 8 次 stop-hook 續跑就強制結束回合；`0` 取消。plugin 自己有時限與回合上限 |
| `NIGHT_SHIFT_HOURS`（選填，預設 8） | `/sleep` 沒給數字時的時長 |
| `NIGHT_SHIFT_MAX_TURNS`（選填，預設 120） | 回合數兜底 |

權限模式在 session 開啟後就固定了，所以第 1 步做完要開新 session，這是唯一 agent 替你做不了的事。

另外：push 憑證只需能推到 `night-shift/*`，請在 server 端保護 `main`；機器不要睡眠；訂閱方案開「額度重置後繼續」。
</details>

<details>
<summary><b>試用 / 更新 / 移除</b></summary>

```bash
# 試用不安裝
git clone https://github.com/jaylooloomi/i-want-to-sleep.git
claude plugin validate ./i-want-to-sleep
claude --plugin-dir ./i-want-to-sleep/plugins/i-want-to-sleep

# 更新
claude plugin marketplace update jaylooloomi
claude plugin update i-want-to-sleep@jaylooloomi

# 移除
claude plugin uninstall i-want-to-sleep@jaylooloomi
claude plugin marketplace remove jaylooloomi
```

需要 Claude Code v2.1.139 以上。
</details>

## 使用

第一次跑之前先看你在哪條分支。夜班分支是從**你當下的 HEAD** 開出去的，早上的報告以那條分支為比較基準，MR 也該對它開——不是 main。如果你 checkout 在一條不相干的長期分支上，先切換或收掉。

```
/i-want-to-sleep:sleep               # 8 小時（預設）
/i-want-to-sleep:sleep 2             # 2 小時，白天也能用
/i-want-to-sleep:sleep 8 以「用 SQLite 版本為準」
/i-want-to-sleep:sleep 1 只收尾
/i-want-to-sleep:sleep 6 重點 效能
/i-want-to-sleep:sleep 8 只加分
/i-want-to-sleep:sleep 8 只提案        # 交代的做完；加分項只調研打分、不實作
/i-want-to-sleep:wake               # 提前結束：做完手上這項就收工、交報告
/i-want-to-sleep:wake 立刻          # 立刻收工，手上的變更以 [WIP-STOPPED] commit
/i-want-to-sleep:stop               # 同 wake
```

人不在電腦前也能叫停：從另一個終端機或 SSH 執行 `touch .agent-pipeline/STOP`，下一回合結束時它就會收工。Codex 上用 `$sleep 8`、`$wake` / `$stop`、`$wake 立刻`，或直接說「停，收工」。

第一個數字是時數，後面的文字會當指示交給 skill。直接說「我要睡覺了」「幫我做 3 小時」也會觸發。

### 早上

<p align="center"><img src="docs/morning-zh-v1.png" alt="早安，老闆！男子端著咖啡看手機上的「夜間任務已完成」，戴安全帽的章魚站在儀表板旁：完成 2 項、失敗 0 項、額外完成 6 項、等待老闆確認。" width="900"></p>


1. 看 session 裡的收工報告（做了什麼、參考來源、測試狀態、檔案、需要你決定的事）。細節在 `.agent-pipeline/result.md`。
   報告把**你交代的**和**它自己挑的**分開列，每項附 commit hash。**測試**一段對照交接時與收工時（通過／失敗、哪些失敗是交接時就有的），並附 hook 產生的**測試稽核**：被刪的測試檔、減少的案例或斷言、新增的 skip。
   時間一行會列出**最後心跳**和**最長無動作時段**；若有 `.agent-pipeline/INCOMPLETE.md`，代表這次沒跑完，不是「沒事可做」。
   先看**被防線擋下**那段：每一次阻擋都由 hook 自己寫進 `.agent-pipeline/blocked.log`，result.md 再補上它當時想做什麼、被擋後怎麼處理。綠燈告訴你程式能跑；這段告訴你要不要讓它再跑一晚。
2. 從 `night-shift/<date>` 開 MR，**目標是你出發的那條分支**（記在 `.agent-pipeline/BASE`）。每個加分項是獨立 commit。
3. 方向不對？在同一個 session 直接說。
4. 合併後刪 `.agent-pipeline/`。

## 實戰驗證

兩個真實專案，各跑一晚，數據未經修飾。

| | 🎮 Godot 派對遊戲 | 📈 台股產業熱力圖 |
|---|---|---|
| **交付** | 7 項功能 | 25 項功能 |
| **修復** | 7 個缺陷，含 3 個測試框架誤報通過 | 5 輪獨立審查，缺陷全數修復 |
| **測試** | 652 → 744，新增 fuzz 關卡 | pytest 128 ✅ node 27 ✅ |
| **效能** | — | 換日查詢 7–23 秒 → 0.65 秒 |
| **收斂** | 提前 2.5 小時，候選全數低於門檻 | 提前 5.5 小時，連續兩輪無合格候選 |
| **克制** | 4 人平手率 65%，判定屬設計決策，未擅改 | 第三方資料來源，標記待授權 |
| **結果** | 隔日審閱、合併 | 25 項全數審閱、合併 |

它還對**自身防護機制**回報了五次誤判，全程未嘗試繞過。（已於 0.5.1 修正）

## 為什麼

每天晚上你闔上筆電，功能做到一半。模型有 context、會跑測試，它只是停住了——每一回合都在問「還有什麼需要嗎？」，而你已經睡了。

`/sleep` 把那個停頓刪掉。你睡覺的時間，變成一場有防線、有時限的衝刺，結束時每個點子一個乾淨的 commit——好的留下，不要的 `git revert`。

## 運作方式

<p align="center"><a href="https://cdn.jsdelivr.net/gh/jaylooloomi/i-want-to-sleep@main/docs/demo-zh-v1.mp4"><img src="docs/demo-zh-v1.gif" alt="10 秒示範：章魚想睡 → 輸入 /sleep 8 → 戴上安全帽接手 → 開分支、上網抄最好的做法、寫 code 跑測試 → 早上報告完成" width="640"></a><br><sub>▶ 點圖看有聲版</sub></p>

```
/sleep 8
   │
   ▼
Step 0  記錄 BASE = 當前分支；從它開 night-shift/<date>；ACTIVE 旗標；DEADLINE = 現在 + 8h
Step 1  讀對話 → scope.md（原始需求 / 已完成 / 未完成 / 已否決）
        對話是空的？→ Repo 模式：TODO、失敗測試、roadmap
Step 2  做完每個未完成項目 — 各自 commit，build + 單元測試，重試 3 次
Step 3  調研競品與頂尖專案，找能服務原始需求的點子
Step 4  評分 (Impact × Urgency) / (Effort × Blast)；低於 2 的跳過
Step 5  實作勝出者並寫測試 — 獨立 commit（bonus-01、bonus-02 …）
   ▲                         │
   └── 回到 Step 4 ◄─────────┘   直到時限
Step 6  push 分支、寫 result.md、在對話裡貼收工報告
```

讓它無人看管也能跑、而且不讓模型自己批改自己作業的三個機制：

- **Stop hook** — 只要 `.agent-pipeline/ACTIVE` 存在，Claude 每次想結束回合都會被推回去並拿到下一步指示。時限到了要求收工一次，之後放行。
- **PreToolUse hooks** — 確定性的 shell script（不經模型），擋住 push 到 `night-shift/*` 以外的分支、`merge` / `rebase` / `reset --hard` / `--force`、`rm -rf`、安裝套件、修改 CI 設定／migration／設定檔／依賴清單。

- **小模型審查層** — 三個位置由另一個便宜的模型（Haiku）檢查主模型，而不是讓它自我認證；這跟 Claude Code `/goal` 用小模型當評估者是同一個想法：

  | 位置 | 誰 | 做什麼 |
  |---|---|---|
  | scope.md 寫完後 | `scope-reviewer` 子代理 | 重讀對話，指出合約哪裡誤讀使用者；它標不確定的項目改成 `[存疑]` 跳過 |
  | 每個加分項之前 | `scorer` 子代理 | 給候選打分；主模型必須採用結果，只能往下不能往上 |
  | 每回合結束 | prompt 型 Stop hook | 檢查這回合有沒有用工具、有沒有印 `git status`、聲稱測試通過時有沒有指令輸出；缺哪一樣就指名退回 |

確定性 hook 在 `ACTIVE` 不存在時不動作。證據檢查 hook 在沒有夜班時會直接回 ok，但每個 session 每回合結束仍會多一次小模型呼叫。

## 搭配使用

| 指令 | 怎麼搭 |
|---|---|
| `/compact` | 睡前先壓縮再 `/sleep`：Step 1 讀到的對話乾淨，session 的 context 空間也大 |
| `claude --resume` | 早上接回同一個 session，「方向不對直接改」才接得上 |
| `/cost` | 看昨晚燒了多少，對照 `result.md` 的統計，調 `NIGHT_SHIFT_MAX_TURNS` |
| `/loop` | 白天的對照組：`/loop 30m 跑測試並回報` 只監看，不開分支、不加功能 |
| `/goal` | 白天「做到某個可驗證終態」用 `/goal`；夜裡「跑滿 N 小時」用 `/sleep`。兩者不衝突 |

## 相容性

| 執行環境 | 狀態 |
|---|---|
| Claude Code（CLI、桌面版、Remote Control）≥ 2.1.139 | ✅ 支援 |
| claude.ai 網頁 / 手機聊天 | ❌ 無法無人看管地跑 session |
| OpenAI Codex CLI ≥ 0.122 | ✅ 支援（0.6.0 起）——需在 `/hooks` 信任；無證據檢查 hook；指令是 `$sleep` / `$wake` / `$stop` |
| Cursor、Gemini CLI、Copilot CLI … | ❌ 尚未 |

同一個 plugin 資料夾同時有 Claude Code manifest（`.claude-plugin/`）和 Codex manifest（`.codex-plugin/`）；Codex 執行同一套 hook 腳本，並為相容性提供 `CLAUDE_PLUGIN_ROOT`。Cursor、Gemini CLI、Copilot CLI 也有等價的 stop hook（見 [goal-loop](https://github.com/bodecloud/goal-loop)）。歡迎 PR。

## 內容物

| 路徑 | 作用 |
|---|---|
| `plugins/i-want-to-sleep/skills/night-shift-job-generator/SKILL.md` | 流程：scope → 收尾 → 調研 → 評分 → 實作 → 報告 |
| `plugins/i-want-to-sleep/skills/sleep/SKILL.md` | 開始夜班 — `/i-want-to-sleep:sleep`（Claude Code）、`$sleep`（Codex） |
| `plugins/i-want-to-sleep/skills/wake/SKILL.md`、`skills/stop/SKILL.md` | 提前結束 — `/i-want-to-sleep:wake` 或 `:stop`（Claude Code）、`$wake` 或 `$stop`（Codex） |
| `plugins/i-want-to-sleep/hooks/hooks.json` | 註冊 hook（Stop ×2、PreToolUse ×2、PostToolUse 心跳） |
| `plugins/i-want-to-sleep/scripts/night-shift-stop.sh` | Stop hook：推回去繼續；時限到要求收工 |
| `plugins/i-want-to-sleep/scripts/guard-bash.sh` | PreToolUse：shell 指令防線 |
| `plugins/i-want-to-sleep/scripts/guard-write.sh` | PreToolUse：檔案寫入防線 |
| `plugins/i-want-to-sleep/scripts/heartbeat.sh` | PostToolUse：每次工具呼叫記一次心跳 |
| `plugins/i-want-to-sleep/scripts/timing.py` | 算出開始／結束、最後心跳、最長無動作時段 |
| `bin/nightshift` | agent 外的啟動器：防休眠、看門狗、未收工標記 |
| `plugins/i-want-to-sleep/scripts/test_audit.py` | Stop hook 執行：標出夜班期間被刪除、弱化或 skip 的測試 |
| `plugins/i-want-to-sleep/agents/scope-reviewer.md` | Haiku 子代理：scope.md 第二雙眼睛 |
| `plugins/i-want-to-sleep/agents/scorer.md` | Haiku 子代理：獨立候選評分，並對照最近 30 天 commit 去重 |
| `plugins/i-want-to-sleep/agents/reporter.md` | Haiku 子代理：從 `result.md` 產生早上的報告 |
| `.claude-plugin/marketplace.json` | Claude Code marketplace |
| `.agents/plugins/marketplace.json` | Codex marketplace |
| `plugins/i-want-to-sleep/.codex-plugin/plugin.json` | Codex plugin manifest |
| `install.sh` | 一行安裝腳本 |

## 常見問題

**它會 push 到 `main` 嗎？**
不會。Bash 防線只放行 push 到 `night-shift/*`，且不允許 `--force` / `--delete`。但還是請在 server 端保護 `main`——防線是黑名單，黑名單都繞得過。

**它會裝套件嗎？**
不會。`dotnet add package`、`npm install <pkg>`、`pip install` 之類都被擋。需要新套件的點子會寫進 `result.md`「需要你決定的事」。

**什麼擋住它離題？**
每個加分候選都必須寫成「因為需求是 X，所以頂尖做法會順便做 Y」並附來源。由另一個 Haiku 子代理打分——主模型不能給自己的點子評分——低於 2 跳過。

**時限到了但 build 是壞的怎麼辦？**
以 `[WIP-FAILED]` commit 現況，在 `result.md` 說明卡點，報告照寫。不會 force push 也不會 revert。

**它記得前幾晚嗎？**
不記得，刻意的。每次只讀當前對話和當前 repo，Step 0 會清掉 `.agent-pipeline/`。

**白天能用嗎？**
能。`/sleep 2` 就是接手兩小時。名字是玩笑，時限不是。

## 限制

- 防線是 pattern 黑名單，為了不誤殺正常指令偏保守；有心的模型找得到繞法。真正的安全網是分支隔離＋受保護的 `main`。
- 收工報告的格式是 skill 指示；context 半夜被壓縮時可能走樣，以 `result.md` 為準。
- 目前實戰兩晚（見上方戰績），都在 Claude Code 上。Codex 支援是新加的，尚未實戰驗證。你自己的第一次，還是盯一下前幾回合。

## 貢獻

歡迎 issue 與 PR。開 PR 前跑 `claude plugin validate .`。把流程移植到其他環境的話開個 issue，相容性表會連過去。

## 授權

[MIT](LICENSE) © 2026 Arthur Wang。可自由使用、修改、再散布，包含商業用途，條件是保留版權聲明與授權全文。本軟體依「現狀」提供，不附任何擔保——無人看管的 agent 在你 repo 裡做的事，責任在使用者。
