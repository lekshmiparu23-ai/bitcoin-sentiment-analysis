# 🪙 Bitcoin Market Sentiment & Trader Performance Analysis

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-green?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge"/>
</p>

> **Internship Assignment** — Quantitative Crypto Trading Analytics  
> **Author:** Lekshmi Maniyan  
> **Date:** March 2026

---

## 📌 Project Overview

This project analyzes the relationship between **Bitcoin market sentiment** (Fear & Greed Index) and **real trader performance** on Hyperliquid — a leading on-chain perpetual futures exchange.

By merging daily sentiment data with over **211,000 individual trades**, the project uncovers how market psychology influences trading behavior, profitability, and risk-taking patterns.

---

## ❓ Research Questions

1. Do traders earn more profit during **Fear** or **Greed** markets?
2. Does higher **leverage** lead to greater losses during Fear periods?
3. Are traders more likely to **buy during Greed** and sell during Fear?
4. Who are the **top performing accounts**, and what strategies do they use?

---

## 📁 Repository Structure

```
📦 bitcoin-sentiment-analysis
 ┣ 📓 Bitcoin_Sentiment_Analysis.ipynb   ← Main analysis notebook
 ┣ 📊 fear_greed_index.csv               ← Bitcoin Fear & Greed Index dataset
 ┣ 🗜️ historical_data_csv.gz             ← Hyperliquid trader data (compressed)
 ┗ 📄 README.md                          ← Project documentation (this file)
```

---

## 📊 Datasets

### 1. Bitcoin Fear & Greed Index (`fear_greed_index.csv`)
| Column | Description |
|---|---|
| `timestamp` | Unix timestamp of the reading |
| `value` | Numeric index score (0 = Extreme Fear, 100 = Extreme Greed) |
| `classification` | Label: Extreme Fear / Fear / Neutral / Greed / Extreme Greed |
| `date` | Calendar date (YYYY-MM-DD) |

- **Rows:** 2,644 daily readings
- **Date range:** February 2018 → May 2025

### 2. Hyperliquid Trader Data (`historical_data_csv.gz`)
| Column | Description |
|---|---|
| `Account` | Trader wallet address (pseudonymous) |
| `Coin` | Asset traded (BTC, ETH, etc.) |
| `Execution Price` | Fill price in USD |
| `Size Tokens` | Trade size in token units |
| `Size USD` | Trade notional value in USD |
| `Side` | BUY or SELL |
| `Timestamp IST` | Trade time in India Standard Time |
| `Start Position` | Trader's position size before this trade |
| `Direction` | Open Long / Close Short / Liquidation, etc. |
| `Closed PnL` | Realised profit/loss in USD |
| `Fee` | Trading fee paid in USD |

- **Rows:** 211,224 trades
- **Date range:** January 2024 → December 2024

---

## 🔬 Methodology

```
Raw Data
   │
   ├── Fear & Greed CSV  ──► Parse dates → Remove duplicates → Encode sentiment
   │
   └── Trader GZ File   ──► Parse IST timestamps → Clean columns → Derive features
                                          │
                                          ▼
                              Inner Join on trade_date = FG date
                                          │
                                          ▼
                              Merged Dataset (211,218 trades with sentiment labels)
                                          │
                                          ▼
                              EDA → Visualizations → Insights → Strategy
```

---

## 📈 Key Findings

| # | Finding |
|---|---|
| 1 | **Greed markets yield slightly higher avg PnL** ($53.88) vs Fear ($49.21) |
| 2 | **Win rates are low across all conditions** (~40–42%) — markets are difficult |
| 3 | **Traders SELL more during Greed** (52.9%) — smart money takes profits into rallies |
| 4 | **Fear markets show near-equal BUY/SELL** — dip-buyers vs panic sellers |
| 5 | **High leverage amplifies loss variance** during Fear periods |
| 6 | **Top accounts win < 50% of trades** — size management beats prediction accuracy |
| 7 | **Trade volume peaks during Greed** — FOMO drives market activity |

---

## 📉 Visualizations Included

| Chart | Description |
|---|---|
| 📊 Chart 1 | Trade Count by Market Sentiment |
| 💰 Chart 2 | Avg PnL, Win Rate & Total PnL by Sentiment |
| 🔄 Chart 3 | Buy vs Sell Behaviour by Sentiment |
| 🎻 Chart 4 | PnL Distribution (Violin + Boxplot) |
| ⚖️ Chart 5 | Leverage Distribution by Sentiment |
| 🏆 Chart 6 | Top 10 Performing Accounts |
| 📅 Chart 7 | Monthly PnL Trend vs Sentiment Index |
| 🔍 Chart 8 | Leverage vs PnL Scatter (Fear vs Greed) |

---

## 💡 Strategy Insights

### During Fear Markets
- Scale in gradually with **small position sizes**
- Keep leverage **below 5×** during Extreme Fear
- Counter-trend longs can be profitable with disciplined entries

### During Greed Markets
- **Take profits** — data confirms traders sell into Greed
- Tighten stop-losses to protect open longs
- Beware of crowd over-leverage causing liquidation cascades

### Sentiment Signal Table
| FG Index | Market State | Suggested Action |
|---|---|---|
| < 25 | Extreme Fear | Accumulation zone, reduce leverage |
| 25–45 | Fear | Active trading viable, counter-trend longs |
| 46–55 | Neutral | Normal sizing, no strong bias |
| 55–75 | Greed | Begin profit-taking, cautious with new longs |
| > 75 | Extreme Greed | Reduce positions, consider hedging |

---

## 🛠️ Tech Stack

| Library | Usage |
|---|---|
| `pandas` | Data loading, cleaning, merging |
| `numpy` | Numerical computations |
| `matplotlib` | Base plotting framework |
| `seaborn` | Statistical visualizations |

---

## 🚀 How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/bitcoin-sentiment-analysis.git
   cd bitcoin-sentiment-analysis
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook Bitcoin_Sentiment_Analysis.ipynb
   ```

4. **Run all cells** — `Kernel → Restart & Run All`

---

## 📬 Contact

**Lekshmi Maniyan**  
📧 [your-email@example.com]  
🔗 [LinkedIn Profile URL]

---

*This project was completed as part of a Data Science internship assignment on Internshala.*
