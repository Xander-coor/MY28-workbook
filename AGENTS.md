# MY28 Momentum Workbook — 共用工作規則

所有 AI 與所有機器共用這一份規則：Claude Code 讀 `CLAUDE.md`（它匯入本檔），Codex 直接讀本檔，其他 AI（例如 Grok）進 repo 後先讀本檔。規則只改這一份。

## 30 秒上手

1. `git pull --rebase`。
2. 讀 [STATUS.md](STATUS.md)：目前進度、待辦、誰負責。
3. 讀 [docs/decisions.md](docs/decisions.md)：已定案的內容與寫作規則，不要推翻。
4. 需要看簡報或 brief 的內容，讀 `content/` 的快照；正本位置見 [docs/sources.md](docs/sources.md)。

## 專案是什麼

Momentum MY28 workbook（產品型錄）提案。新增 Mobility 類別三台車：DEVA+、DEVI+、Taggie（台灣市場），另含 E-bike：Vida E+ 系列與 Espresso E+（日本版）。我們負責 workbook 的頁面架構、各頁角度與草稿、給 copywriter（CW）的 brief；正式文案由 CW 寫，正式版面由設計師做。

## 資料放哪裡

| 類型 | 放哪 |
|---|---|
| 文字工作檔（.md / .csv / 腳本） | 本 repo，所有機器以 repo 為準 |
| 提案簡報 | Figma（正本）；repo 放文字快照 |
| CW brief | Google Doc（正本，使用者在編輯）；repo 放文字快照 |
| 原始檔、大型文件、產出檔（.pptx / .pdf / .docx / 圖片 / .html） | Google Drive「MY28 workbook」https://drive.google.com/drive/folders/1cLBkhtOge40Ka0Qc00TdQgeAu4czlfCn （`sources/`、`references/`、`outputs/`），不進 git |
| 機密檔 | 永遠不進 repo，也不把內容轉述進 repo |

## 工具權限

| AI | 能做 | 不能做 |
|---|---|---|
| Claude Code | Figma MCP、Google Docs / Drive connector、git | — |
| Codex、Grok 等 | 讀寫 repo 文字檔、git | 通常無法直接改 Figma 或 Google Doc：把要改的內容寫成 STATUS.md 任務，署名 `Claude` 或 `使用者` |

改了 Figma 或 Google Doc 的 AI，要同步更新 `content/` 對應快照並 push。

## 接手流程

[STATUS.md](STATUS.md) 是各 AI 唯一的對接口，使用者不會轉貼指令。使用者說「**接手**」時：

1. `git pull --rebase`，讀 STATUS.md、本檔與 docs/decisions.md。
2. 做署名給自己、狀態 `待辦`、依賴已完成的任務，照編號順序。
3. 先認領：狀態改 `進行中（AI／機器／日期）`，commit + push 後才動工；push 被拒就 pull 重看。
4. 做完：狀態改 `完成（commit 短碼）`，在「紀錄」寫結果，commit + push。
5. 做不下去：狀態改 `卡住（原因；需要誰）`，push 後換下一個。
6. 發現別人該做的事：新增任務並署名對方；需要使用者決定的署名 `使用者`。
7. 結束前在 STATUS.md「交接紀錄」最上面加一行，並在對話裡跟使用者回報。

commit 訊息開頭寫任務編號，例如 `T03: update DEVI+ taglines`。

## 同步規則（Windows / Mac 多機器）

- 開工先 `git pull --rebase`，收工就 commit + push；換機器前一定先推。
- 一次只有一台改同一份檔；衝突時保留雙方內容合併，不確定就問使用者。
- 檔名用英文與連字號；文字檔一律 UTF-8、LF 換行（`.gitattributes` 已設定）。
- 不提交機器專屬設定：`.claude/settings.local.json`、`.codex/`、`.env`、`.DS_Store`。

## 內容規則（摘要，完整版見 docs/decisions.md）

- 不寫價格、NIBT、成本等內部數字；「功能俱備，可開通」不得對外。
- 規格以 spec1 為準；舊數字 60 km+ / 32 km/h / LiFePO4 已作廢。
- 三台都不能載人；display 不是賣點；先講機構與騎乘。
- 不抄過去 workbook / launch book 的句子。
- 給 CW 的說明寫在 Google Doc，不放進 Figma。
- 和使用者溝通用繁體中文；Figma 與 workbook 內容用型錄英文。
- 使用者說刪除就直接刪，不留刪除線或理由。

## 目錄

```
AGENTS.md / CLAUDE.md   AI 工作規則
STATUS.md               進度、任務看板、交接紀錄
README.md               各機器初始設定
docs/decisions.md       已定案的內容決策與寫作規則
docs/sources.md         正本位置、Figma 節點、原始檔清單
content/                Figma 簡報與 CW brief 的文字快照、Espresso E+ 資料整理
reference/              tagline 字庫
```

Google Drive「MY28 workbook」結構與檔案清單見 [docs/sources.md](docs/sources.md)。在 repo 裡引用 Drive 檔案時寫 Drive 相對路徑，例如 `Drive: sources/Deva.png`。
