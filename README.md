# 📈 Family Stock Holdings Manager

### Enterprise Edition · v2.2

A fully offline, multi-user Streamlit application for managing a family stock portfolio backed by an Excel workbook. No cloud account, no database — just Python and a `.xlsx` file.

---

## ✨ Features at a Glance

| Tab                           | What it does                                                    |
| ----------------------------- | --------------------------------------------------------------- |
| 📊**Dashboard**         | Scorecards, P&L, charts, period comparisons (Day / Month / FY)  |
| 📝**Transactions**      | Buy / Sell entry, dividend recording, bulk upload (CSV / XLSX)  |
| 📈**Analytics**         | Sector analysis, performance heatmaps, correlation matrices     |
| 🤖**AI Advisor**        | Portfolio analysis via Claude, Gemini, ChatGPT, or OpenRouter   |
| 🎯**Planning**          | Goal tracking and risk analysis                                 |
| 🧾**Tax Report**        | STCG / LTCG breakdown, tax-loss harvesting suggestions          |
| ⚙️**Admin**           | Update prices, manage stocks, price history, snapshots, reports |
| 🏢**Corporate Actions** | Auto-detect dividends, splits, AGMs; NSE Direct API support     |
| 👁️**Watchlist**       | Track stocks you're interested in but haven't bought yet        |
| 🔍**Content Analysis**  | AI-powered analysis of market news and research                 |

---

## 🖥️ Screenshot Overview

```
┌──────────────────────────────────────────────────────────────────┐
│  📈 Family Portfolio Manager       👤 Users  🎨 Theme  📡 Source │
│  User: Combined Family  FY: 2025-26    [Full] [🔄] [🔔 7]      │
├──────────────────────────────────────────────────────────────────┤
│  📊 Dashboard  📝 Transactions  📈 Analytics  🤖 AI Advisor  …  │
├──────────────────────────────────────────────────────────────────┤
│  💼 Net Investment  📈 Current Value  📊 Unrealised P&L          │
│  ✅ Booked Profit   💵 Dividends      🏆 Total Return            │
│                                                                  │
│  📅 Today vs Yesterday │ Monthly │ FY Comparison                │
│  Holdings table · Allocation pie · P&L bar · Value trend        │
└──────────────────────────────────────────────────────────────────┘
```

---

## 🚀 Quick Start

### 1. Clone / download

```bash
git clone https://github.com/yourname/family-portfolio-manager.git
cd family-portfolio-manager
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run

```bash
streamlit run main.py
```

Opens at **http://localhost:8501**

---

## 📋 Requirements

| Requirement | Version                            |
| ----------- | ---------------------------------- |
| Python      | 3.9+ (3.11+ recommended)           |
| streamlit   | ≥ 1.32.0                          |
| pandas      | ≥ 2.0.0                           |
| numpy       | ≥ 1.24.0                          |
| plotly      | ≥ 5.18.0                          |
| openpyxl    | ≥ 3.1.0                           |
| fpdf2       | ≥ 2.7.0                           |
| matplotlib  | ≥ 3.7.0                           |
| yfinance    | latest (optional, for live prices) |
| requests    | latest                             |

**AI Providers (install as needed):**

```bash
pip install anthropic              # Claude
pip install google-genai           # Gemini (new SDK)
pip install openai                 # ChatGPT / OpenRouter
```

> See `requirements.txt` for the full list.

---

## 📂 Project Structure

```
Stocks-v2/
├── main.py                       # App entry point
├── config.py                     # Themes, CSS, constants
├── requirements.txt              # Python dependencies
├── README.md                     # This file
├── family_portfolio.xlsx         # Your data (auto-created on first run)
├── .streamlit/
│   └── secrets.toml              # AI API keys (optional)
└── src/
    ├── data_engine.py            # Excel I/O, holdings computation
    ├── market_data.py            # Live price fetching (yfinance, NSE, jugaad)
    ├── ai_engine.py              # AI provider abstraction layer
    ├── ui_components.py          # Reusable UI widgets (scorecards, etc.)
    ├── utils.py                  # Formatting helpers
    └── tabs/
        ├── dashboard.py          # Portfolio Dashboard
        ├── transactions.py       # Add Transaction
        ├── bulk_upload.py        # Bulk CSV/XLSX import
        ├── prices.py             # Update Prices & Tickers
        ├── manage_stocks.py      # Manage Stocks (rename, split, auto-correct)
        ├── price_history.py      # Historical price backfill
        ├── snapshot.py           # Daily Snapshot
        ├── reports.py            # Reports & Export (PDF/XLSX/CSV)
        ├── analytics.py          # Analytics charts
        ├── ai_advisor.py         # AI Advisor
        ├── goals.py              # Goals & Planning
        ├── risk.py               # Risk Analysis
        ├── tax_report.py         # Tax Report (STCG/LTCG)
        ├── corporate_actions.py  # Corporate Actions monitor
        ├── watchlist.py          # Watchlist
        └── content_analysis.py   # AI Content Analysis
