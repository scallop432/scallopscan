🐚 ScallopScan
Real-time Perpetual Futures Signal Dashboard
scallop do your magic 🪄 


📡 What is ScallopScan?
ScallopScan is a real-time signal scanner for Binance Perpetual Futures — built on the Fabio Valentini scalping method. It scans 100 pairs every 30 seconds and surfaces high-probability LONG and SHORT setups using a multi-indicator engine with market structure analysis.

No login required. No installation. Works on any device. Installable as a PWA.


✨ Features
◈ Scanner
Scans 100 Binance Perpetual Futures pairs in real-time
Signals: LONG SHORT OVERBOUGHT OVERSOLD NEUTRAL WAIT
Indicators: RSI · EMA 9/21 · Volume Delta · ATR · Volume Profile
Market State detection: IMBALANCE vs BALANCE
Market Structure: HH+HL · LH+LL · SIDEWAYS · VOLATILE
Entry zone (not a single price) · TP1 / TP2 / TP3 · SL (max 1%)
Max Leverage calculator based on volatility + volume
Timeframes: 1m · 3m · 5m · 15m · 30m · 1h · 2h · 4h · 1d · 1w · 1M


🎯 Scallop Hunter
Sniper entry engine with EMA crossover + RSI zone + ATR-based SL/TP
Confidence score per setup
Market structure filter — only trades in trend direction
Full TP1 / TP2 (Volume Profile HVN) / TP3 per setup
Max Leverage per pair


🕐 Market Sessions
Sydney · Tokyo · London · New York session tracker
Live countdowns + overlap detection
24-hour UTC timeline visualization


📡 Market Sentiment
Global sentiment across top 10 pairs
3 timeframes: 4H · Daily · Weekly
9 indicators: RSI · Stochastic · CCI · Bull Bear Power · MA · BB · Supertrend · Linear Regression · Market Structure
Gauge meter + indicator bars per timeframe


✈️ Telegram Alerts
Real-time LONG/SHORT alerts to your personal Telegram bot
Full signal detail: entry zone, SL, TP1/TP2/TP3, max leverage, structure, reasoning
Signal expiry notification after 3 candles
Separate alerts for Scanner and Scallop Hunter


🎵 Background Music
YouTube playlist player (mini, auto-minimize)
Auto-plays after first user interaction


📊 Daily Compounding Tracker
Date-based profit targets ($1 on day 1, $15 on day 15...)
Win/loss logging with equity curve
Max recommended open pairs based on balance
Persists in localStorage


🛠 Tech Stack
Layer
Technology
Frontend
React 18 (via CDN) + Babel Standalone
Styling
Pure CSS with CSS Variables
Data
Binance Futures Public API
PWA
Service Worker + Web App Manifest
Hosting
Cloudflare Pages
Alerts
Telegram Bot API
Single-file architecture — entire app lives in index.html. No build system, no npm, no dependencies to install. Deploy by uploading a ZIP.


🚀 Deployment
Cloudflare Pages (recommended)
Fork or clone this repository
Connect to Cloudflare Pages
Set build command: (none)
Set output directory: /
Deploy ✅
Manual Upload
Download ZIP from releases
Extract and upload folder to Cloudflare Pages → Upload Assets
Done ✅


📁 Project Structure
scallopscan/
├── index.html          # Landing page
├── app/
│   ├── index.html      # Main dashboard (React app)
│   ├── sw.js           # Service Worker (PWA)
│   ├── manifest.json   # PWA manifest
│   ├── icon-192.png    # App icon
│   └── icon-512.png    # App icon
├── _redirects          # Cloudflare Pages routing
└── README.md
📖 How To Use
Reading Signals
Field
Description
ENTRY ZONE
Place limit order anywhere in this range
TP1
First target — RR 1:1. Close 30–50%, move SL to breakeven
TP2
Second target — Volume Profile HVN or RR 1:2. Close 30–40%
TP3
Extended target — RR 1:3. Trail SL aggressively
SL
Stop Loss — max 1% from entry (leverage-safe)
MAX LEV
Suggested maximum leverage based on ATR + volume
STRUCTURE
Market structure context (HH+HL = uptrend)
Signal Validity
Signal is valid for 3 candles from the time it appears
If price moves >0.5% past entry zone → cancel order, signal expired
If 3 candles pass without fill → cancel order, wait for next signal
Best Setups
For highest probability, look for pairs where both Scanner AND Scallop Hunter agree on the same direction. Double confirmation = stronger setup.


⚡ Fabio Valentini Method
ScallopScan is based on the Fabio Valentini scalping method for perpetual futures:
Only trade IMBALANCE market state (trending conditions)
EMA9 must cross EMA21 before entry
RSI must confirm direction (50–75 for LONG, 25–50 for SHORT)
Volume Delta must agree with signal direction
Market Structure (HH/HL for LONG, LH/LL for SHORT) as final filter


🔔 Telegram Setup
Open Telegram → search @BotFather → /newbot
Copy the Bot Token
Get your Chat ID via @userinfobot
In ScallopScan → click ✈ button → enter Token + Chat ID → Save
Install the PWA for best background performance


⚠️ Disclaimer
ScallopScan is for analysis reference only. Not financial advice. Trading perpetual futures involves significant risk of loss. Always use proper risk management. Past signal performance does not guarantee future results.


📜 License
MIT License — see LICENSE for details.
�
ScallopScan · Built with 🐚 · Live Demo 

"Our duty is to fight as hard and as fiercely as we can — but never be too certain of our own efforts. Whether we succeed or fail, it is the universe that decides." 
— The Law of the Universe
