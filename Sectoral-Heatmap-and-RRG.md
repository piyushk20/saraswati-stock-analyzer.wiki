# 🗺️ Sectoral Heatmap & Relative Rotation Graph (RRG)

Sector rotation is the primary driver of outperformance in the Indian stock market. Saraswati provides two complementary tools for identifying sector leadership: the **Sectoral Heat Map** and the **Relative Rotation Graph (RRG)**.

---

## 1. 🗺️ Sectoral Heat Map

### Universe Coverage
Tracks all **21 NSE Sectoral & Thematic Indices**:
- Nifty FMCG (`^CNXFMCG`)
- Nifty PSU Bank (`^CNXPSUBANK`)
- Nifty Realty (`^CNXREALTY`)
- Nifty Bank (`^NSEBANK`)
- Nifty Private Bank (`NIFTY_PVT_BANK.NS`)
- Nifty Financial Services (`NIFTY_FIN_SERVICE.NS`)
- Nifty Media (`^CNXMEDIA`)
- Nifty Oil & Gas (`NIFTY_OIL_AND_GAS.NS`)
- Nifty Metal (`^CNXMETAL`)
- Nifty Auto (`^CNXAUTO`)
- Nifty Consumer Durables (`NIFTY_CONSR_DURBL.NS`)
- Nifty Pharma (`^CNXPHARMA`)
- Nifty IT (`^CNXIT`)
- Nifty Healthcare (`NIFTY_HEALTHCARE.NS`)
- Nifty Energy (`^CNXENERGY`)
- Nifty Infra (`^CNXINFRA`)
- Nifty PSE (`^CNXPSE`)
- Nifty India Consumption (`^CNXCONSUM`)
- Nifty Services Sector (`^CNXSERVICE`)

### Multi-Timeframe Configurations
| Timeframe | Data Range | Bar Interval | Target Points |
| :--- | :--- | :--- | :--- |
| **Day** | 1 day | 5 minutes | 50 points |
| **1W** | 5 days | 15 minutes | 50 points |
| **1M** | 1 month | 1 hour | 45 points |
| **3M** | 3 months | 1 hour | 50 points |
| **6M** | 6 months | 1 hour | 50 points |
| **1Y** | 1 year | 1 hour | 50 points |

---

## 2. 🌀 Relative Rotation Graph (RRG)

### Mathematical Foundation (Julius de Kempenaer Model)
RRG analyzes the relative strength and momentum of an asset compared to a benchmark index (e.g. NIFTY 50 or NIFTY 500):

1. **Price Relative ($\text{PR}$)**:
   $$\text{PR}_t = \frac{\text{Price}_{\text{Asset}, t}}{\text{Price}_{\text{Benchmark}, t}}$$

2. **RS-Ratio (Trend)**:
   $$\text{RS-Ratio}_t = 100 \times \left( \frac{\text{PR}_t}{\text{SMA}_{n}(\text{PR}_t)} \right)$$
   *(Default $n = 10$ sessions)*

3. **RS-Momentum (Velocity)**:
   $$\text{RS-Momentum}_t = 100 + \left( \frac{\text{RS-Ratio}_t - \text{RS-Ratio}_{t-m}}{\text{RS-Ratio}_{t-m}} \times 100 \right)$$
   *(Default $m = 4$ sessions)*

### Four Quadrants of the Rotation Cycle

```text
                  RS-Momentum > 100
                         ▲
           IMPROVING     │     LEADING
     (Weak Trend, Accel) │ (Strong Trend, Accel)
                         │
◀────────────────────────┼────────────────────────▶ RS-Ratio > 100
                         │
            LAGGING      │    WEAKENING
     (Weak Trend, Decel) │ (Strong Trend, Decel)
                         ▼
                  RS-Momentum < 100
```

- **Leading Quadrant (Top Right)**: Outperforming the market with accelerating momentum. Prime candidates for long positions.
- **Weakening Quadrant (Bottom Right)**: Still outperforming over the medium term, but momentum is fading. Candidates for profit-taking or trailing stops.
- **Lagging Quadrant (Bottom Left)**: Underperforming the market with negative momentum. Avoid or hedge.
- **Improving Quadrant (Top Left)**: Still lagging in overall trend, but momentum has turned sharply positive. Early turnaround opportunities.