```

### Excel Workbook Sheets

| Sheet              | Purpose                                 |
| ------------------ | --------------------------------------- |
| `Users`          | List of portfolio members               |
| `Transactions`   | All buy / sell records                  |
| `Current_Prices` | Stock names, NSE tickers, latest prices |
| `Daily_Snapshot` | Historical end-of-day valuations        |
| `Dividends`      | Dividend income records                 |
| `Price_History`  | Daily close prices per stock            |
| `Buybacks`       | Recorded buyback events                 |

> **Backup tip:** `family_portfolio.xlsx` is your entire database. Back it up regularly.

---

## 🎨 Themes

The app ships with **7 built-in themes** that can be switched instantly via the 🎨 Theme button:

| Theme         | Style                             |
| ------------- | --------------------------------- |
| 🌿 Light      | Clean white with green accents    |
| 🌑 Dark       | Deep navy with teal gradients     |
| 💜 Slate Grey | Sophisticated dark grey           |
| 🌊 Ocean Blue | Navy blue with cyan highlights    |
| 🌸 Warm Sand  | Warm cream with amber accents     |
| 🌲 Forest     | Deep green with emerald gradients |
| 🌃 Midnight   | Ultra-dark with purple accents    |

All UI elements — buttons, popovers, tooltips, cards — adapt to the selected theme.

---

## 🧭 Tab-by-Tab Guide

### 📊 Dashboard

* **6 scorecards** — Net Investment, Current Value, Unrealised P&L, Booked Profit, Dividends, Total Return. Each has a **popover drill-down** showing the per-stock breakdown.
* **P&L Method** — Switch between Average Cost and FIFO (and Min Cost First) for P&L calculation.
* **Period Comparisons** — Today vs Yesterday, Monthly, FY. Powered by `Price_History`.
* **Holdings table** — Full cost basis, P&L, return % per stock.
* **Charts** — Allocation pie, P&L bar, portfolio value trend.

### 📝 Transactions

**➕ Add Transaction** — Select an existing stock or type a new one. Sells are validated against available quantity.

**📤 Bulk Upload** — Supports standard and broker-format CSV/XLSX files. Download the blank template.

### 📈 Analytics

Advanced portfolio analytics including sector breakdown, performance heatmaps, and correlation analysis.

### 🤖 AI Advisor

Choose a provider, paste your API key, and pick an analysis type:

| Analysis                     | What you get                                                 |
| ---------------------------- | ------------------------------------------------------------ |
| 📊 Full Portfolio Review     | Health score, what's working, sector exposure, top 3 actions |
| 💡 Stock Recommendations     | Buy / Hold / Reduce / Sell signal for every position         |
| ⚖️ Diversification & Risk  | Sector breakdown, concentration risks, rebalancing plan      |
| 📈 Top Performers & Laggards | Best/worst holdings with recovery thesis                     |
| 💰 Tax & Profit Harvesting   | LTCG/STCG exposure, tax-loss harvesting, FY-end checklist    |
| 🎯 Custom Question           | Ask anything using your real portfolio numbers               |

**Supported providers:**

| Provider              | Package          | API Key Source        |
| --------------------- | ---------------- | --------------------- |
| 🟣 Claude (Anthropic) | `anthropic`    | console.anthropic.com |
| 🔵 Gemini (Google)    | `google-genai` | aistudio.google.com   |
| 🟢 ChatGPT (OpenAI)   | `openai`       | platform.openai.com   |
| 🟠 OpenRouter         | `openai`       | openrouter.ai         |

### 🧾 Tax Report

* Automatic STCG / LTCG classification based on Indian tax rules.
* Tax liability estimation with current rates (STCG 20%, LTCG 12.5% above ₹1.25L).
* Per-stock holding period breakdown.

### ⚙️ Admin (5 sub-tabs)

#### 💰 Update Prices

* Live NSE prices via Yahoo Finance, nselib, jugaad_data, or NSE Direct API.
* Edit prices and tickers directly in the table.
* Multi-provider price source selector.

#### ✏️ Manage Stocks

* **🔄 Rename** — propagates across all 6 sheets atomically.
* **🏷️ Edit Ticker** — update Yahoo Finance symbol.
* **🪄 Auto-Correct Names** — fetches official company names from Yahoo Finance using configured tickers and renames mismatched stocks globally. Shows a preview before applying.
* **✂️ Stock Split** — adjusts all historical quantities and prices.
* **🗑️ Delete** — permanently removes a stock (requires exact name confirmation).

#### 🕰️ Price History

Fetches and stores daily NSE closing prices from the first purchase date to today. **Must run backfill before period comparisons appear on the Dashboard.**

#### 📸 Daily Snapshot

Save today's portfolio valuation for trend tracking.

#### 📋 Reports & Export

Download as **Excel (.xlsx)**, **CSV (.csv)**, or **PDF** (with charts).

### 🏢 Corporate Actions

* **Auto-detection** of dividends, stock splits, and AGMs via Yahoo Finance.
* **NSE Direct API** mode for official corporate actions (bonus, buyback, rights).
* **Upcoming Events** calendar with urgency colour coding.
* **Accept & Log** dividends or **Apply Split** with one click.
* **🔔 Notification bell** in the toolbar shows pending action count.

### 👁️ Watchlist

Track stocks you're interested in without buying them. Includes live price tracking and integration with Corporate Actions.

### 🔍 Content Analysis

AI-powered analysis of market news, research reports, and financial content.

---

## 📡 Data Sources

The app supports multiple live data providers:

| Provider                 | Coverage             | Notes                                   |
| ------------------------ | -------------------- | --------------------------------------- |
| **yfinance**       | Global (NSE `.NS`) | Default, most reliable                  |
| **nselib**         | NSE India            | Direct NSE data                         |
| **jugaad_data**    | NSE India            | Alternative NSE source                  |
| **NSE Direct API** | NSE India            | Official JSON API for corporate actions |

Switch providers via the 📡 Source button in the top bar.

---

## ⚡ Performance Notes

* **Batched Excel reads** — all sheets loaded in a single workbook pass at startup.
* **Cached holdings computation** — `@st.cache_data(ttl=60)` prevents recalculation.
* **Vectorized portfolio history** — pandas pivot tables and cumsum (10–100× faster).
* **Concurrent price fetching** — ThreadPoolExecutor for parallel ticker lookups.
* **Price cache** — live prices cached for the session; use 🔄 to force refresh.

---

## 🇮🇳 Indian Market Specifics

* All prices in **INR (₹)**.
* NSE tickers use the `.NS` suffix (e.g. `RELIANCE.NS`, `ITC.NS`).
* Tax categorisation: **STCG = 20%** (held < 12 months), **LTCG = 12.5%** on gains above ₹1.25 lakh.
* Financial year: **April 1 → March 31**.

---

## 🔒 Privacy & Data Storage

* **100% offline** — all data lives in `family_portfolio.xlsx`.
* No telemetry, no cloud sync, no external database.
* AI API keys stored only in the **browser session** (cleared on tab close) or optionally in `.streamlit/secrets.toml`.
* AI analysis sends portfolio numbers to the chosen provider's API — review their privacy policies.

---

## 🛠️ Configuration

Key constants in `config.py`:

```python
EXCEL_FILE    = Path(__file__).parent / "family_portfolio.xlsx"
DEFAULT_USERS = ["Anil", "Ayush", "Kushal"]
THEMES        = { "Light": {...}, "Dark": {...}, ... }
```

Custom port:

```bash
streamlit run main.py --server.port 8080
```

LAN access (e.g. from phone):

```bash
streamlit run main.py --server.address 0.0.0.0
```

---

## 🐛 Troubleshooting

| Problem                         | Fix                                                           |
| ------------------------------- | ------------------------------------------------------------- |
| `Permission Error` on save    | Close `family_portfolio.xlsx` in Excel first                |
| Prices not updating             | Check tickers end with `.NS`; click 🔄 to force refresh     |
| Period comparisons not showing  | Run**🕰️ Price History → Start Backfill** first       |
| New stock not in dropdown       | Add via**➕ Add Transaction → New Stock**, then reload |
| AI returns error 401            | API key is wrong or expired                                   |
| `from fpdf import FPDF` fails | Run `pip install fpdf2` (not `fpdf`)                      |
| Charts slow on first load       | Normal; subsequent renders are cached                         |
| White buttons on dark theme     | Ensure you're on the latest version with theme CSS fixes      |

---

## 📄 Changelog

### v2.2 (current)

* **New:** 🪄 Auto-Correct Stock Names — fetch official company names from Yahoo Finance and rename globally
* **New:** 🏢 Corporate Actions tab — auto-detect dividends, splits, AGMs with notification bell
* **New:** 👁️ Watchlist tab — track potential investments
* **New:** 🔍 Content Analysis tab — AI-powered market research
* **New:** 🧾 Tax Report tab — STCG/LTCG breakdown with harvesting suggestions
* **New:** 🎯 Planning tab — Goals and Risk analysis
* **New:** 📈 Analytics tab — sector analysis, heatmaps, correlations
* **New:** 🎨 7 built-in themes (Light, Dark, Slate Grey, Ocean Blue, Warm Sand, Forest, Midnight)
* **New:** 📡 Multi-provider data sourcing (yfinance, nselib, jugaad_data, NSE Direct API)
* **New:** 🟠 OpenRouter AI provider support
* **New:** P&L method selector (Average Cost / FIFO / Min Cost First)
* **Fix:** Theme popover and button styling on dark themes
* **Fix:** Tooltip text visibility on dark themes
* **Perf:** Concurrent ticker lookups with ThreadPoolExecutor

### v2.1

* **Fix:** New stocks appear immediately in transaction dropdown
* **Fix:** Reports totals row no longer shows `None`
* **Fix:** Gemini AI works across all SDK versions
* **Perf:** Batched Excel reads, cached holdings, vectorized history
* **New:** Reports tab adds Return % and 5-metric summary bar

### v2.0

* Live mode toggle with auto price refresh
* Full historical price backfill
* Period comparison scorecards
* Drill-down popovers
* AI Advisor (Claude, Gemini, ChatGPT)

### v1.0

* Initial release: transaction ledger, holdings, basic charts, PDF export

---

## 📝 License

(c) Ayush Sood
"# Sample-Stock-Portfolio-Tracker" 
