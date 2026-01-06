# Simple Momentum Signal Analysis

This project implements and evaluates a basic momentum-based
trading signal using daily market time-series data.

## Objective
To demonstrate a clean quantitative research workflow using
historical price data, including signal creation, backtesting,
and performance evaluation.

## Methodology
- Downloaded daily NIFTY 50 index data from Yahoo Finance
- Engineered rolling-return features
- Generated a momentum signal based on positive rolling returns
- Applied the signal to next-day returns to avoid look-ahead bias
- Evaluated performance using Sharpe ratio and maximum drawdown

## Key Findings
- Momentum performs better during trending market regimes
- Strategy helps reduce drawdowns in certain periods
- Underperforms during strong bull runs due to delayed entry

## Limitations
- No transaction costs or slippage
- Single asset analysis

## Disclaimer
For educational and research purposes only.
