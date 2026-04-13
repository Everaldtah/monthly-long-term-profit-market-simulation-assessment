# Monthly Long-Term Profit Market Simulation Assessment

Automated Monte Carlo profit projections for the multi-pair cryptocurrency trading bot.

## Overview

This repository contains monthly market simulation assessments that project the expected returns of the multi-pair crypto trading bot over an 8.5 month horizon (April → December).

Each assessment includes:
- **Monte Carlo simulations** (5,000 runs per scenario)
- **Four market scenarios**: Pessimistic, Conservative, Moderate, Optimistic
- **Risk-adjusted projections** with probability-weighted expected returns
- **Kelly Criterion position sizing** analysis
- **Upgrade path impact** modeling (v5 → v6)

## Reports

| Month | Report | Key Finding |
|-------|--------|-------------|
| April 2026 | [`profit_analysis_report.md`](./profit_analysis_report.md) | +31.6% expected return (£1,316) in moderate scenario |

## Automation

This repository is automatically updated on the **13th of every month** by a scheduled cron job that:
1. Runs fresh Monte Carlo simulations
2. Generates an updated profit projection report
3. Commits the new report to this repository
4. Sends a Telegram notification with the key findings

## Bot Configuration

- **Strategy**: Ensemble (RSI + EMA + MACD + MFI + Bollinger Bands + Super Trend + ADX)
- **Risk Management**: 1.5% stop loss, 3% take profit
- **Position Sizing**: Kelly Criterion (25% fractional Kelly)
- **Max Concurrent Positions**: 5 across 12 monitored pairs
- **Capital per Trade**: 3-15%, max £250 per pair
- **Drawdown Protection**: 8% portfolio-level circuit breaker

## Disclaimer

*These projections are generated via Monte Carlo simulation for educational and planning purposes only. Past performance does not guarantee future results. Cryptocurrency trading involves substantial risk of loss.*
