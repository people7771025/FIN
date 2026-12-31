# 台股美股財報自學系統（FIN）

一份**離線可開、零 build step**的財報判讀自學手冊（`index.html`＋兩個小型 v2 疊加檔），覆蓋台股與美股、橫跨不同產業與個股。
目標：把「看財報時該關注哪些數據、以及這些數據的**變化**代表什麼」講清楚，從三大報表一路帶到產業差異與個股實戰。

> 結構與互動引擎沿用姊妹專案 [OPT](https://github.com/people7771025/OPT)（美股期權＋台股期貨自學系統）。

## 線上版

🔗 **<https://people7771025.github.io/FIN/>**（GitHub Pages；首次部署需幾分鐘生效）

## 怎麼用

### 線上閱讀
直接打開 Pages 連結即可。

### 離線閱讀
1. 下載 `index.html`、`v2.css`、`v2.js` 三個檔案，放在同一個資料夾
   （只下載 `index.html` 也能讀，但會少掉 v2 閱讀排版與「每段練習／間隔複習」）
2. 雙擊 `index.html` 用瀏覽器開啟
3. 進度、書籤、錯題、練習紀錄與設定自動保存在瀏覽器 localStorage（前綴 `fin/`）

### 學習路徑（依需求選一條）

| 路徑 | 適合誰 | 時長 | 內容 |
|---|---|---|---|
| **快速看懂** | 想看懂一張財報不踩雷 | 4–6h | Part Ⅰ + Part Ⅲ + 決策 checklist |
| **存股 / 價值** | 長期持有想體檢公司 | ~15h | + Part Ⅱ 比率 + Part Ⅴ 對應產業 + 案例 |
| **完整路徑** | 系統性學財報分析 | ~40h | 全章 + 全案例 + Quiz |

## 內容範圍

> v2 版（由淺入深重排）側欄為 **6 個 Part、36 章**：ch1–ch32 ＋ 擴充章 fin-x1～fin-x3 ＋ 個股實戰案例庫，章號維持原編號，每段附練習並自動穿插間隔複習。以下依主題列出內容涵蓋範圍（Ⅰ～Ⅷ 為主題分組，不是側欄的 Part 編號）。

- **Part Ⅰ 財報基礎**：三大報表（損益表 / 資產負債表 / 現金流量表）+ 三表串聯；台股 MOPS、美股 SEC EDGAR 從哪抓
- **Part Ⅱ 關鍵財務比率**：獲利能力 / 成長性 / 安全性 / 經營效率 / 評價（P/E·P/B·PEG·殖利率）
- **Part Ⅲ 看「變化」的訊號** ⭐：趨勢判讀、毛利率與成本變化、存貨/應收暴增警訊、現金流 vs 淨利（盈餘品質）、一次性 vs 經常性、財報地雷
- **Part Ⅳ 台股 vs 美股**：月營收 / 法說會 / IFRS vs 10-K · 10-Q · 8-K / GAAP·Non-GAAP / guidance
- **Part Ⅴ 不同產業重點**：半導體 / 金融 / 零售消費 / 製造傳產 / 軟體 SaaS / 生技 / 景氣循環
- **Part Ⅵ 個股實戰案例**：台積電、鴻海、金融股、AAPL、NVDA、SaaS、地雷案例
- **Part Ⅶ 決策框架**：看財報 SOP、不同投資風格視角、財報＋估值結合
- **擴充章**：fin-x1 法說會／指引／市場共識／PEAD、fin-x2 半導體與記憶體週期 KPI、fin-x3 DCF 與反向 DCF
- **Part Ⅷ 從框架到實戰** 🎯：完整端到端走查一家公司（六步 SOP 跑完）、地雷反例排雷、估值落地（DCF／PEG／本益比區間／殖利率法算出一個數）、去哪抓與怎麼讀真實財報（MOPS／SEC EDGAR 操作、中英科目對照、同業與多期資料工序）

## 互動元件

- **DuPontDecomposer** — ROE 杜邦拆解（淨利率 × 週轉 × 權益乘數）
- **RatioCalculator** — 輸入財報數字即時算各項比率
- **MarginWaterfall** — 營收 → 各層獲利瀑布圖
- **TrendVisualizer** — 多季數據趨勢（毛利率 / 營收 YoY）
- **EarningsQuality** — 盈餘品質檢查（營業現金流 vs 淨利背離）
- **PEBands** — 本益比河流圖
- **DividendSimulator** — 殖利率 / 填息試算
- **IndustryMetricPicker** — 選產業 → 顯示該盯的指標
- **RedFlagScanner** — 財報地雷訊號 checklist
- **CompanyCompare** — 兩家公司比一比
- **看財報工作底稿（Worksheet）** — 六步體檢可填、可標紅旗、自動存、即時自我檢核、可匯出文字
- **Quiz + 錯題重練** — 12 組章末測驗；答錯題自動收入進度頁，答對或標為已掌握後移出
- **段落練習 + 間隔複習（v2）** — 每段內嵌選擇題（219 題），答過的題依 Leitner 間隔（1/3/7/14/30/60 天）排程，到期題在讀到後面段落時自動穿插
- **LLM 助教** — 自帶 Gemini key，會自動帶入當前章節作為 context

## ⚠️ 重要聲明

- 本系統純為**學習用途**，不構成任何投資建議
- 財報數字、會計準則、申報時程會隨主管機關規定變動，實際以 MOPS / SEC 公告為準
- 範例中的公司財務數字多為示意，幫助理解概念，不代表任何時點的真實申報數據；引用真實公司僅作教學案例

## 開發

純靜態網頁，沒有 build、沒有套件依賴；push 到 `main` 由 GitHub Pages 直接發布。

| 檔案 | 用途 |
|---|---|
| `index.html` | 全部內容、設計系統 CSS、互動元件與引擎 JS（主檔） |
| `v2.css` / `v2.js` | learn-v2 疊加層：閱讀排版、每段練習與間隔複習、手機圖釘 |
| `WIP.md` | 現在狀態與下一步（接力棒） |
| `HANDOFF.md` | 章節對照、CSS／元件規範、localStorage keys、歷次補強紀錄 |
| [`docs/development.md`](docs/development.md) | 開發指南：怎麼加章節／元件／練習題、驗證與發布 |

## 開發者：自動化檢查

測試只用 Node 內建模組（`node:test`／`node:assert`／`node:vm`／`node:fs`），不需要 `npm install`，也沒有 build step。需要 Node 18 以上（建議 22）：

```bash
node --test tests/
```

| 檔案 | 保護的行為 |
|---|---|
| `tests/load-script.test.mjs` | 從 `index.html` 抽出主 `<script>`、在 `node:vm` 沙箱載入；所有 script 語法正確；載入不發網路請求 |
| `tests/ratios.test.mjs` | RatioCalculator 八項比率、杜邦三因子＝ROE、瀑布圖、PE 河流圖、盈餘品質的手算答案與邊界 |
| `tests/dividend.test.mjs` | DividendSimulator 殖利率、發放率、填息、除息參考價與邊界 |
| `tests/format-chart.test.mjs` | `fmt`／`pctf`／`scaleY`／`linePath`／`svgChart` 的格式與 SVG 輸出 |
| `tests/content.test.mjs` | 錨點、Quiz 資料、標籤閉合、章數／元件數宣稱、外部請求白名單 |
| `tests/navigation.test.mjs` | 點 `#chN` 章節連結會捲到對應章節 |
| `tests/examples.test.mjs` | 各章財報範例的算式與表格重算 |
| `tests/storage-llm.test.mjs` | 錯題重練資料格式與 localStorage key 名稱；LLM 助教請求組裝與錯誤處理（`fetch` 為假物件，使用假 key） |
| `tests/pure-helpers.test.mjs` | 學習計畫、公司比較、工作底稿檢核、AI 回覆轉 HTML 等純函式 |
| `tests/v2.test.mjs` | `v2.js` 段落練習與間隔複習 |

- `tests/helpers/load-script.mjs`：沙箱載入工具。內含最小 DOM／localStorage 假物件；`fetch` 一律 stub，呼叫就丟錯。
- `tests/AUDIT-2026-11.md`：2026-11 全站財報範例重算稽核報告。
- 目前沒有標為 `todo` 的測試；日後若有尚未修正的疑似問題，可用 `test.todo` 記錄，不會讓整體失敗。

## License

MIT
