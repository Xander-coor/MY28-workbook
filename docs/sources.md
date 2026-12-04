# 資料在哪裡

repo 只放文字檔。設計稿、文件正本與原始檔在下列位置；沒有權限的 AI 請讀 `content/` 裡的快照，需要改正本時在 STATUS.md 開任務給有權限的人或 AI。

## 正本

| 內容 | 位置 | 誰能改 |
|---|---|---|
| 提案簡報（workbook 每頁版面與文字） | Figma file `7GTFCV1LaZyqvugTWBq1eG`，page `78:3`「Proposal deck v2 (Option A)」 https://www.figma.com/design/7GTFCV1LaZyqvugTWBq1eG | Claude（Figma MCP）或使用者 |
| 給 copywriter 的 brief | Google Doc https://docs.google.com/document/d/16oSucLotqvhUcP13xGeknLH905l26MpxSRexfa0guNc/edit | 使用者；Claude（Google Docs connector，只能在原文件上改） |
| 規格 | `MY28 Mobility Lineup workbook spec1.pptx`（使用者電腦，不進 repo）；DEVA+ / DEVI+ 文字轉錄在競品分析 repo `Xander-coor/mobility-competitor-analysis` 的 `sources/momentum/MY28-Mobility-Lineup-spec1.md` | 使用者 |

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

## 使用者電腦上的原始檔（不進 repo）

位於 `Desktop\Mobility\Workbook\`（公司 Windows）：

| 檔案 | 用途 |
|---|---|
| `workbook-draft\MY28 Mobility Lineup workbook spec1.pptx` | 規格正本 |
| `workbook-draft\Deva.png`、`Devi.png` | FTD 幾何圖（p.20） |
| `..\01_Naming\Image\DEVA.jpeg`、`Devi.jpg`、`Scooter.png` | 車圖（Scooter = Taggie） |
| `MY26_workbook_0111.docx` | CW brief 的格式範本（黃底 = CW 產出） |
| `VIDA_launch book_Jorge.pdf`、`MY27_AnyTour_*.pdf` | 結構與文風參考，不可抄句 |
| `momentum_brand guideline_2.0.pdf` | 品牌規範 |
| `Expresso\會議資料20261112-V2.pptx`、`momentum-espresso-e-zh-tw-3968.pdf` | Espresso E+ 日本版資料（整理後見 `content/espresso-e-japan-info.md`） |
| `(密)_CE產開月會_261111_Final.pdf` | **機密**，只限 p70、p73，不得上傳、不得轉述到 repo |

## 參考

- `reference/tagline-wordbank.md`、`reference/tagline-vocabulary.md`：tagline 字庫。
