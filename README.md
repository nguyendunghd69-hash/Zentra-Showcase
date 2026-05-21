<div align="center">

# 🧠 ZENTRA

### *World's First Psychological Performance Dashboard for Traders*

<br>

![Zentra Hero](docs/images/hero_landing.png)

<br>

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-hellozentra.com-00bfa6?style=for-the-badge&labelColor=1a2332)](https://www.hellozentra.com)
[![Status](https://img.shields.io/badge/Status-Production-00bfa6?style=for-the-badge&labelColor=1a2332)](https://www.hellozentra.com)
[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=node.js&logoColor=white&labelColor=1a2332)](https://nodejs.org)
[![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=next.js&logoColor=white&labelColor=1a2332)](https://nextjs.org)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white&labelColor=1a2332)](https://python.org)
[![MongoDB](https://img.shields.io/badge/MongoDB-5.0+-47A248?style=for-the-badge&logo=mongodb&logoColor=white&labelColor=1a2332)](https://mongodb.com)
[![MetaTrader 5](https://img.shields.io/badge/MetaTrader_5-Integrated-FF6D00?style=for-the-badge&labelColor=1a2332)](https://www.metatrader5.com)

<br>

> *"Your biggest risk isn't the setup. It's the state you're in when you take it."*
>
> Zentra detects your psychological state in real time — turning emotions into data, and data into results you can see.

<br>

---

</div>

## 📋 Table of Contents

- [About](#-about)
- [Live Preview](#-live-preview)
- [Key Features](#-key-features)
- [Screenshots](#-screenshots)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Psychological States System](#-psychological-states-system)
- [Team & Credits](#-team--credits)

---

## 🎯 About

**Zentra** is an all-in-one **trading psychology analytics platform** that connects to MetaTrader 5 (MT5) accounts, extracts real-time trade data, and provides deep psychological behavior analysis. Unlike traditional trading journals that only explain mistakes *after* they happen, **Zentra prevents them**.

The platform analyzes your trading patterns to detect:
- 🔴 **Revenge Trading** — emotional trades after losses
- 🟠 **Overtrading** — exceeding your planned trade count
- 🟣 **Hesitation** — missed opportunities due to under-confidence
- 🟢 **Stability** — optimal trading mindset

<div align="center">

### ✨ Journals explain mistakes. Zentra prevents them.

</div>

---

## 🌐 Live Preview

<div align="center">

### 🔗 [**www.hellozentra.com**](https://www.hellozentra.com)

*Deployed on Vercel • 4,900+ Traders Joined*

</div>

---

## ⭐ Key Features

<table>
<tr>
<td width="50%">

### 🧠 Mental Battery
Real-time measurement of your cognitive energy level — shows when you're at your sharpest and when to step back.

### 📊 Plan Control
Track your adherence to trading rules across the week with visual compliance scoring.

### 🎯 Psychological Traits
Multi-axis assessment of Discipline, Impulsiveness, Aggression, Hesitation, and Consistency — all measured in real time.

### 🫁 Zentra Breathwork
Guided breathing exercises designed specifically for traders to reset emotional state before trading.

</td>
<td width="50%">

### 🔥 Revenge Trading Detection
AI-powered detection of emotional revenge trades with incident tracking, time-gap analysis, and historical patterns.

### 📈 Performance Metrics
253+ metrics analyzed including Win Rate, Profit Factor, Sharpe Ratio, Max Drawdown, Expectancy, Recovery Factor.

### 🧭 Behaviour Heatmap
Visualize behavioral intensity across days and time blocks to identify high-risk periods.

### 📉 Psychological Stability Trend
Track psychological stability over time with multi-axis scoring (Revenge Trading, Overtrading, Early Exit, Discipline Score).

</td>
</tr>
</table>

### Additional Features

| Feature | Description |
|---------|-------------|
| 🏆 **Achievements** | Gamification system to reward consistent, disciplined trading behavior |
| 📝 **Coach's Note** | AI-powered coaching notes personalized to your trading patterns |
| 🪪 **Trading Fingerprint** | Unique trader profile built from your behavioral data |
| 🗓️ **Weekly Summary** | Comprehensive weekly performance and psychology reports |
| ⚡ **Performance Window** | Identify your best and worst trading time windows |
| 🛑 **Do Not Trade** | Intelligent boundary system that knows when you should stop |
| ⚠️ **Risk Alert** | Real-time risk warnings based on behavioral patterns |
| 💬 **Motivational Quotes** | Curated trading psychology quotes for mindset reinforcement |
| 🔌 **Multi-Broker Support** | Works with any MT5-compatible broker — no switching required |
| 📱 **Responsive Design** | Beautiful UI on desktop, tablet, and mobile |

---

## 📸 Screenshots

<div align="center">

### Landing Page — Hero Section
*The first thing traders see — clean, premium, and confidence-inspiring*

![Hero Section](docs/images/hero_landing.png)

---

### Vision — "For Every Trader"
*Zentra listens, learns, and helps you stay in control*

![Vision Section](docs/images/vision_section.png)

---

### How Zentra Works
*Revenge trades reduced by 24% — with real-time psychological detection*

![How Works](docs/images/how_works.png)

---

### Features Showcase
*Stability Compass + Performance Metrics — everything at a glance*

![Features](docs/images/features_section.png)

---

### Dashboard Overview
*Your psychological command center — Mental Battery, Breathwork, Plan Control, Traits, and Behavior Heatmap all in one view*

![Dashboard Overview](docs/images/dashboard_overview.png)

---

### Behavioral Analysis
*Revenge Trading Detection, Early Exit tracking, and Overtrading monitoring — with daily breakdown charts*

![Behavioral Analysis](docs/images/behavioral_analysis.png)

---

### MT5 Account & Performance Metrics
*Real-time account data from MetaTrader 5 — balance, equity, leverage, and 253+ trade metrics analyzed*

![MT5 Account](docs/images/mt5_account.png)

---

### Performance Deep Dive
*Win Rate, Profit Factor, Sharpe Ratio, Max Drawdown, Expectancy — powered by live MT5 data*

![Performance Metrics](docs/images/performance_metrics.png)

---

### Trading Plan
*Set and manage your rules — Max Trades/Day, Risk%, Risk-Reward Ratio, Stop-Loss Discipline, and preferred sessions*

![Trading Plan](docs/images/trading_plan.png)

---

### Connect MT5
*One-click MT5 account connection — supports 100+ brokers via MetaTrader 5 API*

![Connect MT5](docs/images/connect_mt5.png)

---

### Pricing
*Transparent, trader-friendly pricing — start for free*

![Pricing](docs/images/pricing_section.png)

</div>

---

## 🏗 Architecture

```
┌──────────────────────────────────────────────┐
│          Frontend (Next.js 15 + React 19)    │
│         Deployed on Vercel (hellozentra.com)  │
│     Tailwind CSS + Framer Motion animations  │
└──────────────────┬───────────────────────────┘
                   │ HTTPS (JWT Auth)
                   ▼
┌──────────────────────────────────────────────┐
│        Backend API (Node.js / Express)       │
│         MongoDB (Mongoose ODM)               │
│     19 Data Models │ 20+ Service Files       │
│     RESTful API (v1 + v2 routes)             │
│     Deployed on Vercel + AWS                 │
└──────────────────┬───────────────────────────┘
                   │ HTTP (API Key Auth)
                   ▼
┌──────────────────────────────────────────────┐
│       MT5 Engine (Python / Flask)            │
│       MetaTrader 5 Python Library            │
│   Behavioral Analyzer │ Data Normalizer      │
│   Broker Discovery │ Connection Validator    │
│       Deployed on Windows VPS                │
└──────────────────────────────────────────────┘
```

---

## 🛠 Tech Stack

<table>
<tr>
<td valign="top" width="33%">

### Frontend
- **Next.js 15** (App Router)
- **React 19** (Client Components)
- **Tailwind CSS** (Custom theme)
- **Framer Motion** (Animations)
- **Supabase** (Auth + Storage)
- **Inter + Figtree** (Typography)

</td>
<td valign="top" width="33%">

### Backend
- **Express.js** 4.17
- **MongoDB** + Mongoose 5.7
- **JWT** + Google OAuth 2.0
- **Joi** (Validation)
- **Swagger** (API Docs)
- **Winston** (Logging)
- **Nodemailer** (Email)

</td>
<td valign="top" width="33%">

### MT5 Engine
- **Python 3.10+**
- **Flask** (API Server)
- **Waitress** (Production WSGI)
- **MetaTrader5** (Trading API)
- **Behavioral Analyzer**
- **Data Normalizer**
- **Broker Discovery**

</td>
</tr>
</table>

### Security
```
Helmet │ XSS-Clean │ Express-Mongo-Sanitize │ Rate Limiting │ CORS │ Joi Validation
```

---

## 🧪 Psychological States System

Zentra identifies **4 core psychological states** that directly impact trading performance:

<table>
<tr>
<td align="center" width="25%">

### 🟢 Stable
Balanced and focused. Optimal state for executing trades.

*"You're in the zone."*

</td>
<td align="center" width="25%">

### 🔴 Overtrading
Exceeding planned frequency. High risk of impulsive decisions.

*"Step back, breathe."*

</td>
<td align="center" width="25%">

### 🟣 Hesitant
Under-confident, missing opportunities. Analysis paralysis.

*"Trust your process."*

</td>
<td align="center" width="25%">

### 🟠 Aggressive
Over-leveraged positions. Emotional risk amplified.

*"Size down, clarity up."*

</td>
</tr>
</table>

Each state is dynamically computed from your real trading data — including trade frequency, gap time between trades, position sizing relative to plan, and win/loss streaks.

---

## 👥 Team & Credits

| Role | Name |
|------|------|
| **Client** | Hamail Paracha |
| **Project Manager** | Viet Anh |
| **Backend Developer** | Dũng |
| **MT5 Engine Developer** | Hoà |

---

<div align="center">

### Built with ❤️ for traders who want to master themselves

**[🌐 hellozentra.com](https://www.hellozentra.com)** • **[📊 Dashboard](https://www.hellozentra.com/dashboard)** • **[💰 Pricing](https://www.hellozentra.com/pricing)**

---

*© 2025 - 2026 Zentra. All Rights Reserved.*

*This is the public showcase repository. Source code is maintained in a private repository.*

</div>
