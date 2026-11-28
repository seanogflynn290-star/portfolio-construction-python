# Portfolio Construction and Performance Analysis

**Question:** Can smarter weighting beat simple weighting, and does it hold up on data the model has not seen?

## Overview
I built equal-weight, minimum-variance and maximum-Sharpe portfolios from 8 ETFs
(US, European and emerging-market equities, bonds, gold and real estate) and compared
them with a global equity benchmark (VT). Weights were fitted on 2020-2024 data and
then tested on 2025 to October 2026, a period the optimisers never saw.

## Method
- **Data:** daily adjusted prices from Yahoo Finance via `yfinance`
- **Assets:** SPY, VGK, VWO, AGG, LQD, TLT, GLD, VNQ (benchmark: VT)
- **Optimisation:** SciPy (SLSQP), long-only, maximum 30% per asset, 2% assumed risk-free rate
- **Metrics:** annual return, volatility, Sharpe ratio, maximum drawdown

## Key findings
- Diversification cut risk: in the training period the equal-weight portfolio had
  12.2% volatility against 20.3% for the benchmark, with a shallower maximum drawdown
  (-24.0% against -34.2%), but also a lower return.
- The optimisers concentrated heavily in bonds, gold and US equities, and both
  hit the 30% weight cap.
- [One sentence: how max Sharpe compared with equal-weight and the benchmark in the TEST period, using your table]
- [One sentence: how much max Sharpe's Sharpe ratio changed between training and test]

## Limitations
- One short test window (about 22 months), so results may reflect luck
- Gold's strong performance in the training data influenced the weights
- No transaction costs or taxes, and daily rebalancing is assumed
- Optimisers are sensitive to small changes in estimated returns and correlations

## Files
- `Portfolio_construction.ipynb`: full analysis, charts and write-up

## Tools
Python, pandas, NumPy, SciPy, matplotlib, seaborn, yfinance
