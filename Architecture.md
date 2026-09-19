# 🏛️ System Architecture

Saraswati Stock Analyzer implements an ultra-reliable **3-Layer Architecture** designed to separate concerns, prevent rate limits, ensure fault isolation, and provide deterministic execution.

---

## The 3-Layer Architecture Model

```text
┌─────────────────────────────────────────────────────────────┐
│ Layer 1: Directives (Standard Operating Procedures)         │
│  - Mathematical criteria & screening rules                  │
│  - Minervini Trend Template & VCP handle contraction bounds │
│  - Anthony Saliba option volatility spreads & Greek bounds  │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ Layer 2: Orchestration (FastAPI Server - backend/main.py)   │
│  - Session token handshake (/api/handshake)                 │
│  - HMAC constant-time API key verification                  │
│  - In-memory sliding-window rate limiting (30 req/min/IP)   │
│  - clean_types() recursive NaN / Inf serialization cleaner   │
│  - Regex input validation & path-traversal prevention       │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ Layer 3: Execution Engines (Deterministic Python Scripts)   │
│  - yf_helper.py: curl_cffi Chrome TLS session impersonation │
│  - sector_heatmap.py: Concurrently scrapes 21 NSE indices   │
│  - rrg_screener.py: Calculates JdK RS-Ratio & RS-Momentum   │
│  - momentum30_screener.py: NSE live quotes + yf fallback    │
│  - backtest_app_strategies.py: QuantStats tearsheet engine  │
│  - analyze_stock.py: Radar, floor pivots, and options chain │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔒 Security Hardening & Defenses

1. **Session Token Handshake (`/api/handshake`)**:
   - Browser clients make a lightweight initial handshake request to receive a 256-bit cryptographically secure session token (`secrets.token_hex(32)`).
   - The master API key is never committed to GitHub or embedded in static JavaScript files.
2. **Constant-Time Verification**:
   - Direct API calls authenticate with `X-API-Key`.
   - `hmac.compare_digest` prevents side-channel timing attacks.
3. **CORS Isolation**:
   - Restricted strictly to localhost frontend development ports (`8081`, `8082`, `8085`).
4. **Path Traversal Protection**:
   - Tearsheet endpoints enforce `Path(filename).name` to eliminate directory traversal risks (`../`).
5. **Serialization Defense (`clean_types()`)**:
   - Recursively walks dictionaries and arrays to convert NumPy types, `NaN`, and `Infinity` into JSON-compliant values (`0.0`), preventing browser "Failed to Fetch" exceptions.

---

## ⚡ Concurrency & Anti-Rate-Limit Defenses

### Chrome TLS Session Impersonation (`execution/yf_helper.py`)
Yahoo Finance aggressively throttles standard Python HTTP user agents (like `urllib` or `requests`) when scanning hundreds of NSE symbols. Saraswati mitigates this through:
- `get_yf_session()`: Creates thread-local `curl_cffi` sessions configured with Chrome TLS fingerprinting (`impersonate="chrome"`).
- `PatchedFastInfo`: Overrides yfinance descriptor to fetch instant intraday snapshot metrics without heavy HTML parsing.
- Direct v8 JSON Chart API (`/v8/finance/chart/{symbol}`): Bypasses crumb requirements and cookie renewal loops.
- `ThreadPoolExecutor`: Throttles concurrent worker threads to prevent Windows socket buffer exhaustion (`WSAENOBUFS`).
