# STATUS

最後更新：2026-12-04（Claude，雲端）

## 目前進度

- **提案簡報（Figma p.00–27）**：p.03–13、p.25 已逐頁 review 定案（內容見 `content/deck-v2-snapshot.md`）。規格頁 14–20 依 spec1 完成，不再動。
- **CW brief（Google Doc）**：已完成並排版，範圍 p.03–13、p.25。Key features 標示 on hold。正本是原版（16oSuc…），已寄給 CW。
- **CW 聯絡**：2026-12-04 收到第一批 deliverable（`content/cw-deliverable-01.md`，原檔在 Drive `Draft/`）。p.03–06、08、11 有改寫；09、12、25 未改；Key features 照 on hold。
- **其他**：p.21 配件、p.22 E-bike section tagline、p.26–27 尚未處理；Figma 其他舊頁面不更新。

## 任務看板

狀態：`待辦`／`進行中（AI／機器／日期）`／`完成（commit）`／`卡住（原因）`

| 編號 | 任務 | 署名 | 依賴 | 狀態 |
|---|---|---|---|---|
| T01 | 審 CW 第一批（`content/cw-deliverable-01.md`）：對照 docs/decisions.md 檢查紅線、照抄、規格數字與跨車重複，列出修改建議 | Claude | CW 回稿（已收到） | 完成（見 commit；結果 `content/cw-review-01.md`） |
| T02 | CW 初稿定案後，把文案寫回 Figma p.03–13、p.25，並更新 `content/deck-v2-snapshot.md` | Claude | T01、T13、T14、T15 | 待辦 |
| T03 | 確認 DEVI+ 是否也有 USB-A 手機充電孔（目前預設兩台都有） | 使用者 | — | 待辦 |
| T04 | 確認 DEVA+ 彩色液晶儀表顯示哪些內容（spec1 沒寫） | 使用者 | — | 待辦 |
| T05 | 釐清 spec1 衝突：DEVA+ 最大載重（p15 寫 175 kg、p17 寫 TBC）；Taggie 前叉（剛性前叉 vs N/A） | 使用者 | — | 待辦 |
| T06 | Key features（p.07、10、13）細節確定後，通知 CW 寫 title 與 description | 使用者 | 規格 TBC 項目確認 | 待辦 |
| T07 | 提供 p.21 配件清單（名稱、料號、功能、規格）；決定 Taggie 是否有配件 | 使用者 | — | 待辦 |
| T08 | Espresso E+：補 Ease 300 最大扭力與日本版續航（p.26 placeholder）；換成日本版車圖 | 使用者 | — | 待辦 |
| T10 | 手動上傳到 Drive：spec1.pptx → `sources/`；VIDA、AnyTour AT／ATX launch book → `references/`（超過 connector 上限） | 使用者 | — | 完成（使用者 2026-12-04）|
| T12 | 把 Drive 根目錄的 `MMT MY28  Workbook Pagination Draft.pdf` 移進 `others/`（connector 無權移動非它建立的檔） | 使用者 | — | 完成（使用者 2026-12-04）|
| T11 | 確認 CW brief 正本是原版還是 v2（Drive 裡兩份都在）；確認後 Claude 更新 `content/cw-brief-snapshot.md` | 使用者 → Claude | — | 完成（正本 = 原版；快照已更新）|
| T13 | 看 `content/cw-review-01.md` 決定：tagline 要不要接受 CW 的「X. Y.」家族句型、DEVA+ 是否換掉 working tagline、型號寫 TAGGIE 還是 Taggie、拼法統一美式 | 使用者 | T01 | 待辦 |
| T14 | 確認 DEVA+／DEVI+ 的 P mode 實際功能（鎖油門還是駐車）；spec1 只寫「靜止 60 秒後」 | 使用者 | — | 待辦 |
| T15 | 回覆 CW：審稿意見（A1–A5、B 類）＋追問 p.09、p.12、p.25 頁面標題是同意草稿還是還沒寫 | 使用者 | T13 | 待辦 |
| T09 | DEVI+、Taggie 的 product tagline 定案（CW 推薦後由使用者決定），再寫回 Figma p.08、p.11 | 使用者 → Claude | CW 回稿 | 待辦 |

## 已知小問題（不影響 CW）

- p.12 Value 2 的 supporting features 仍寫 2.0" TFT display（使用者決定先不改）。
- p.14 DEVA+ / DEVI+ 共用一欄數值，DEVI+ 欄看起來是空的（使用者決定規格頁不動）。
- p.20 FTD 圖的量測基準（450 mm 起點、DEVA+ 212 mm）未經確認。
- p.25 車圖是台灣版（上管有杯架）。

## 交接紀錄

- 2026-12-04 Claude（雲端）：T01 完成，審稿結果在 `content/cw-review-01.md`。必改 5 項（tagline 句型、DEVI+ 用 sleek／stylish、p.04 positioning 被換成 tagline、P mode 描述可能不符規格）；新增 T13–T15 給使用者。T02 等這三項。
- 2026-12-04 Claude（公司 Windows）：CW 第一批 deliverable 上傳 Drive `Draft/`，轉錄為 `content/cw-deliverable-01.md`（含改動範圍表）。T01 可開始。
- 2026-12-04 Claude（公司 Windows）：使用者確認 CW brief 正本是原版（已寄給 CW）；重新匯出 `content/cw-brief-snapshot.md`，T11 完成。
- 2026-12-04 Claude（公司 Windows）：確認 Drive 檔案到位（spec1、VIDA、AnyTour AT／ATX、Pagination Draft 已歸位），T10、T12 完成。
- 2026-12-04 Claude（公司 Windows）：建立 Google Drive 結構（sources／references／outputs）並上傳素材；4 個大檔待使用者手動上傳（T10）；CW brief 有兩份待確認（T11）。
- 2026-12-04 Claude（公司 Windows）：建立 repo，放入規則、決策、正本索引與 Figma / Google Doc 文字快照。下一步等 CW 回稿（T01）。
