# Trader Performance vs Market Sentiment — Primetrade.ai Intern Assignment

## Overview
This project analyzes how Bitcoin market sentiment (Fear/Greed Index) correlates with Hyperliquid trader behavior and performance across 32 unique trader accounts and 211,224 trade records spanning May 2023 – May 2025.

---

## Repository Structure
```
primetrade_analysis/
├── analysis.ipynb          ← Main analysis notebook (all parts A, B, C + bonus)
├── README.md               ← This file
├── data/
│   ├── fear_greed_index.csv
│   └── historical_data.csv
└── charts/
    ├── 01_pnl_by_sentiment.png
    ├── 02_behavior_by_sentiment.png
    ├── 03_segment_pnl.png
    ├── 04_5class_breakdown.png
    ├── 05_timeseries.png
    ├── 06_clustering.png
    └── 07_feature_importance.png
```

---

## Setup & How to Run

### Requirements
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter nbformat
```

### Run the notebook
```bash
# Place both CSVs in a data/ folder
mkdir data
cp fear_greed_index.csv data/
cp historical_data.csv data/

# Launch Jupyter
jupyter notebook analysis.ipynb
```
> Run all cells top to bottom. Charts auto-save to `charts/`.

---

## Methodology

### Data Preparation
- **Fear/Greed Index:** 2,644 rows, 5 sentiment classes (Extreme Fear → Extreme Greed). Parsed `date` column and derived a 3-class broad sentiment label (Fear / Neutral / Greed).
- **Historical Trades:** 211,224 rows, 32 unique accounts. Parsed `Timestamp IST` (format `DD-MM-YYYY HH:MM`) to extract daily dates. No missing values or duplicates in either dataset.
- **Merge:** Inner join on `date`, yielding 211,218 matched rows covering 2023-05-01 → 2025-05-01.
- **Metrics created:** daily PnL per trader, win rate, trade count, avg position size (USD), long/short ratio, sentiment value score.

### Analysis Approach
- Grouped trades by `(date, Account, broad_sentiment)` to get per-trader daily metrics.
- Compared PnL, win rate, trade frequency, position size, and L/S ratio across sentiment regimes.
- Segmented traders by trade frequency (median split), position size (median split), and win rate (median split).
- K-Means clustering (k=4) on standardized trader-level features identified 4 behavioral archetypes.
- Random Forest classifier predicts next-day profitable day (binary) using behavioral + sentiment features.

---

## Key Insights

### Insight 1 — Fear Days Produce Higher PnL (Counter-Intuitive)
Mean daily PnL per trader peaks on **Fear days ($2,884)** vs Greed days ($2,170). Traders on Hyperliquid appear to profitably exploit panic-driven dislocations, with win rates also highest during Fear (84.3%) vs Greed (83.8%).

### Insight 2 — Long/Short Ratio Triples During Fear
The long/short ratio during Fear days (35.1) is **3× higher than Greed days (11.0)**. Traders aggressively add long exposure during market panics, and this contrarian behavior is net profitable.

### Insight 3 — Trade Frequency Rises with Fear
Average daily trades per trader are highest during Fear (64.5) vs Greed (56.0), suggesting sentiment-driven urgency increases activity. High-Frequency traders in particular are most sensitive to this shift.

### Insight 4 — High Win-Rate Traders Have Largest Edge on Fear Days
The High-WR segment shows the steepest PnL advantage specifically on Fear days vs other segments, confirming that disciplined traders convert fear-driven dislocations into better entries than low-discipline peers.

---

## Strategy Recommendations (Part C)

### Rule 1: "Fear-Day Long Accumulation for Consistent Winners"
> During Fear days (score < 30), Consistent Winner–archetype traders should increase long position sizing by 20–30%. This segment maintains >84% win rates and highest PnL on Fear days.

### Rule 2: "Greed-Day Frequency Reduction for High-Frequency Traders"
> During Greed days (score > 60), High-Frequency traders should reduce daily trade count by ~15% and tighten position sizes. PnL degrades most for this segment in crowded Greed markets.

### Rule 3: Sentiment-Regime Position Sizing Matrix
| Sentiment | Consistent Winners | High-Risk Volatile | High-Frequency |
|---|---|---|---|
| Extreme Fear | Increase ↑ | Reduce ↓ | Hold ↔ |
| Fear | Increase ↑ | Hold ↔ | Hold ↔ |
| Neutral | Normal ↔ | Normal ↔ | Normal ↔ |
| Greed | Trim ↓ | Trim ↓ | Reduce freq ↓ |
| Extreme Greed | Defensive ↓↓ | Defensive ↓↓ | Reduce freq ↓↓ |

---

## Bonus
- **K-Means Clustering** into 4 behavioral archetypes: Consistent Winners, High-Risk Volatile, High-Frequency, Passive/Cautious.
- **Random Forest Classifier** predicts profitable trading day with **73% accuracy** (F1=0.81 for profitable class). Trade size and long count are the strongest predictors; sentiment adds meaningful signal.

---

*Analysis by candidate | Primetrade.ai DS Intern Assignment 2025*
