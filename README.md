# 🐚 ScallopScan

**Real-time Perpetual Futures Signal Dashboard** | Built on Fabio Valentini Scalping Method

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Visit%20Now-00d4ff?style=for-the-badge&logo=internet-explorer)](https://scallopscan.pages.dev)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)](README.md)

---

## 📖 About ScallopScan

ScallopScan is a **professional-grade real-time signal scanner** for Binance Perpetual Futures trading. It scans 100 trading pairs every 30 seconds and delivers high-probability entry signals based on the proven Fabio Valentini scalping methodology.

✨ **Key Highlights:**
- 🔓 **No Login Required** — Access instantly from any device
- 📱 **Works Everywhere** — Browser-based + PWA installable
- ⚡ **Real-time Scanning** — 100 pairs every 30 seconds
- 🎯 **Precise Signals** — Entry zones, TP1/TP2/TP3, SL with max 1% risk
- 🧠 **Smart Filters** — Market structure, volume confirmation, momentum alignment

---

## ✨ Core Features

### 📡 **Advanced Scanner**
- Scans **100 Binance Perpetual Futures pairs** in real-time
- **Signal Types:** LONG | SHORT | OVERBOUGHT | OVERSOLD | NEUTRAL | WAIT
- **7 Technical Indicators:** RSI · EMA 9/21 · Volume Delta · ATR · Volume Profile · Market State · Market Structure
- **11 Timeframes:** 1m, 3m, 5m, 15m, 30m, 1h, 2h, 4h, 1d, 1w, 1M
- **Smart Entry Zones** → TP1/TP2/TP3 targets with Volume Profile alignment
- **Volatility-Based Max Leverage** calculator per pair

### 🎯 **Scallop Hunter (Sniper Engine)**
- EMA crossover + RSI zone confirmation
- ATR-based Stop Loss & Take Profit calculation
- Market structure filter (only trades trend direction)
- Confidence scoring per setup
- Full position management with max leverage

### 🕐 **Market Sessions Tracker**
- **4 Major Sessions:** Sydney · Tokyo · London · New York
- Live session countdowns & overlap detection
- 24-hour UTC timeline visualization
- Perfect for session-based strategy optimization

### 📊 **Market Sentiment Gauge**
- Global sentiment across **top 10 trading pairs**
- **3 Timeframes:** 4H, Daily, Weekly analysis
- **9 Indicators:** RSI, Stochastic, CCI, Bull/Bear Power, MA, Bollinger Bands, Supertrend, Linear Regression, Market Structure
- Visual gauge meter with indicator breakdown

### ✈️ **Telegram Alerts**
- Real-time LONG/SHORT signals → your personal Telegram bot
- **Complete signal details:** Entry zone, SL, TP1/TP2/TP3, Max Leverage, Market Structure, Reasoning
- Signal expiry notifications (after 3 candles)
- Separate feeds for Scanner vs Scallop Hunter

### 📈 **Daily Compounding Tracker**
- Date-based profit targets ($1 on day 1 → $15 on day 15, etc.)
- Win/loss logging with equity curve visualization
- Max recommended open pairs based on current balance
- Data persists in browser (localStorage)

### 🎵 **Background Music Player**
- Integrated YouTube playlist player (mini widget)
- Auto-minimizes when not in use
- Auto-plays after first interaction

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React 18 (CDN) + Babel Standalone |
| **Styling** | Pure CSS + CSS Variables |
| **Data** | Binance Futures Public API |
| **PWA** | Service Worker + Web App Manifest |
| **Hosting** | Cloudflare Pages |
| **Alerts** | Telegram Bot API |

**Architecture:** Single-file design — entire app in `index.html`. **No build system, no npm, no dependencies.** Deploy with just a ZIP upload.

---

## 🚀 Quick Start & Deployment

### Option 1: Cloudflare Pages (Recommended) ⭐

```bash
1. Fork or clone this repository
2. Connect to Cloudflare Pages
3. Set build command: (leave empty)
4. Set output directory: /
5. Deploy ✅
```

### Option 2: Manual Upload

```bash
1. Download ZIP from releases
2. Extract folder
3. Upload to Cloudflare Pages → Upload Assets
4. Done ✅
```

### Option 3: Local Testing

```bash
# Simply open in browser:
open index.html

# Or use a simple server:
python -m http.server 8000
# Then visit: http://localhost:8000/app/
```

---

## 📁 Project Structure

```
scallopscan/
├── index.html              # Landing page + entry point
├── app/
│   ├── index.html          # Main trading dashboard (React)
│   ├── sw.js               # Service Worker (PWA offline support)
│   ├── manifest.json       # PWA manifest
│   ├── icon-192.png        # App icon (small)
│   └── icon-512.png        # App icon (large)
├── SIM/                    # Trading Simulator (upcoming)
│   ├── index.html
│   ├── script.js
│   └── config.json
├── _redirects              # Cloudflare Pages routing
└── README.md
```

---

## 📖 How to Read Signals

### Signal Fields Explained

| Field | Meaning | Action |
|-------|---------|--------|
| **ENTRY ZONE** | Price range for your limit order | Place order anywhere in range |
| **TP1** | First target (RR 1:1) | Close 30–50%, move SL to breakeven |
| **TP2** | Second target (RR 1:2) | Volume Profile HVN or R:R 1:2, close 30–40% |
| **TP3** | Extended target (RR 1:3) | Final target, trail SL aggressively |
| **SL** | Stop Loss (max 1% from entry) | Risk management per position |
| **MAX LEV** | Suggested max leverage | Based on ATR + volume profile |
| **STRUCTURE** | Market trend context | HH+HL = uptrend, LH+LL = downtrend |

### Signal Validity Rules ⏰

✅ **Signal is valid for 3 candles** from appearance  
❌ **Signal expires if:**  
- Price moves >0.5% past entry zone  
- 3 candles pass without fill  
- Market structure breaks

### 🔥 Best Setups

**Double Confirmation = Highest Probability**

Look for pairs where **BOTH** Scanner AND Scallop Hunter agree on the same direction → Much stronger signal!

---

## ⚡ The Fabio Valentini Method

ScallopScan is engineered around this proven scalping framework:

1. **Only trade IMBALANCE market state** (trending, not ranging)
2. **EMA9 must cross EMA21** before entry confirmation
3. **RSI confirmation:** 50–75 for LONG, 25–50 for SHORT
4. **Volume Delta agreement** with signal direction
5. **Market Structure filter:** HH/HL for LONG, LH/LL for SHORT (final gate)

**Result:** High-probability entries with defined risk & reward.

---

## 🔔 Telegram Setup (2 Minutes)

1. **Open Telegram** → Search `@BotFather`
2. **Create bot:** `/newbot` → Name it → Get **Bot Token**
3. **Get Chat ID:** Search `@userinfobot` → `/start` → Copy your ID
4. **In ScallopScan:** Click ✈ button → Enter Token + Chat ID → Save
5. **Install PWA** for best background performance (recommended)

Now you'll get **real-time alerts** when signals appear!

---

## ⚠️ Important Disclaimer

**ScallopScan is for analysis reference only. NOT financial advice.**

- Trading perpetual futures carries **significant risk of loss**
- Always use proper **risk management** (stop losses, position sizing)
- Past signal performance ≠ future results
- You are solely responsible for your trading decisions
- Start with **small positions** and paper trading

**Trade responsibly. Risk only what you can afford to lose.**

---

## 📊 Performance & Updates

- **Last Updated:** 2026-04-11 12:37:14  
- **Status:** Active development
- **Next Features:** Trading Simulator (SIM), Advanced backtester, Strategy customization

---

## 📜 License

MIT License — See [LICENSE](LICENSE) for details.

You're free to fork, modify, and use for personal/commercial projects.

---

## 🤝 Support & Community

- 🐛 **Found a bug?** Open an issue
- 💡 **Have an idea?** Create a discussion
- ⭐ **Like the project?** Star the repo!

---

<div align="center">

### Built with 🐚 by ScallopScan Team

*"Our duty is to fight as hard and as fiercely as we can — but never be too certain of our own efforts. Whether we succeed or fail, it is the universe that decides."* — **The Law of the Universe**

[**🚀 Launch Live Demo**](https://scallopscan.pages.dev) · [📚 Documentation](README.md) · [📧 Contact](mailto:contact@scallopscan.dev)

</div>