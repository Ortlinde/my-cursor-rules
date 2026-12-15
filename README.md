# My Cursor Rules

個人的 Claude Code + Cursor 規則庫（單一正本）。安裝與同步邏輯在 [Ortlinde/eztools](https://github.com/Ortlinde/eztools) 的 `unity-dev-rules` plugin。

## Repo 結構

```
global/claude-global.md        全域指示正本（~/.claude/CLAUDE.md stub 會 @import 這份）
global/agents/*.md             子代理：code-reviewer、complexity-triage、coder
templates/CLAUDE.project.md.tmpl   專案 CLAUDE.md 模板
.cursor/rules/*.mdc            規則正本（/init-machine 會轉成 ~/.claude/rules）；my-base-rules（通用）、my-csharp-rules（C#/Unity，僅 .cs）
.cursor/postmortem/            postmortem（categories 3-way 同步；README、changelists 只補缺少的檔案）
```

## 安裝清單

### 0) 前置需求

- Claude Code
- Git for Windows（bash 需在 PATH；plugin hook 為 `.sh`）

### 1) 每台機器做一次

```powershell
claude plugin marketplace add Ortlinde/eztools
claude plugin marketplace update ortlinde-tools
claude plugin install unity-dev-rules@ortlinde-tools
claude plugin install crlf-tab-formatter@ortlinde-tools
```

然後在 Claude Code 內執行：

```
/init-machine
```

`/init-machine` 會：定位本 repo（找不到時詢問路徑，並建議 git clone 指令）；寫入 `~/.claude/CLAUDE.md` stub（`@<clone>/global/claude-global.md`，有差異時先停下回報，並留 `.bak`）；安裝 `~/.claude/rules` 與 `~/.claude/agents`；設定 `RULES_SYNC_DIR`。Cursor 會直接匯入 plugin 的 skills（不再鏡像到 `~/.agents/skills`；Codex 不支援這些 skills）。4 個入口 skill（`/init-machine` 等）只能在 Claude Code 執行。升級時 `/init-machine` 會把先前鏡像到 `~/.agents/skills` 的副本移到 `~/.claude/.legacy-backup`。

驗證：`/plugin list`、`/memory`；檢查 `~\.claude\agents\` 內有 coder.md、code-reviewer.md、complexity-triage.md，並在新 session 請 Claude 列出可用的 subagents（三個都應出現）。

從 unity-dev-rules 1.x 升級：執行一次 `/init-machine`，舊的 `~/.claude/skills` 與 `~/.claude/commands` 副本會被移到備份資料夾。

### 2) 每個專案

```
/init-project
```

會詢問團隊或個人專案：團隊 -> 寫入 `CLAUDE.local.md` 並加入 `.git/info/exclude`；個人 -> 寫入 `CLAUDE.md`。已存在的檔案不會覆蓋。

驗證：Cursor 的 Customize -> Rules / Skills / Agents。

### 3) 更新

```
/pull-rules
```

- `/init-machine`、`/init-project`、`/pull-rules` 啟動時會先對 clone 執行 `git pull --ff-only`（分歧時警告並繼續；clone 處於 rebase/merge 中則中止）。
- 全域規則：`claude-global.md` 透過 @import，clone 更新後立即生效；`~/.claude/rules` 與 `~/.claude/agents` 需重新執行 `/init-machine` 才會刷新（re-run `/init-machine` to refresh global rules and agents）。
- `/pull-rules`：以 repo 版本為準；自上次 pull 後在專案本地修改過的規則檔，會先備份到 `.cursor/.rules-backup/<stamp>/` 並警告（狀態記在 `.cursor/.rules-sync.json`）；postmortem `categories/*.md` 與規則採相同的 3-way 邏輯（狀態鍵為 `postmortem/categories/<檔名>`）；其餘 postmortem 內容（README、changelists）只補缺少的檔案，絕不動 `project-specific/`。
- 上游已刪除的檔案：本地未修改者移到 `.cursor/.legacy-backup/<stamp>/` 並從狀態移除；本地有修改者保留並警告。`/init-machine` 會把 `~/.claude/rules`、`~/.claude/agents` 中帶有 managed 標記、但 repo 已無對應來源的檔案移到 `~/.claude/.legacy-backup/<stamp>/`（無標記者不動）。加 `-Preview` 只列出動作、不寫入。
- 首次升級到 2.2.0 後的第一次 /pull-rules 會為 postmortem categories 建立基準；與 repo 不同的 categories 會備份到 .cursor/.rules-backup/<stamp>/ 並被取代。只需把你實際在本地新增的條目合併回去，再 /push-rules。
- clone 路徑不可含空白。

### 4) 回推

```
/push-rules
```

- 只推送 repo 已追蹤、且自上次 pull 後被修改的規則檔與 postmortem category 檔；若 repo 端同一檔案也有變更（或沒有基準），回報 CONFLICT 並略過該檔（不覆蓋），其餘安全檔案照常 commit/push，最後列出 CONFLICT 摘要並以結束碼 3 結束。解法：先 `/pull-rules`（本地版本會備份）、從備份合併、再 `/push-rules`。
- 新規則檔與新 category 檔需直接加到 clone 內。
- 只 commit `.cursor`、`global`、`templates` 路徑；clone 內尚未 commit 的 `global/` 修改會被一併納入同步 commit，若要獨立 commit message 請先自行提交。
- 尚未 push 的 commit 會在下次執行時重試。
- 全域規則（`global/`）直接在 clone 內編輯。

### 5) 選用 plugins

| Plugin | Marketplace | 用途 |
|--------|-------------|------|
| `cowork-journal` | `ortlinde-tools` (Ortlinde/eztools) | 跨 agent 的 `.cowork/` 日誌 |
| `planning-with-files` | `planning-with-files` (OthmanAdi/planning-with-files) | 檔案式規劃 |
| `project-planner-skill` | `claude-skills-marketplace` (adrianpuiu/claude-skills-marketplace) | 專案規劃文件 |
| `socraticode` | `socraticode` (giancarloerra/socraticode) | 語意程式碼搜尋 |
| `superpowers` | `claude-plugins-official` | 開發工作流 skills |
| `code-review` | `claude-plugins-official` | PR 審查 |
| `skill-creator` | `claude-plugins-official` | 建立/改進 skills |
| `claude-md-management` | `claude-plugins-official` | 維護 CLAUDE.md |
| `commit-commands` | `claude-plugins-official` | commit / push / PR 指令 |
| `claude-code-setup` | `claude-plugins-official` | 自動化建議 |
| `hookify` | `claude-plugins-official` | 以規則建立 hooks |
| `github` | `claude-plugins-official` | GitHub MCP（PAT 只放本機，絕不進 repo） |
| `unity` | `claude-plugins-official` | Unity 官方 skills |

### 6) 團隊 repo 注意事項

- 個人規則寫入 `.git/info/exclude`（不進版控）：`.cursor/`、`CLAUDE.local.md`。
- Perforce 專案用 `.p4ignore` 排除同樣路徑。
- 絕不覆蓋團隊既有的 `CLAUDE.md`。

### 7) 手動備案

注意：以下 robocopy 會覆蓋本地修改（不會備份），與 `/pull-rules` 不同。

```powershell
# rules
robocopy <repo>\.cursor\rules <proj>\.cursor\rules /E
# postmortem（只補缺少的檔案，保留專案累積內容；categories 不會被此 robocopy 更新）
robocopy <repo>\.cursor\postmortem <proj>\.cursor\postmortem /E /XC /XN /XO /XD project-specific
# 全域 stub（路徑換成實際 clone）
Set-Content ~/.claude/CLAUDE.md "<!-- managed-by: my-cursor-rules stub -->`n@<clone>/global/claude-global.md"
```

## 備註

- 在 Git Bash 內以 `claude -p` 傳 slash command 時需加 `MSYS_NO_PATHCONV=1`，避免路徑被轉換。

## License

MIT
