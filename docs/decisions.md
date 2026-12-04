# 已定案的決策與寫作規則

使用者（產品行銷）一路 review 後定下的規則。接手的 AI 一律照這份做；要推翻任何一條，先問使用者。最新的放最上面的小節，舊決策已被取代的不再列出。

## 1. 交付物與分工

- **交付物**：workbook 的「提案簡報」（Figma page `78:3`，16:9，一頁對應 workbook 一頁），不是正式 workbook。正式 workbook 由設計師依此製作。
- **簡報版面**：全白底、無深色元素，對齊 Momentum 品牌規範（紅 #CE0E2D、深 #1D252C、灰 #F2F3F4 / #D9DCDF / #8A9096；Poppins + Noto Sans）。缺資料、圖片、文字一律用 placeholder。畫布上一欄 4 頁，往右排下一欄，不要排成一長列。
- **語言**：Figma 檔全部用型錄慣用英文（2026-11-24 起）。和使用者溝通用繁體中文。
- **我們的角色**：定義角度、結構與規則；正式文案由 copywriter（CW）寫。草稿只用來示範角度。
- **CW 範圍**：只有簡報 p.03–13 與 p.25。規格與尺寸頁（14–20）不動、21 配件暫不處理、其他頁不需要 CW。
- **給 CW 的說明只寫在 Google Doc**，不放進 Figma（使用者刪過放在 Figma 的 CW 註記）。
- **改 Google Doc 一律在使用者正在編輯的那份上直接改**（Docs API batchUpdate），不重新產生新檔。

## 2. 內容紅線

- 不寫價格、NIBT、GTS 售價、成本、毛利等內部數字；規格與性能數據照 spec1 寫。
- 「功能俱備，可開通」是內部溝通用語，不得出現在任何對外文件。
- 三台 Mobility 車都**不能載人**（含小孩）；不寫雙載、不把後座腳踏當賣點。
- 標 TBC 的項目不寫成賣點。
- 不抄過去 workbook / launch book（VIDA、AnyTour 等）的句子，只能參考結構與文風。
- 機密來源（`(密)_CE產開月會_261111_Final.pdf`）不進 repo、不傳到任何外部服務。

## 3. 規格來源

- 唯一正本：`MY28 Mobility Lineup workbook spec1.pptx`（取代 spec.pptx）。DEVA+ / DEVI+：25 km/h、500 W rear hub、48V 24Ah lithium、約 50 km、充電約 4–5 h、55 kg（含電池，DEVA+）、總載重 175 kg（含車重）。Taggie：Mg-Al alloy frame、無避震、1120 × 500 × 1190 mm、折疊長 1,120 mm、目標 12 kg、30 km+（15 km/h 定速）。
- 舊數字 60 km+、32 km/h、LiFePO4、direct-drive 已作廢。
- spec1 的 DEVA+ / DEVI+ 規格表是兩車共用；USB-A 手機充電孔（20 W）**先預設兩台都有**。
- 電池：三台 Mobility 都是 lithium，不是半固態；半固態只有 Espresso E+（629 Wh）。
- Taggie 煞車是前鼓煞、後 TBC，沒有油壓碟煞（油壓碟煞是 Espresso E+）。
- 幾何數字來自 FTD 圖（Deva.png / Devi.png）。

## 4. 各車定位與用詞（簡報 p.04）

| | Positioning | Design highlights |
|---|---|---|
| DEVA+ | Your go-to wheels, styled your way. | 2 colors; rugged multi-function frame, upright riding posture, extended seat, comfort geometry, twist throttle for no-sweat rides, approx. 50 km range |
| DEVI+ | Chic, refined city glider. | Sleek finish and frame styling, wide easy-access footboard with room for life's little extras, twist throttle for effortless riding, approx. 50 km range |
| Taggie | New kind of ride. Sit or stand, made for your last-mile trips. | Lightweight Mg-Al alloy frame, two-step folding stem, sit-or-stand riding, LED headlight with turn signals and brake light, 262 / 572 W hub motor, 30 km+ range |

- Positioning 講「這台車是什麼角色」，**不是外觀形容詞**（Cool & Trendy、Fashion & Stylish 這類不當 positioning）。不加類別標籤（不寫 Micro e-two-wheeler、Last-mile vehicle）、句首不加 "A"。
- DEVA+ 不用 shuttle；DEVA+ 已用 styled，DEVI+ 不再用 stylish。
- Design highlights 先講**機構與騎乘**；display 不是重點；不寫 customizable（車架是 multi-function，不是可客製）。
- Target riders 欄位已刪除。

## 5. Tagline

- 形式：一句順口、3–5 字的完整句，像 VIDA 的 "Fuel your freedom"；不要短句堆疊、不要陳腔濫調、不要直接用 sleek / tech / show 這類字。台灣角度：convenience + worry-free；喜歡帶態度、Gen Z 口語、諧音。
- DEVA+：working tagline **Style your rides smart**；候選見 deck p.05。
- DEVI+、Taggie：未定，CW 從候選推薦或另提。DEVI+ 方向 chic / refined / light，曾保留 Ride high、Fly solo、Shine bright。
- 候選只是候選，請 CW 推薦或提新的。

## 6. Why 頁（p.06 / 09 / 12）與 Key features 頁（p.07 / 10 / 13）

- Why 頁：開場標題＋短 overview＋三個 value；每個 value 是 40–60 字的**情境**敘述，用情境帶出功能，不是功能清單。文風參考 AnyTour launch book。
- 三台車共用功能時，**句子不能互相照抄**，各用各的說法與語氣（DEVA+ 潮、有個性；DEVI+ 精緻、輕盈；Taggie 新、小巧、坐站兩用）。
- 縮寫寫法：全名加括號，例如 Hill descent control (HDC)、Hill hold control (HHC)。Glossary 欄已刪。
- Key features 分組名稱：DEVA+ = Versatile function / Smart convenience / Efficient performance；DEVI+ = Elegant style / Effortless control / Power with poise；Taggie = Fold & go / Smart power / Seen & secure。
- **Key features 目前 on hold**：細節多為 TBC，CW 暫不寫 title 與 description。
- p.07、p.10 的 Image placeholder 保留；Why 頁不放圖片 placeholder。

## 7. Espresso E+（日本版，p.25）

- "1 + 1 > 2" 的意思：從一般自行車到 e-bike、再到這次升級，每一步加起來都大於總和。頁面標題請 CW 照這個感覺提案（目前標題 "Espresso E+ Japan specs" 待換）。
- 對同級競品最大的差異點：同價位唯一「油壓碟煞＋外變 7 速」。
- 日本版：無油門、顯示器只顯示電量不顯示車速、取消上管杯架。

## 8. 工作方式

- 一頁一頁 review 完再動手；Figma 修改盡量集中成一次。
- 不重複提已經提過的待辦，除非有衝突或缺漏；使用者說「下一頁」就照已同意的內容改完往下走。
- 使用者說刪除就直接刪，不留刪除線或理由。
- 使用者要「純文字」時不用表格與項目符號。
