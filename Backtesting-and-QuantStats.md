# 🧪 Backtesting & QuantStats Strategy Lab

Saraswati integrates an institutional quantitative backtesting engine (`execution/backtest_app_strategies.py`) that tests platform screeners against multi-year historical data, generating interactive **QuantStats** HTML reports.

---

## 🔬 Core Strategies Evaluated

The engine backtests 6 algorithmic trading strategies across major Indian benchmarks (NIFTY 50, RELIANCE, TCS, INFY):

1. **Episodic Pivot Breakout**: Enters on volume-backed gap-ups ($\ge 6.5\%$, $\text{RVOL} \ge 2.0\times$) above 50/200 SMA. Exits on trailing 20-day EMA breach.
2. **Golden Cross (50/200 SMA)**: Enters when 50-day SMA crosses above 200-day SMA. Exits on 50/200 death cross or stop loss.
3. **Multi-Timeframe RSI Momentum**: Enters on monthly/weekly RSI $> 60$ and daily RSI pullbacks between $55–65$.
4. **NSE Momentum Confluence**: Combines EMA 20 trend, MACD bullish crossovers, RSI 14 $> 50$, and volume confirmation.
5. **Perfect Flag Pattern**: Enters on consolidation breakouts following an orderly flagpole run ($R^2 > 0.80$).
6. **Mark Minervini VCP Breakout**: Enters on volume pivot breakouts from contracted volatility handles ($\le 10\%$).

---

## 📊 Key Performance Metrics Explained

| Metric | Target / Benchmark | Description |
| :--- | :---: | :--- |
| **Total Return (%)** | > Buy & Hold | Cumulative percentage return generated over the 5-year testing horizon. |
| **Buy & Hold Return (%)** | Market Benchmark | Return achieved by holding the stock without active exits. |
| **CAGR (%)** | $> 18–25\%$ | Compound Annual Growth Rate of the strategy equity curve. |
| **Max Drawdown (%)** | $< 20\%$ | The maximum peak-to-trough decline experienced by the strategy. |
| **Sharpe Ratio** | $> 1.00$ | Excess return per unit of total risk (volatility), assuming risk-free rate of $6.5\%$. |
| **Win Rate (%)** | $> 50\%$ | Percentage of closed round-trip trades with positive realized profit. |
| **Total Trades** | $10–100$ | Sample size of executed trades over the backtesting timeframe. |

---

## 📑 Interactive QuantStats Tearsheet Features

Clicking **"📊 View Tearsheet"** on the dashboard opens a standalone, interactive QuantStats HTML tearsheet featuring:
- **Cumulative Returns Curve**: Visual comparison of Strategy vs. Benchmark (`^NSEI`).
- **Rolling Sharpe Ratio**: 6-month rolling risk-adjusted performance stability.
- **Drawdown Periods Table**: Analysis of top 5 drawdown depths, durations, and recovery times.
- **Monthly Returns Heatmap**: Visual grid showing month-by-month percentage gains and losses.
- **Tail Risk & Value at Risk (VaR)**: 95% and 99% daily VaR estimations.
