# Markowitz Efficient Frontier — Brazilian Equities (IBOV)

Portfolio optimization using Modern Portfolio Theory applied to B3-listed stocks, with IPCA deflation via the Brazilian Central Bank API and Monte Carlo simulation of 10,000 random portfolios.

## Overview

This project constructs the **Markowitz Efficient Frontier** for the IBOV index constituents (April 2024 – April 2026), comparing an optimized tangency portfolio against the index benchmark. All returns are expressed in **real terms** (deflated by IPCA).

Key results:

| Portfolio | Annual Return | Volatility | Sharpe Ratio |
|-----------|--------------|------------|--------------|
| Tangency  | 26.6%        | 15.3%      | **0.89**     |
| IBOV      | 15.5%        | 15.5%      | 0.17         |
| Min Variance | 11.0%     | 11.4%      | -0.16        |

> Risk-free rate: SELIC average of 12.9% p.a. over the period.

## Methodology

**Data collection**
- 74 IBOV tickers downloaded via `yfinance` (adjusted close prices)
- 11 tickers excluded due to delisting or provider errors; 1 anomalous ticker (AMBP3.SA) excluded after detecting unadjusted corporate action data
- Final dataset: 62 assets × 499 trading days

**Return calculation**
- Daily log-returns: `r_t = ln(P_t / P_{t-1})`
- Missing values treated via forward fill on prices before return calculation
- Covariance matrix confirmed positive semi-definite (min eigenvalue: 7.70e-06)

**Inflation adjustment**
- Monthly IPCA (series 433) retrieved from BCB API via `python-bcb`
- Converted to daily equivalent: `r_daily = (1 + r_monthly)^(1/21) - 1`
- Real returns: `r_real ≈ r_nominal − r_IPCA_daily`

**Optimization**
- Solver: SLSQP (scipy)
- Constraints: no short-selling (`w ≥ 0`), max 15% per asset (`w ≤ 0.15`), weights sum to 1
- Two portfolios computed: Minimum Variance (MVP) and Maximum Sharpe (Tangency)
- Efficient frontier traced across 80 return targets (59 converged)
- 10,000 random portfolios simulated via Monte Carlo for feasible set visualization

## Key Findings

The tangency portfolio concentrated in 8 assets from defensive sectors — energy, utilities, telecoms, and financials — all hitting the 15% cap. For the same volatility level as IBOV (~15.5%), the optimized portfolio delivered ~11 percentage points more in real annual return and a Sharpe ratio 5× higher (0.89 vs 0.17).

The MVP fell below the SELIC rate (Sharpe -0.16), illustrating that in a high-interest-rate environment, conservative equity allocation may not compensate the opportunity cost of fixed income.

Random portfolios averaged -0.57% return at 20.2% volatility, confirming the optimizer's substantial edge over naive allocation.

## Stack

- Python 3.x
- `yfinance` — price data
- `python-bcb` — BCB API (IPCA, SELIC)
- `pandas`, `numpy` — data processing
- `scipy.optimize` — SLSQP optimization
- `matplotlib` — visualization

## Structure

```
markowitz-ibov-efficient-frontier/
├── notebook.ipynb          # Full pipeline
├── requirements.txt
└── README.md
```

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

> Data is fetched live at runtime — no static files required.

## Context

Developed as part of the Applied Computing course at **FGV EESP** (MSc in Data Science, 2026).
