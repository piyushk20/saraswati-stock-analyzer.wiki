# 📡 API Reference

The Saraswati backend is powered by **FastAPI** running on port `8001`. All sensitive endpoints require authentication via either a direct API key or an ephemeral session token.

---

## 🔐 Authentication & Headers

| Header | Type | Description |
| :--- | :--- | :--- |
| `X-API-Key` | String | Ephemeral session token (from `/api/handshake`) or master API key (`sk_saraswati_...`). |

---

## 🌐 Endpoints Summary

### 1. Platform Infrastructure
- **`GET /health`**: Returns service status and version (`{"status": "ok", "version": "1.2.0"}`).
- **`GET /ping`**: Returns `{"ping": "pong"}`.
- **`GET /api/handshake`**: Issues a 24-hour cryptographic session token to browser clients.

### 2. Market Intelligence
- **`GET /api/market/overview?category=nifty50`**:
  - Parameters: `category` (`nifty50`, `nifty200`, `nifty500`, `midcap150`, `smallcap250`, `microcap250`, `sectors`).
  - Response: Index cards, top 10 gainers, top 10 losers, sector smart money distribution.
- **`GET /api/market/nse500`**:
  - Response: Complete list of all 750+ symbols mapped by market cap category.

### 3. Sectoral & Momentum Intelligence
- **`GET /api/sectors/heatmap?timeframe=Day`**:
  - Parameters: `timeframe` (`Day`, `1W`, `1M`, `3M`, `6M`, `1Y`).
  - Response: 21 sectoral indices with latest price, absolute change, percentage change, and downsampled sparkline points.
- **`GET /api/screener/momentum30`**:
  - Response: Official 30 momentum constituents sorted by percentage change with sector badges.
- **`GET /api/screener/rrg?category=sectors&rs_window=10&mom_window=4`**:
  - Parameters: `category`, `rs_window` (1–52), `mom_window` (1–26).
  - Response: Stocks classified by RS-Ratio, RS-Momentum, and Quadrant.

### 4. Algorithmic Screeners
- **`GET /api/screener/crossovers?category=nifty50`**: 50/200 SMA crossovers in the last 7 sessions.
- **`GET /api/screener/vcp`**: Volatility Contraction Pattern & Trend Template filter.
- **`GET /api/screener/ep`**: Episodic Pivot gap burst screener.
- **`GET /api/screener/rsi`**: Multi-timeframe RSI momentum screener.
- **`GET /api/screener/momentum`**: Confluence momentum scanner.
- **`GET /api/screener/flag`**: Perfect Flag continuation pattern scanner.
- **`GET /api/screener/flag/last5`**: Historical results from the last 5 flag scans.

### 5. Single Stock Analytics & Backtesting
- **`GET /api/analyze/{symbol}?period=3mo`**:
  - Response: Candlestick chart OHLCV, EMA ribbons (20, 50, 200), Technical Radar, Pivot Points, Options Chain, Fundamentals, and Trend Template scorecard.
- **`GET /api/backtest/summary`**:
  - Response: Summary table of all 24 backtested strategy runs.
- **`GET /api/backtest/tearsheet/{filename}`**:
  - Response: Full interactive HTML tearsheet. Protected against path traversal.
