# 📊 股票模型參考價 & 分析師預估價即時雷達 (Stock Valuation Radar)

[![GitHub Pages Deployment](https://img.shields.io/badge/線上_Live_Demo-GitHub_Pages-10b981?style=for-the-badge&logo=github)](https://zhijaysun0915.github.io/investing-valuation-radar/)
[![Version](https://img.shields.io/badge/版本-v2.15.0-8b5cf6?style=for-the-badge&logo=git)](https://github.com/zhijaysun0915/investing-valuation-radar/releases)
[![Issues](https://img.shields.io/badge/Issue_反饋-GitHub_Issues-f59e0b?style=for-the-badge&logo=github)](https://github.com/zhijaysun0915/investing-valuation-radar/issues)
[![Releases](https://img.shields.io/badge/Releases-GitHub_Releases-8b5cf6?style=for-the-badge&logo=github)](https://github.com/zhijaysun0915/investing-valuation-radar/releases)
[![GitHub Repository](https://img.shields.io/badge/GitHub_Repo-zhijaysun0915%2Finvesting--valuation--radar-181717?style=for-the-badge&logo=github)](https://github.com/zhijaysun0915/investing-valuation-radar)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

專為台股（TWSE / TPEX）與美股（NASDAQ / NYSE）研究設計的 **機構＋學術 6 模型參考價（含世界公認黃金標準 2-Stage FCFF/WACC DCF）與外資分析師共識預估價 (Analyst Price Target) 即時查詢雷達**。

使用者只需在左側輸入股票代碼，右側即刻並列展示**最新成交價、6 模型 Football Field 參考價（首推機構黃金標準 FCFF/WACC DCF ＋ 5 套期刊子模型拆解與 WACC/rₑ 折現率）、會計品質評分、外資分析師 12 個月平均目標價、預估高低區間、買進／賣出評級分布與每日自動更新的各大投行券商評級明細**。

---

## 🚀 立即線上使用 (Live App)

👉 **線上免安裝直接看**：[https://zhijaysun0915.github.io/investing-valuation-radar/](https://zhijaysun0915.github.io/investing-valuation-radar/)

---

## 📸 介面與功能展示

```
+----------------------------------------------------------------------------------------------------+
|  [輸入代碼 2330 / 2327 / NVDA]  |  [右側雙核心看板]                                                |
|  - 批次輸入代碼                |  +------------------------------+  +-----------------------------+ |
|  - 熱門標的一鍵快選            |  | 💎 機構＋學術 6 模型參考價   |  | 🎯 分析師 12M 預估目標價    | |
|  - 已追蹤清單與 localStorage   |  | FCFF/WACC DCF + 5 期刊模型   |  | 外資共識目標價與評級分布    | |
|                                |  +------------------------------+  +-----------------------------+ |
|                                |  - 股價位階尺規 (現價 vs 模型參考價 vs 目標價)                    |
|                                |  - 外資機構明細表 (每日自動更新＋即時重算潛在空間 ⚡)              |
+----------------------------------------------------------------------------------------------------+
```

---

## 🌟 核心特色

1. **左輸右顯即時聯動（Split-Pane Dashboard）**
   - **左側輸入與管理**：輸入單一或多筆代碼（支援逗號、空白或換行分隔），提供台股/美股代碼自動識別、熱門股晶片快選與本地查詢歷史清單。
   - **右側重點估值看板**：並排呈現「機構＋學術 6 模型參考價（含 🏆 FCFF/WACC DCF、5 大期刊子模型細項與 Piotroski/Sloan 品質評分）」與「外資分析師 12 個月共識預估價」，快速對比折溢價幅度。

2. **零後端依賴的雙引擎架構（免 API Key 即開即用）**
   - **引擎 A：每日自動化公開財報管線 ＋ 外資明細自動同步 ＋ 即時連線解析**：
     - 透過 GitHub Actions 每日抓取台灣證交所／櫃買中心官方本益比、股價淨值比與 Yahoo Finance 公開財報，執行 **6 套機構與同儕審查學術估值模型**（🏆 2-Stage FCFF/WACC Enterprise-Value DCF〔CFA Institute / McKinsey / Damodaran 黃金標準〕、Ohlson-DHS 剩餘收益、Ohlson-Juettner 再投資盈餘、Liu-Nissim-Thomas 細分產業調和本益比、Bhojraj-Lee 基本面迴歸、Lie-Lie 產業 EV/EBITDA），金融股自動切換為剩餘收益主導，並附可重現的 2023–2026 樣本外回測腳本 `scripts/backtest_valuation.py`。
     - 透過 `scripts/update_analyst_ratings.py` 每日自動同步外資與券商最新目標價明細（`data/analyst_ratings.json`），介面依盤中即時股價動態重算 `潛在空間 ⚡`，並支援單股一鍵「🔄 更新外資明細」。
   - **引擎 B：選填 Gemini AI + Google Search Grounding**：
     - 使用者可選擇填入個人的 Gemini API Key（僅留存於瀏覽器 localStorage，絕不上傳）。
     - 透過 Google Search 檢索最新公開財報摘要與法人研究參考區間作為輔助補充。

3. **⚡ 瀏覽器直連盤中即時報價引擎 ＋ 漲跌停支援 ＋ 離線備援**
   - **主引擎（瀏覽器直連，免 API Key）**：
     - 開啟網頁、點擊「🔄 同步最新盤中價」、切回分頁或開啟「⏱️ 自動輪詢（每 30 秒）」時，瀏覽器直接批次連線公開即時行情介面（支援 CORS，約 0.4 秒同步 125+ 檔台股／美股／港股），不再受限於 GitHub Actions 排程延遲。
     - 完整支援台股**漲停 (`▲ 漲停`)／跌停 (`▼ 跌停`)**鎖死狀態與即時動態重算五大區間報酬、模型折價空間、外資目標空間與總市值。
   - **備援與市值基準（GitHub Actions `data/quotes.json`）**：
     - 透過 `.github/workflows/update-quotes.yml` 與 `scripts/fetch_tw_quotes.py`（已修復 TWSE MIS 漲跌停市價單 `0.0000` 解析漏洞並內建自動備援）維護發行股數、市值百大排名與日股報價；若直連暫時受阻則自動降級並以琥珀色誠實標示備援時間。

4. **📊 個股擴充欄位：即時股價與 5 大區間表現 (近1日、近1週、近1月、近1季、近1年)**
   - **橫向比較表一鍵擴充**：點擊「📊 擴充表現欄位」即可於總覽表展開 1D / 1W / 1M / 1Q / 1Y 報酬率欄位，支援點擊表頭排序。
   - **獨立折疊明細卡**：每檔股票皆可單獨點擊展開，即時查看盤中振幅、昨收價、52週位階與各週期漲跌幅標籤（遵循台股標準：▲ 紅漲 ▼ 綠跌）。
   - **右側詳細檢視全面整合**：在 Split View 中提供專屬「即時盤況與多週期個股表現」儀表板區塊。
   - **自訂校準支援**：手動校準彈窗內建五大週期報酬率輸入欄位，方便隨時微調與自訂。

4. **🌐 GitHub Issue 與 Release 深度社群整合**
   - **GitHub Releases**：版本歷程、功能變更與發行標記全面公開於 [GitHub Releases](https://github.com/zhijaysun0915/investing-valuation-radar/releases)。
   - **GitHub Issues 反饋中心**：提供標準化 Issue 範本，使用者可前往 [GitHub Issues](https://github.com/zhijaysun0915/investing-valuation-radar/issues) 提交估值校準建議、Bug 回報與新功能提案。

5. **四大檢視視角切換（含 Top 100 雙向排行榜與分頁）**
   - **🏆 估值潛力 Top 100 榜單 (Leaderboard with Pagination)**：
     - **💎 公允價值折價榜 Top 100**：按 `(公允價 - 現價) / 現價` 排序，發掘潛在折價空間最大的價值型標的。
     - **🎯 分析師目標價看漲榜 Top 100**：按 `(分析師共識目標價 - 現價) / 現價` 排序，掌握法人外資看漲潛力最高的成長型標的。
     - **🌐 社群查過標的池 (Crowdsourced Pool)**：使用者每次查詢的新股票均自動併入標的庫，支援熱度統計、一鍵加入雷達與 JSON 格式匯出/匯入。
     - **完整分頁控制 (Pagination)**：支援自選每頁 20 / 50 / 100 筆顯示、上一頁 / 下一頁與數字頁碼切換。
   - **左右即時查詢台 (Split View)**：專注單一股票的深入估值、估值尺規與外資評級明細。
   - **多股雷達卡片牆 (Cards Grid)**：快速瀏覽所有自選股的公允價與目標價雷達卡片。
   - **總覽比較表 (Table View)**：密集表格排版，支援按代碼、股價、公允價空間、分析師目標價、P/E、P/B 進行升降序排序。

4. **資料匯出與自訂校準**
   - 一鍵匯出包含所有指標的繁體中文 CSV 報表。
   - 支援「社群標的池 JSON 匯出與匯入」，跨裝置分享與備份被查詢過的股票庫。
   - 支援「手動校準」彈窗，可微調各股的公允價格、估值區間或筆記，資料自動儲存於瀏覽器 `localStorage`。

---

## 🛠️ 技術架構與本地開發指南 (Developer Setup)

本專案採用 **純前端單檔架構（Zero-dependency Single Page Application）**，開發與維護極為輕量，任何開發者只要 `git clone` 即可在本地進行修改與二次開發。

### 1. 複製專案 (Clone Repository)

```bash
git clone https://github.com/zhijaysun0915/investing-valuation-radar.git
cd investing-valuation-radar
```

### 2. 專案目錄結構

```text
investing-valuation-radar/
├── index.html                  # 核心單檔應用程式（UI、瀏覽器直連即時報價、6 模型呈現與 Issue/Release 彈窗）
├── README.md                   # 專案詳細說明、架構手冊、Issue 歷史、驗證記錄與免責聲明
├── CHANGELOG.md                # 完整版本演進日誌 (v2.1.0 ~ v2.15.0)
├── data/
│   ├── quotes.json             # 盤中/收盤報價備援與發行股數/市值基準 (127 檔)
│   ├── fundamentals.json       # 每日自動更新財報、6 模型估值、WACC 與 5 大區間報酬 (127 檔)
│   └── analyst_ratings.json    # 每日自動更新外資與券商投行目標價明細
├── scripts/
│   ├── fetch_tw_quotes.py      # 證交所/櫃買中心 MIS 盤中即時報價與市值抓取腳本
│   ├── update_fundamentals.py  # 機構+學術 6 模型估值與真實 K 線報酬運算管線
│   ├── update_analyst_ratings.py # 外資投行目標價明細同步腳本
│   └── backtest_valuation.py   # 2023–2026 零前視偏誤樣本外回測腳本
└── .github/
    ├── ISSUE_TEMPLATE/         # 標準化 Issue 回報範本
    └── workflows/              # GitHub Actions 自動化排程 (盤中報價 & 每日基本面/外資明細)
```

### 3. 本地啟動預覽 (Local Development)

無需安裝複雜的 Node.js 構建套件，使用任何靜態 HTTP 伺服器即可啟動：

```bash
# 方法 1: 使用 Python 3
python3 -m http.server 8080

# 方法 2: 使用 Node.js 的 npx serve
npx serve .

# 方法 3: 直接用瀏覽器開啟 index.html
open index.html
```

瀏覽器打開 `http://localhost:8080` 即可預覽。

---

## 🧩 核心邏輯與擴充開發指南 (How It Works)

想要接手或擴充功能的開發者，主要程式邏輯皆集中於 [index.html](file:///Users/jaysun/Downloads/investing-valuation-radar/index.html) 的 `<script>` 區塊：

### 1. 股票代碼映射與核心標的池 (`KNOWN_SLUGS` / `TAIWAN_CORE_UNIVERSE`)
- 用於台股與全球指標股代碼與 URL slug（例如 `2330` ➔ `taiwan-semicon`、`2327` ➔ `yageo-corp`、`NVDA` ➔ `nvidia-corp`）的快速對應，並於開啟網頁時自動同步每日最新 `data/fundamentals.json` 與盤中即時 `data/quotes.json`。
- **擴充方式**：若要預設支援新的熱門股票，可在此字典新增對應的 `slug`、`name` 與 `market`。

### 2. 全球市場識別與候選股防撞評分演算法 (`resolveInvestingSlug` & `parseSearchQueryItems`)
- **跨國代碼防撞問題**：例如輸入 `3374` 可能同時命中台灣櫃買「精材 (3374)」與日本東京「Naigai Tec Corp (3374)」；輸入 `6488` 可能命中台灣櫃買「環球晶 (6488)」與日本東京「Yoshitake Inc (6488)」。
- **解決方案**：
  1. **輸入智慧剖析 (`parseSearchQueryItems`)**：支援 `3374 精材`、`6488 環球晶`（代碼+名稱提示）、純中文名稱（`精材`）、純代碼（`2330`）或多筆批次輸入。
  2. **交易所標籤識別**：自公開搜尋結果中精準識別 `TWSE / TPEX / TSE (東京) / NASDAQ / NYSE / HKEX`。
  3. **動態加權計分機制 (`scoreCandidate`)**：
     - 代碼完全相符：+100 分
     - 中文名稱/關鍵字相符：+150 分
     - 目標市場偏好（台股/美股/日股/港股）：+120 分
     - 四碼純數字啟發式優先權（自動模式下台股 +45 分，美股英文字母代碼 +45 分）
     - 保證在任何搜尋情境下均能精確匹配到使用者所指的目標標的。

### 3. 即時爬蟲與資料解析器 (`parseInvestingMarkdown`)
- 核心正則表達式解析器，從公開網頁 Markdown 文本擷取：
  - `成交價`、`昨收`、`當日高低`、`52週高低`
  - `12個月平均目標價`、`預估最高/最低價`、`分析師評級人數`
  - `分析師評級歷史明細表`（包含投行券商名稱、目標價、評級日期）
  - `同業市盈率 (P/E)`、`市帳率 (P/B)`

### 4. 機構＋學術 6 模型參考價推算邏輯 (`scripts/update_fundamentals.py`)
- 透過每日自動化管線由公開財報計算（完全不使用該股現價、分析師目標價或寫死快照）：
  0. **M0 🏆 2-Stage FCFF / WACC 企業自由現金流折現模型** — *CFA Institute* / *McKinsey《Valuation》第 7 版* / *Damodaran (NYU Stern)* 機構黃金標準
  1. **M1 剩餘收益模型 (RIM)** — *Ohlson (1995 CAR)* / *Dechow, Hutton & Sloan (1999 JAE, ω=0.62)* / *Gebhardt, Lee & Swaminathan (2001 JAR)*（並依 *Penman (2013)* 自動排除研發費用化輕資產高 ROE 企業帳面扭曲）
  2. **M2 再投資一致盈餘折現 (OJ-DCF)** — *Ohlson & Juettner-Nauroth (2005 RAST)* / *Fuller & Hsia (1984 FAJ)* / *Damodaran (2012)*
  3. **M3 細分產業調和本益比 (Sub-Industry Harmonic P/E)** — *Liu, Nissim & Thomas (2002 JAR)*（Leave-One-Out + *Easton (2004)* 相對成長調整）
  4. **M4 基本面合理倍數迴歸 (Warranted Multiples)** — *Bhojraj & Lee (2002 JAR)* / *Wilcox (1984 FAJ)*（Leave-One-Out 標準化 Ridge）
  5. **M5 細分產業調和 EV/EBITDA** — *Lie & Lie (2002 FAJ)*（非金融業適用，前瞻縮放 EBITDA）
- 附帶 *Vasicek (1973)* 貝他收斂、*Piotroski (2000 JAR)* / *Sloan (1996 TAR)* / *Novy-Marx (2013 JFE)* 5 分制會計品質評分、*Damodaran (2012 Ch.22)* 景氣循環常態化，以及可重現之 2023–2026 樣本外回測腳本 `scripts/backtest_valuation.py`。

### 5. JavaScript 語法檢驗指令
在提交或發布修改前，可執行以下指令進行語法安全檢查：

```bash
node -e '
const fs = require("fs");
const html = fs.readFileSync("index.html", "utf8");
const scriptMatches = [...html.matchAll(/<script[\s\S]*?>([\s\S]*?)<\/script>/gi)];
for (let i = 0; i < scriptMatches.length; i++) {
  if (scriptMatches[i][1].trim()) new Function(scriptMatches[i][1]);
}
console.log("語法檢驗通過，共檢查了", scriptMatches.length, "個腳本區塊");
'
```

---

## 📋 Issue 歷史與修復記錄 (Issue History)

完整記錄亦同步內嵌於網頁端右上角「Issue 記錄」彈窗與 [GitHub Issues](https://github.com/zhijaysun0915/investing-valuation-radar/issues)：

| 編號 | 狀態 | 版本 | 問題摘要與修復成果 | 日期 |
| :--- | :---: | :---: | :--- | :---: |
| **Issue #8** | ✅ 已解決 | `v2.14.0`–`v2.15.0` | **輕資產高成長股低估與外資明細靜態化**：導入 2-Stage FCFF/WACC DCF 升級為 6 模型引擎，採 Vasicek Beta 收斂與 Penman 研發調整，並新增每日自動同步 `data/analyst_ratings.json`。 | 2026-11-24 |
| **Issue #7** | ✅ 已解決 | `v2.13.0` | **盤中排程延遲與漲跌停 `0.0000` 鎖死解析漏洞**：升級瀏覽器直連秒級即時報價引擎（0.4s 更新 125+ 檔），修復 TWSE MIS 漲跌停 `z="-"` 市價單解析並顯示漲跌停徽章。 | 2026-11-24 |
| **Issue #6** | ✅ 已解決 | `v2.11.0`–`v2.12.0` | **移除硬編碼快照與合成區間報酬**：建置每日自動基本面管線 `data/fundamentals.json`（127/127 真實 Yahoo K 線 5 區間報酬），移除 `LIVE_QUOTES_20261109` 覆蓋並導入 2023–2026 實證回測。 | 2026-11-23 |
| **Issue #5** | ✅ 已解決 | `v2.10.1` | **2603 長榮 / 6669 緯穎 404 與 3189 景碩週期脫節**：校正 URL slug、實作 `localStorage` 自我修復水合機制、修正分頁批次加入雷達連動與新增頂部延遲警示標語。 | 2026-11-19 |
| **Issue #4** | ✅ 已解決 | `v2.10.0` | **市值前 50/100 榜單僅出現 10/45 筆異常**：排查確認係 `.filter(activeUpside > 0)` 過濾掉上漲後的公允/溢價股所致；移除硬性過濾並新增「全部標的 vs 僅看折價股」快捷切換開關。 | 2026-11-09 |
| **Issue #3** | ✅ 已解決 | `v2.6.0`–`v2.7.0` | **瑞儀、裕隆、中磊股價偏低與無市值分頁**：介接證交所／櫃買中心 MIS 即時報價與官方普通股本（`t187ap03_L`），新增臺灣 50 與市值前 100 大專屬榜單。 | 2026-11-09 |
| **Issue #2** | ✅ 已解決 | `v2.3.0` | **2301 光寶科無法新增、新增倒序與搜尋框遺失**：將搜尋框抽離為頂部常駐組件、修正批次加入排序並補齊 `lite-on-tech` slug。 | 2026-11-08 |
| **Issue #1** | ✅ 已解決 | `v2.2.0` | **3374 精材、6488 環球晶誤配日股公司**：實作 `scoreCandidate` 多層級加權評分演算法，優先命中台灣櫃買（TPEX）與中文名稱，實現 100% 精準鎖定。 | 2026-11-08 |

---

## ✅ 驗證記錄與實證指標 (Verification Records)

以下為最近一次開發狀態（`v2.15.0`，驗證時間：`2026-12-02`）之自動化與實證驗證記錄：

1. **前端 JavaScript 語法與結構驗證（Passed）**
   - 執行 `node` `new Function(...)` 檢查 `index.html` 內嵌腳本：2 個 inline `<script>` 區塊全部通過，無任何語法錯誤。
   - 頂部導航列與頁腳版本標籤同步為 `v2.15.0`，Issue Tracker 彈窗同步收錄 `8 已解決` 完整記錄。
2. **自動化資料管線完整性驗證（Passed）**
   - `data/quotes.json`：**127 / 127 檔**（最新自動排程時間：`2026-12-02 06:55:04`）。
   - `data/fundamentals.json`：**127 / 127 檔**完整涵蓋模型參考價與 4 週期（1W/1M/1Q/1Y）真實 K 線報酬（`fcffDcf` 適用非金融標的 97 檔、`analystTarget` 共識目標價 115 檔，更新時間：`2026-12-01 19:05:17`）。
   - `data/analyst_ratings.json`：**39 檔**外資與券商機構目標價明細（更新時間：`2026-12-01 19:07:13`）。
   - 指標股抽樣檢查（`2026-12-02`）：
     - `2330 台積電`：現價 `2,280.0`｜6 模型參考價 `3,152.42`（FCFF/WACC `3,108.17`｜WACC `8.47%`）｜分析師目標價 `3,417.0`
     - `2317 鴻海`：現價 `226.5`｜6 模型參考價 `363.33`（FCFF/WACC `554.95`｜WACC `8.40%`）｜分析師目標價 `340.9`
     - `2454 聯發科`：現價 `4,160.0`｜6 模型參考價 `3,243.73`（FCFF/WACC `2,405.51`｜WACC `9.35%`）｜分析師目標價 `6,132.65`
     - `NVDA`：現價 `156.67`｜6 模型參考價 `333.96`（FCFF/WACC `250.81`｜WACC `10.26%`）｜分析師目標價 `242.26`
3. **2023–2026 樣本外實證回測指標（`scripts/backtest_valuation.py`）**
   - 504 筆股年樣本外回測：Rank IC 達 **`+0.149`**（優於 `v2.12.0` 的 `+0.127`），±30% 區間命中率 **`50.2%`**，即時 127 檔前瞻中位誤差降至 **`26.2%`**。

---

## ⚖️ 免責聲明與法律聲明 (Disclaimer & Terms)

> [!IMPORTANT]
> **請在使用或開發本專案前詳細閱讀以下聲明：**

1. **僅供學術研究與個人參考用途**：
   - 本工具為開源技術研究專案，旨在展示前端資料解析、無伺服器自動化資料管線與公開財務模型視覺化技術。
   - 本應用程式所顯示的所有數據（包括但不限於最新股價、模型參考價、分析師預估目標價、本益比、市帳率等）**均不構成任何形式的投資建議、買賣推薦、招攬或財務顧問意見**。
2. **資料來源與延遲**：
   - 報價與公開財報數據係自動擷取自台灣證交所、櫃買中心、Yahoo Finance 及公開財經網頁。各市場報價可能存在 15~20 分鐘以上的法定延遲或未及時同步，實際交易價格請務必自行向合格券商或官方交易所確認。
   - 開發者與專案貢獻者不對資料的即時性、準確性、完整性或連續性提供任何明示或暗示的擔保。
3. **投資風險警示**：
   - 股票、期貨或任何金融工具之交易均涉及高度市場風險，可能導致部分或全部本金損失。投資人應獨立評估自身財務狀況、風險承受能力，並在必要時諮詢合格之註冊證券投資顧問。使用者因信賴或使用本工具之數據所做出之任何投資決策，概由使用者自行承擔全部風險與盈虧。
4. **商標與智慧財產權**：
   - 本專案所提及之第三方公開財經平台與交易所名稱及商標均歸其各自權利人所有。本開源專案為獨立學術研究工具，與任何第三方財經網站或商業估值平台無任何官方附屬、贊助、授權或代言關係。

---

## 📄 開源授權 (License)

本專案採用 [MIT License](https://opensource.org/licenses/MIT) 授權釋出。歡迎自由 Fork、提交 Issue 或發起 Pull Request 共同改進！
