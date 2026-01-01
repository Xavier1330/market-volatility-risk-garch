# Market Volatility & Risk Forecasting Using GARCH Models

## Overview
This project analyses financial market volatility using GARCH-type models
to quantify risk dynamics across major equity indices.
The objective is to compare volatility behaviour during calm and crisis periods
and assess the implications for market risk management.

## Assets Analysed
- S&P 500 (US)
- FTSE 100 (UK)
- Russell 2000 (US Small Caps)

## Data
Daily adjusted close prices were sourced from publicly available market data
and transformed into log returns.

Sample period: 2010–2024

## Methodology
- Return calculation using log differences
- ARIMA model for conditional mean
- GARCH(1,1) for volatility estimation
- EGARCH for asymmetric volatility effects
- Comparison of volatility forecasts during high-stress and low-volatility regimes

## Key Findings
- Volatility clustering is present across all indices
- Crisis periods show persistent volatility spikes
- EGARCH captures leverage effects more effectively than standard GARCH

## Risk Interpretation
The results highlight how traditional risk measures may underestimate tail risk
during calm periods, reinforcing the importance of dynamic volatility modelling
in portfolio risk management.

## Limitations
- Conditional normality assumptions
- No regime-switching framework
- Model sensitivity to crisis windows

## Tools
Python, pandas, numpy, matplotlib, arch
