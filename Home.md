# 📈 Saraswati Stock Analyzer Wiki

Welcome to the official technical and architectural knowledge base for **Saraswati Stock Analyzer**, an institutional-grade Indian equities intelligence, momentum screening, and algorithmic strategy backtesting platform.

---

## 🌟 Executive Overview

Saraswati Stock Analyzer is built to eliminate emotional bias from Indian stock market analysis (NSE/BSE). By fusing Mark Minervini's Trend Template, Anthony Saliba's options volatility dynamics, Julius de Kempenaer's Relative Rotation Graphs (RRG), and automated QuantStats strategy tearsheets, the platform provides retail and prop traders with high-conviction mathematical edge across the NSE 500 universe.

---

## 📚 Wiki Directory

| Wiki Page | Description |
| :--- | :--- |
| **[🏛️ Architecture](Architecture)** | In-depth exploration of the 3-Layer deterministic architecture, anti-scraping TLS impersonation, and security hardening. |
| **[🚀 Features Overview](Features-Overview)** | Guide to all major interactive UI sections including Market Pulse, Sector Heat Map, RRG, and Single Stock Detail. |
| **[📐 Technical Screeners](Technical-Screeners)** | Mathematical formulas and filtering criteria for VCP, Episodic Pivots, Perfect Flags, Multi-TF RSI, and SMA Crossovers. |
| **[🗺️ Sectoral Heatmap & RRG](Sectoral-Heatmap-and-RRG)** | Guide to tracking sector rotation, RS-Ratio vs. RS-Momentum quadrant tracking, and real-time SVG sparklines. |
| **[🧪 Backtesting & QuantStats](Backtesting-and-QuantStats)** | Strategy backtesting methodologies, performance metrics (Sharpe, CAGR, Drawdown), and interactive HTML tearsheet interpretation. |
| **[📡 API Reference](API-Reference)** | Comprehensive documentation of all FastAPI endpoints, request headers, parameters, and sanitized response schemas. |

---

## ⚡ Quick Architecture Summary

```text
[Frontend (HTML5 / Vanilla JS / CSS) :8081]
                   │
                   ▼  (HMAC Token Handshake + JSON Fetch)
[FastAPI Server (backend/main.py) :8001]
                   │
                   ▼  (Sanitized Concurrency & Throttling)
[Deterministic Execution Engines (execution/*.py)]
         ┌─────────┴─────────┐
         ▼                   ▼
[Yahoo Finance v8 API]   [NSE India Live API]
 (Chrome TLS Session)     (Warmup Cookies)
```

---

## 👨‍💻 Author & Maintainer

**Piyush Kumar**  
*Quantitative Developer & Algorithmic Systems Engineer*  
- **GitHub**: [@piyushk20](https://github.com/piyushk20)  
- **Repository**: [piyushk20/saraswati-stock-analyzer](https://github.com/piyushk20/saraswati-stock-analyzer)
