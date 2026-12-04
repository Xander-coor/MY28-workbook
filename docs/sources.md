# 資料在哪裡

repo 只放文字檔。設計稿、文件正本與原始檔在下列位置；沒有權限的 AI 請讀 `content/` 裡的快照，需要改正本時在 STATUS.md 開任務給有權限的人或 AI。

## 正本

| 內容 | 位置 | 誰能改 |
|---|---|---|
| 提案簡報（workbook 每頁版面與文字） | Figma file `7GTFCV1LaZyqvugTWBq1eG`，page `78:3`「Proposal deck v2 (Option A)」 https://www.figma.com/design/7GTFCV1LaZyqvugTWBq1eG | Claude（Figma MCP）或使用者 |
| 給 copywriter 的 brief | Google Doc https://docs.google.com/document/d/16oSucLotqvhUcP13xGeknLH905l26MpxSRexfa0guNc/edit （正本，即 2026-11-25 寄給 CW 的版本；Drive `Draft/` 裡的 v2 不是正本） | 使用者；Claude（Google Docs connector，只能在原文件上改） |
| 規格 | `MY28 Mobility Lineup workbook spec1.pptx`（Drive `sources/`）；DEVA+ / DEVI+ 文字轉錄在競品分析 repo `Xander-coor/mobility-competitor-analysis` 的 `sources/momentum/MY28-Mobility-Lineup-spec1.md` | 使用者 |

快照：`content/deck-v2-snapshot.md`（Figma 文字）、`content/cw-brief-snapshot.md`（Google Doc 文字）。

## Figma 檔其他頁面（舊版，非正本）

`33:248` Structure map、`0:1` Chapter wireframes、`23:242` Proposal deck（舊）、`106:377` Product Workbook。這些是早期版本，數字可能過時（60 km+、32 km/h），除非使用者要求，否則不改也不引用。

## Figma 重要節點（page 78:3）

| 頁 | node | 頁 | node |
|---|---|---|---|
| 03 Mobility | 92:2 | 14 Specs: power & range | 78:317 |
| 04 Lineup overview | 78:119 | 15 Specs: chassis & more | 84:197 |
| 05 DEVA+ key visual | 78:165 | 16 DEVA+/DEVI+ performance | 135:83 |
| 06 Why DEVA+ | 78:179 | 17 DEVA+/DEVI+ chassis | 135:197 |
| 07 DEVA+ key features | 84:2 | 18 Taggie performance | 135:320 |
| 08 DEVI+ key visual | 78:211 | 19 Taggie chassis | 135:429 |
| 09 Why DEVI+ | 78:226 | 20 Geometry & rider height | 78:386 |
| 10 DEVI+ key features | 84:59 | 21 Accessories | 78:408 |
| 11 Taggie key visual | 78:264 | 25 Espresso E+ | 98:2 |
| 12 Why Taggie | 78:279 | 26 Key components | 98:45 |
| 13 Taggie key features | 84:125 | 01 Contents | 78:22 |

Figma 編修注意：改文字前先載入字型；每次呼叫只切一次頁面；白底、紅色只做小重點。

## Google Drive「MY28 workbook」

https://drive.google.com/drive/folders/1cLBkhtOge40Ka0Qc00TdQgeAu4czlfCn
產出檔、大型文件、不必進 repo 的資料都放這裡。Claude 可用 Google Drive connector 讀寫（單檔上傳上限約 7 MB，更大的檔由使用者手動上傳）。

```
MY28 workbook/
├── Draft/        Google Doc 草稿
│   ├── MY28 Momentum Workbook – Copywriter Brief      CW brief（正本，已寄給 CW）
│   ├── MY28 Momentum Workbook – Copywriter Brief v2   使用者另存的 v2（非正本）
│   └── Copy of MY28 Momentum Workbook_JK copywriter.docx   CW 第一批 deliverable（2026-12-04；轉錄見 content/cw-deliverable-01.md）
├── others/       其他檔案
│   └── MMT MY28  Workbook Pagination Draft.pdf        提案簡報匯出 PDF（brief 裡引用的版本）
├── sources/      規格與素材
│   ├── MY28 Mobility Lineup workbook spec1.pptx    規格正本
│   ├── Deva.png、Devi.png                        FTD 幾何圖（p.20）
│   ├── DEVA.jpeg、Devi.jpg、Taggie (Scooter).png  車圖
│   ├── momentum-espresso-e-zh-tw-3968.pdf         Espresso E+ 台灣版規格表
│   ├── 會議資料20261112-V2.pptx                     Espresso E+ 日本版會議資料（含內部成本，僅供內部）
│   └── 20261111 GJ和GTS Espresso專案電控資料_建紅.pdf
├── references/   格式與文風參考
│   ├── MY26_workbook_0111.docx                    CW brief 格式範本（黃底 = CW 產出）
│   ├── VIDA_launch book_Jorge.pdf                 結構與文風參考（不可抄句）
│   ├── MY27_AnyTour_Range_Launch_book_AT_version_Low-rez_Feb11.pdf
│   ├── MY27_AnyTour_Range_Launch_book_ATX_version_Low-rez_Feb11.pdf
│   └── momentum_brand guideline_2.0.pdf           品牌規範
└── outputs/
    └── MY28_copywriter_brief (source).html        CW brief 原始 HTML（已被 Google Doc 取代，僅留存）
```

注意：使用者手動上傳的檔案，Claude 的 connector 只能讀、不能移動或刪除。

**永遠不上傳**：`(密)_CE產開月會_261111_Final.pdf`（機密，只限 p70、p73，不得轉述到 repo 或 Drive）。

## 參考

- `reference/tagline-wordbank.md`、`reference/tagline-vocabulary.md`：tagline 字庫。
