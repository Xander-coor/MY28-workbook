# MY28 Momentum Workbook

Momentum MY28 workbook 提案的工作 repo：頁面架構、各頁內容決策、給 copywriter 的 brief，以及 Figma / Google Doc 的文字快照。多台電腦（Windows / Mac）與多個 AI（Claude Code、Codex、Grok 等）透過這個 repo 接力。

**AI 請先讀 [AGENTS.md](AGENTS.md)，再讀 [STATUS.md](STATUS.md)。**

## 各機器初始設定

1. 安裝 git，並登入 GitHub（HTTPS 憑證或 `gh auth login`）。
2. clone：
   ```
   git clone https://github.com/Xander-coor/MY28-workbook.git
   ```
3. Claude Code：用 VS Code 或 Claude Desktop 開啟 repo 資料夾，`CLAUDE.md` 會自動載入規則。要改 Figma 或 Google Doc，需在該機器的 Claude 連上 Figma 與 Google Drive / Docs connector。
4. Codex：開啟 repo 資料夾即可，會讀 `AGENTS.md`。
5. 其他 AI（例如 Grok）：請它先讀 `AGENTS.md`、`STATUS.md`、`docs/decisions.md`。

## 日常

- 開工：`git pull --rebase`
- 收工：`git add -A && git commit -m "T0x: ..." && git push`
- 使用者對任何 AI 說「接手」，該 AI 就照 AGENTS.md 的接手流程做 STATUS.md 裡署名給它的任務。
