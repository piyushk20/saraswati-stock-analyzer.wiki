# 🚀 Features Overview

Saraswati Stock Analyzer provides an end-to-end analytical dashboard for Indian equity markets across 6 distinct interactive workspaces:

---

## 1. 📊 Market Pulse Overview
- **Key Benchmark Indices**: Real-time ticker cards for NIFTY 50, BANK NIFTY, SENSEX, NIFTY IT, and NIFTY MIDCAP 50.
- **Top Gainers & Losers**: 10 most active leaders and laggards with LTP, percentage change, and direct chart inspection.
- **Smart Money Flow Distribution**: Analyzes volume multipliers against price action to detect institutional accumulation vs. distribution.

---

## 2. 🗺️ Sectoral Heat Map (StockeZee-Style)
- **21 Sectoral & Thematic Indices**: Complete coverage of FMCG, PSU Bank, Realty, Private Bank, Metals, Auto, IT, Energy, Pharma, Healthcare, and Media.
- **Dynamic Multi-Timeframe Engine**: Seamlessly toggles across `Day`, `1W`, `1M`, `3M`, `6M`, and `1Y`.
- **Zero-Dependency SVG Sparklines**: Hardware-accelerated inline SVG area charts.
- **Dual Visualizer**: Instant toggle between StockeZee-style high-contrast visual cards and a sorted horizontal bar chart via Chart.js.

---

## 3. 🌀 Relative Rotation Graph (RRG)
- **Sector Rotation Analysis**: Evaluates leading and lagging sectors by comparing individual security performance against a benchmark index (`^NSEI` / `^CRSLDX`).
- **Four-Quadrant Matrix**:
  - **Leading**: Strong relative strength, accelerating momentum.
  - **Weakening**: Strong relative strength, decelerating momentum.
  - **Lagging**: Weak relative strength, negative momentum.
  - **Improving**: Weak relative strength, but rapidly accelerating momentum (early turnaround).

---

## 4. 📈 Nifty 200 Momentum 30 Tracker
- **Official NSE Index**: Tracks the top 30 momentum stocks selected from the Nifty 200 universe.
- **Dual Strategy Discovery**: Queries the official NSE India live endpoint with cookie warmup, with an automatic fallback to the hardcoded rebalanced universe and `yfinance`.
- **Constituent Rankings**: Live sorting by percentage change, sector classification badges, and one-click chart analysis.

---

## 5. 🧪 Strategy Backtest & QuantStats Lab
- **Systematic Historical Testing**: Backtests 6 core technical models on benchmark equities over 5 years of historical data.
- **Comprehensive Performance Statistics**: CAGR, Sharpe Ratio, Max Drawdown, Total Return vs. Buy & Hold, and Win Rate.
- **Interactive HTML Tearsheets**: Serves standalone QuantStats tearsheets displaying equity curves, rolling Sharpe ratios, and monthly returns heatmaps.

---

## 6. 🔍 Deep-Dive Stock Detail Dashboard
- **Candlestick Price Chart**: Candlestick charts with EMA 20, 50, and 200 ribbons, and 1W to 1Y timeframes.
- **Technical Radar**: 14-day RSI Gauge, MACD Oscillator, and 20/50/200 SMA trend flags.
- **Options Chain Analytics**: Real-time Call/Put open interest distributions, Max Pain strike, and ATM Straddle cost.
- **Minervini Trend Template**: Systematic 11-point trend check with visual pass/fail indicators.
