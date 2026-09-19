# 📐 Technical Screeners & Mathematical Criteria

Saraswati Stock Analyzer incorporates rigorous, rule-based screening algorithms grounded in institutional trading literature (Mark Minervini, Stan Weinstein, and Anthony Saliba).

---

## 1. 📐 Minervini Volatility Contraction Pattern (VCP) & Trend Template

### Concept & Philosophy
Developed by 2-time U.S. Investing Champion Mark Minervini, the VCP identifies institutional accumulation before high-velocity breakouts. A valid VCP exhibits diminishing volatility across consecutive contractions (e.g. 20% pullback $\to$ 10% pullback $\to$ 4% pullback) on contracting volume.

### Mathematical & Algorithmic Rules
1. **Minimum History**: Requires at least 252 daily bars (1 full trading year).
2. **Stage 2 Uptrend Rules**:
   - $\text{Price} > \text{SMA}_{150} > \text{SMA}_{200}$
   - $\text{SMA}_{50} > \text{SMA}_{150}$
   - $\text{SMA}_{200}$ trending upward for at least 20 consecutive sessions.
3. **52-Week Proximity**:
   - Current Price $\ge 1.30 \times \text{52-Week Low}$ (at least 30% above 52-week low).
   - Current Price within $25\%$ of 52-Week High.
4. **Volatility Contraction**:
   - Tight handle contraction with depth $\le 10\%$ over the final pivot.

---

## 2. 🔥 Episodic Pivot (EP) Scanner

### Concept
An Episodic Pivot is an explosive momentum burst triggered by fundamental catalysts (earnings surprises, major contract wins, or institutional accumulation).

### Algorithmic Rules
1. **Gap-Up Magnitude**: $\ge 6.5\%$ open gap above previous close.
2. **Volume Explosion**: Relative Volume ($\text{RVOL}$) $\ge 2.0\times$ the 50-day average volume.
3. **Structural Support**: Price must be trading above its rising 50-day and 200-day simple moving averages.
4. **52-Week Proximity**: Within $30\%$ of the 52-week high to avoid low-conviction dead-cat bounces.

---

## 3. 🚩 Perfect Flag Pattern Scanner

### Concept
A classic high-tight or bull flag continuation pattern representing a pause in a powerful momentum move.

### Algorithmic Rules
1. **Flagpole Momentum**: Preceding flagpole gain of at least $15\%$ over 10–20 bars.
2. **Flagpole Quality**: Linear regression determination coefficient $R^2 > 0.80$ to confirm an orderly, steady trend.
3. **Pullback Depth**: Pullback must not exceed $15\%$ from the flagpole peak.
4. **Volume Contraction**: Volume during the flag consolidation must decline below the 20-day average volume.

---

## 4. ⚡ Multi-Timeframe RSI Momentum Screener

### Concept
RSI momentum alignment across daily, weekly, and monthly timeframes confirms multi-quarter institutional sponsorship.

### Algorithmic Rules
1. **Monthly RSI (14)**: $> 60$ (Macro multi-year bullish regime).
2. **Weekly RSI (14)**: $> 60$ (Intermediate cyclical uptrend).
3. **Daily RSI (14)**: Strictly between $55 \text{ and } 65$ (Optimal pullback buy zone before momentum acceleration).

---

## 5. 📡 Golden Cross / Death Cross Scanner

### Concept
Moving average crossover detection to identify structural shifts in intermediate-to-long-term trend direction.

### Algorithmic Rules
- **Golden Cross**: $\text{SMA}_{50}$ crosses strictly above $\text{SMA}_{200}$ within the last 7 trading sessions.
- **Death Cross**: $\text{SMA}_{50}$ crosses strictly below $\text{SMA}_{200}$ within the last 7 trading sessions.
