<div align="center">

# 🔮 Fractal Nexus v3

### An Institutional-Grade, Multi-Confluence Trading Indicator for TradingView

[![Pine Script](https://img.shields.io/badge/Pine_Script-v6-blue?style=for-the-badge&logo=tradingview&logoColor=white)](https://www.tradingview.com/pine-script-docs/)
[![TradingView](https://img.shields.io/badge/Platform-TradingView-1D9BF0?style=for-the-badge&logo=tradingview&logoColor=white)](https://www.tradingview.com)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

*A professional-grade Pine Script v6 indicator that fuses adaptive trend engines, Smart Money Concepts, multi-timeframe confluence, and dynamic risk management into a single, configurable overlay.*

---

</div>

## 📋 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Installation](#installation)
- [Configuration Guide](#configuration-guide)
- [Signal Logic](#signal-logic)
- [Smart Money Concepts](#smart-money-concepts)
- [Risk Management](#risk-management)
- [Alert System](#alert-system)
- [Screenshots](#screenshots)
- [Contributing](#contributing)
- [License](#license)

---

## 🧠 Overview

**Fractal Nexus** is not a simple moving-average crossover indicator — it's a full **confluence-based decision engine** designed for serious traders. It combines **11+ independent analytical modules** into a unified scoring system that rates every potential trade on a 0–100% confidence scale before displaying it on your chart.

> **Philosophy:** No single indicator works in isolation. Fractal Nexus requires *multiple independent confirmations* before generating a signal — dramatically reducing false signals and noise.

### Who Is This For?

- **Intraday & Swing Traders** who trade crypto, forex, or equities
- **Smart Money / ICT-style traders** who want automated BOS, CHoCH, FVG, and Order Block detection
- **Systematic traders** who need quantifiable confidence scores for every entry
- **Risk-conscious traders** who want built-in SL/TP/trailing-stop management

---

## ✨ Key Features

| Module | Description |
|--------|-------------|
| ⚙️ **Adaptive Trend Engine** | Volatility-responsive SuperTrend with dynamic ATR multiplier — auto-tightens in low-vol, auto-widens in high-vol environments |
| 🔗 **Multi-Timeframe Sync** | Aligns 5m / 15m / 1H / 4H / Daily SuperTrend directions before signaling |
| 🎯 **Confluence Scoring** | Weighted scoring across RSI, ADX, MACD, Volume, VWAP, Choppiness → 0–100% confidence per signal |
| 🏦 **Smart Money Concepts** | BOS/CHoCH detection, Fair Value Gaps, Order Blocks, Liquidity Sweeps, RSI Divergence |
| 🛡️ **Risk Management** | Dynamic SL (swing + ATR-clamped), configurable R:R (1:1 to 1:3), multi-TP levels, ATR trailing stop |
| 🕯️ **Candle Patterns** | Auto-detects Doji, Hammer/Pin Bar, Shooting Star, Bullish/Bearish Engulfing |
| 🕐 **Session Kill Zones** | London, New York, Asia session filtering with background highlighting |
| 🎨 **Market Regime** | Background coloring for Bull Trend / Bear Trend / Ranging / Momentum Shift states |
| 🌊 **Choppiness Filter** | Suppresses all signals during ranging/choppy markets using the Choppiness Index |
| 📊 **Win Rate Tracker** | Tracks historical signal outcomes (wins/losses) to TP and SL levels |
| 🔔 **10 Alert Conditions** | Granular alerts for every event type — BUY, SELL, BOS, CHoCH, Divergence, Sweeps, and more |

---

## 🏗️ Architecture

The indicator follows a layered pipeline architecture:

```
┌─────────────────────────────────────────────────────────────────┐
│                     DATA LAYER                                  │
│  Multi-timeframe price data (1m, 5m, 15m, 1H, 4H, Daily)       │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                   CALCULATION LAYER                              │
│  ATR (dynamic) │ SuperTrend │ EMA │ RSI │ ADX │ MACD │ VWAP    │
│  Volume SMA │ Choppiness Index │ Momentum                       │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                   STRUCTURE LAYER                                │
│  Swing Pivot Detection → BOS / CHoCH → FVG → Order Blocks      │
│  Liquidity Sweep Detection → RSI Divergence                     │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                 CONFLUENCE ENGINE                                │
│  Weighted score:  HTF Sync (20%) + RSI (15%) + ADX (15%)        │
│  + MACD (15%) + Volume (15%) + VWAP (10%) + Choppiness (10%)    │
│  → Bull/Bear confidence 0–100%                                  │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                  SIGNAL FILTER                                   │
│  Trend change + EMA position + valid candle body + RSI guard    │
│  + MTF alignment + kill zone + chop filter + min confidence     │
│  + no-repeat logic                                              │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                 OUTPUT LAYER                                     │
│  BUY/SELL labels with confidence % │ SL/TP/Multi-TP lines       │
│  Trailing stop │ Regime background │ SMC annotations │ Alerts   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🚀 Installation

### Step 1: Open TradingView Pine Script Editor
1. Go to [TradingView](https://www.tradingview.com) and open any chart
2. Click the **Pine Editor** tab at the bottom of the screen

### Step 2: Add the Script
1. Click **Open** → **New blank indicator**
2. Delete the default code
3. Copy and paste the entire contents of [`fractal_nexus.pine`](fractal_nexus.pine)
4. Click **Save** and name it `Fractal Nexus v3`

### Step 3: Add to Chart
1. Click **Add to chart** in the Pine Editor
2. The indicator will overlay on your chart immediately
3. Click the ⚙️ gear icon to customize settings

---

## ⚙️ Configuration Guide

Fractal Nexus has **12 configuration groups** — all accessible from the indicator settings panel:

### 1. Trend Engine
| Parameter | Default | Description |
|-----------|---------|-------------|
| ATR Period | 10 | Lookback for ATR calculation |
| Base ATR Multiplier | 2.0 | SuperTrend sensitivity |
| Slow EMA (Baseline) | 50 | Trend direction baseline |
| Fast EMA | 21 | Short-term momentum |
| Dynamic Volatility-Adaptive ATR | ✅ | Auto-adjusts based on relative volatility |
| Adaptation Sensitivity | 1.0 | How aggressively ATR adapts (0.1–2.0) |

### 2. Multi-Timeframe Sync
| Parameter | Default | Description |
|-----------|---------|-------------|
| Enable MTF Sync | ✅ | Requires 1H + 15m + 5m alignment |
| Show 4H/1H/15M/5M Lines | ❌ | Optional SuperTrend overlays per timeframe |

### 3. Confluence Filters
All filters are independently toggleable: **RSI**, **ADX**, **MACD**, **Volume**, **VWAP**, **Choppiness Index**

### 4. Risk Management
| Parameter | Default | Description |
|-----------|---------|-------------|
| Risk:Reward | 1:2 | Options: 1:1, 1:1.5, 1:2, 1:3 |
| SL ATR Multiplier | 1.5 | Base stop distance |
| Max SL ATR Multiplier | 3.0 | Prevents excessively wide stops |
| Swing Lookback | 5 | Candles to find swing highs/lows |
| ATR Trailing Stop | ✅ | Dynamic trailing stop |
| Multi-TP Levels | ✅ | Shows TP1 (1R), TP2 (1.5R), TP3 (full R:R) |

### 5. Signal Confidence
| Parameter | Default | Description |
|-----------|---------|-------------|
| Min Confidence % | 60 | Signals below this are suppressed |
| Disable Repeating Signals | ✅ | No consecutive same-direction signals |

---

## 📡 Signal Logic

### Entry Conditions (ALL must be true)

**For a BUY signal:**
1. ✅ SuperTrend flips bullish (trend change detected)
2. ✅ Close is above Baseline EMA (50)
3. ✅ Valid bull candle body (body > 30% of range, close > open)
4. ✅ RSI is below 75 (not overbought/exhausted)
5. ✅ Multi-timeframe alignment (1H + 15m + 5m all bullish)
6. ✅ All enabled confluence filters pass
7. ✅ Confluence confidence score ≥ minimum threshold
8. ✅ Not a repeat of the previous signal direction

**For a SELL signal:** Mirror logic with bearish conditions.

### Confidence Scoring Weights

```
HTF Alignment    ████████████████████  20%
RSI Filter       ███████████████       15%
ADX Filter       ███████████████       15%
MACD Filter      ███████████████       15%
Volume Filter    ███████████████       15%
VWAP Position    ██████████            10%
Choppiness       ██████████            10%
```

---

## 🏦 Smart Money Concepts

### Break of Structure (BOS) & Change of Character (CHoCH)
- **BOS** — Price breaks a swing high/low *in the direction of the existing trend* (trend continuation)
- **CHoCH** — Price breaks a swing high/low *against the existing trend* (potential reversal)
- Uses configurable pivot lookback (default: 10 bars left/right)

### Fair Value Gaps (FVG)
- Detects 3-candle imbalances where `low[0] > high[2]` (bullish) or `high[0] < low[2]` (bearish)
- Only shown when aligned with current SuperTrend direction

### Order Blocks (OB)
- Identifies the **last opposing candle before an impulse move**
- Requires configurable consecutive impulse candles (default: 3)
- Highlights institutional entry zones on the chart

### Liquidity Sweeps
- Detects **stop hunts** — price wicks past a swing level but closes back inside
- Requires wick > 50% of body size to filter noise

### RSI Divergence
- Regular bullish divergence: price makes lower low, RSI makes higher low
- Regular bearish divergence: price makes higher high, RSI makes lower high

---

## 🛡️ Risk Management

### Stop Loss Strategy
Fractal Nexus uses a **hybrid SL approach**:
1. Start with the nearest swing low/high
2. Clamp by maximum ATR distance (prevents excessively wide stops)
3. Ensure minimum 1×ATR distance (prevents noise-outs)

```
Final SL = clamp(swingLevel, entry ± 1×ATR, entry ± maxATR×mult)
```

### Take Profit Levels
When Multi-TP is enabled:
- **TP1** = 1.0 × Risk (1:1)
- **TP2** = 1.5 × Risk (1:1.5)
- **TP3** = Full R:R ratio (1:2 or 1:3)

### ATR Trailing Stop
- Ratchets in the direction of the trade
- Never moves against you
- Auto-exits when price crosses the trailing level

---

## 🔔 Alert System

Fractal Nexus provides **10 configurable alert conditions**:

| Alert | Trigger |
|-------|---------|
| 🟢 BUY Signal | Any valid buy signal |
| 🔴 SELL Signal | Any valid sell signal |
| 🟢🟢 High Confidence BUY | Buy with ≥80% confidence |
| 🔴🔴 High Confidence SELL | Sell with ≥80% confidence |
| ⚡ Break of Structure | BOS detected (bull or bear) |
| 🔄 Change of Character | CHoCH detected |
| ⚠️ RSI Divergence | Bullish or bearish divergence |
| 💧 Liquidity Sweep | Stop hunt detected |
| 🏦 Order Block | Institutional OB formed |
| 🕯️ Engulfing Pattern | Bullish or bearish engulfing |

### Setting Up Alerts
1. Right-click the indicator on your chart → **Add alert**
2. Select **Fractal Nexus v3** as the condition
3. Choose the specific alert type
4. Configure notification method (popup, email, webhook, app)

---

## 📸 Screenshots

> *Add your own chart screenshots here to showcase the indicator in action.*

<!-- 
Example:
![Buy Signal Example](screenshots/buy_signal.png)
![Smart Money Concepts](screenshots/smc_annotations.png) 
-->

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| **Pine Script v6** | TradingView's latest scripting language |
| **TradingView Platform** | Charting and execution environment |
| **Multi-Timeframe Security Calls** | Cross-timeframe data aggregation |
| **Custom ADX Implementation** | Manual DI+/DI-/ADX calculation (no built-in dependency) |

---

## 📁 Project Structure

```
Fractal-Nexus/
├── fractal_nexus.pine    # Main indicator source code (729 lines)
└── README.md             # This file
```

---

## 🤝 Contributing

Contributions are welcome! If you'd like to improve Fractal Nexus:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/your-feature`)
3. **Commit** your changes (`git commit -m 'Add: your feature description'`)
4. **Push** to the branch (`git push origin feature/your-feature`)
5. **Open** a Pull Request

### Ideas for Contribution
- Add support for additional candle patterns (Morning Star, Evening Star, etc.)
- Implement automated backtesting statistics
- Add Fibonacci retracement level detection
- Create preset configurations for different asset classes
- Add support for options flow / open interest data

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<div align="center">

**Built with 🧠 by [Vijay](https://github.com/Vijay-2005sri)**

*IIT (ISM) Dhanbad*

⭐ **Star this repo if you found it useful!** ⭐

</div>
