<div align="center">

# 📊 Portfolio Intelligence
### *Robo Advisor — Frontend Preview*

<br>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

<br>

> ⚠️ **Work in Progress** — What you see here is the completed frontend design.  
> The backend (Python, Pandas, and more) is currently in development.

<br>

[![Made for beginners](https://img.shields.io/badge/Designed%20for-Beginners%20to%20Intermediate-1C604F?style=flat-square)](.)
[![Countries](https://img.shields.io/badge/Supports-🍁%20Canada%20%7C%20🇺🇸%20United%20States-2472A4?style=flat-square)](.)
[![Status](https://img.shields.io/badge/Status-Frontend%20Complete%20%7C%20Backend%20In%20Progress-orange?style=flat-square)](.)

</div>

---

## 🚧 Project Status

This repository currently contains the **fully designed and functional frontend**. The app profiles your risk tolerance, constructs an optimized ETF portfolio, and visualizes it with simulations and stress tests — all running client-side.

The **backend is still in development** and will be built using:

- 🐍 **Python** — core backend logic and API
- 🐼 **Pandas** — data processing and portfolio calculations
- More tools to be added as the backend takes shape

Once connected, the backend will power real data pipelines and deeper portfolio analytics behind the UI you see today.

---

## 🎯 Who Is This For?

This tool is designed for **anyone curious about investing** — beginners and intermediate investors alike. No finance degree, no brokerage account, no prior knowledge needed.

The idea is simple: answer a few questions, and the app builds you a real portfolio and shows you exactly what it looks like — the allocation, the projected growth, how it would have held up in a market crash, and which accounts to put it in. It's not a course or a lecture — it's about giving people a clear, visual sense of what a portfolio actually is and how all the pieces fit together, so investing feels less intimidating and more concrete.

- *What does a Conservative vs. Aggressive portfolio actually look like?*
- *How does a longer time horizon change the numbers?*
- *What would this allocation have lost in 2008?*

No money on the line. Just a clean, visual way to get a real feel for how portfolios are constructed.

---

## ✨ Features at a Glance

<table>
<tr>
<td width="50%">

### 🧠 Risk Profiling Quiz
6-question assessment covering your goals, loss tolerance, time horizon, savings rate, involvement preference, and experience level. Maps you to one of five investor profiles.

</td>
<td width="50%">

### 📐 Modern Portfolio Theory
Allocations built using **Markowitz Mean-Variance Optimization** across an 8-asset universe with a full **8×8 covariance matrix** from historical correlations.

</td>
</tr>
<tr>
<td width="50%">

### 🎲 Monte Carlo Simulation
**600 simulation paths** via Box-Muller transform, visualized as an animated SVG fan chart showing your median outcome and confidence intervals.

</td>
<td width="50%">

### 📉 Historical Stress Testing
See how your portfolio would survive real crashes — 2008 Financial Crisis, COVID-19, Dot-Com Bust, 2022 Rate Shock, and Black Monday.

</td>
</tr>
<tr>
<td width="50%">

### 🏦 Tax Account Guidance
Personalized account order (TFSA → FHSA → RRSP for Canada, Roth IRA → 401k for US) with 2024 contribution limits and asset location optimization.

</td>
<td width="50%">

### 🌍 Dual Country Support
Full support for 🍁 **Canada (CAD)** and 🇺🇸 **United States (USD)** — each with their own ETF universe, benchmark index, risk-free rate, and tax rules.

</td>
</tr>
</table>

---

## 🤖 AI Stock Analyzer

One of the standout features of Portfolio Intelligence is the built-in **Stock Analyzer** — accessible directly from the app via its own dedicated section.

Type in any stock that comes to mind, and the AI will analyze it for you — pulling in information about the company, its recent performance, and what analysts are saying — then generate an **estimated target price** based on all of that combined.

It's designed to be quick and accessible. You don't need to know how to read a balance sheet or dig through earnings reports yourself. Just enter a ticker, and get a clear, AI-driven read on where the stock could be headed and why.

> **Note:** Target prices are AI-generated estimates based on analyst data and company information. This is not financial advice — always do your own research before making any investment decisions.

---

## 📊 The Five Risk Profiles

| Profile | Equity | Fixed Income | Best For |
|---|---|---|---|
| 🟦 **Conservative** | ~27% | ~73% | Short time horizon, low risk tolerance |
| 🟩 **Moderate** | ~60% | ~40% | Balanced growth and capital preservation |
| 🟧 **Moderately Aggressive** | ~76% | ~24% | Long horizon, comfortable with volatility |
| 🟥 **Aggressive** | ~91% | ~9% | 10–20 year horizon, high risk capacity |
| ⬛ **Very Aggressive** | ~96% | ~4% | 20+ years, maximum long-term growth |

---

## 💡 My Personal Recommendation

If you take one thing away from this tool, make it this: **you don't need to overcomplicate it.**

One of the strategies I highlight in the app — and the one I'd point most people toward — is the **all-in-one ETF approach**.

<table>
<tr>
<td width="50%">

**Step 1 — The Core: All-in-One ETF**

A single fund like **XEQT** or **VEQT** (CA) gives you instant exposure to the entire world. Thousands of companies, dozens of countries, with a natural tilt toward the US given its size in global equity. It self-rebalances, it's cheap to hold, and it needs zero maintenance.

</td>
<td width="50%">

**Step 2 — The Kicker: Tech Exposure**

Layer in a small position of **QQC** (CA) or **QQQM** (US), which tracks the Nasdaq-100. This gives you amplified exposure to US technology — one of the most powerful growth engines in modern markets — without abandoning your global diversification.

</td>
</tr>
</table>

**That's it. Two funds. Set up automatic contributions. Don't touch it.**

Buy, hold, and forget it for 40 years — and let compounding do what no stock-picker or market-timer has ever consistently beaten over the long run. The best investment strategy is the one you'll actually stick to, and this one is about as simple as it gets.

---

## 🚀 Running the Frontend

No installation. No npm. No config. Just open the file.

```bash
# Clone the repo
git clone https://github.com/yourusername/portfolio-intelligence.git

# Open in your browser
open Portfolio_Intelligence___Robo_Advisor.html
```

> Works fully offline after first load. Google Fonts requires an internet connection on first visit.  
> Tested in Chrome, Firefox, Edge, and Safari.  
> Backend setup instructions will be added once that portion of the project is complete.

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Structure | HTML5 |
| Styling | CSS3 — animations, custom scrollbars, responsive layout |
| Logic & Math | Vanilla JavaScript (ES6+) |
| UI Framework | React 18 via CDN |
| JSX Transpilation | Babel via CDN |
| Charts | Hand-rolled animated SVG |
| Typography | Playfair Display · Instrument Sans · Cormorant Garamond |

No bundler. No build step. One file, open and run.

---

## 📁 File Structure

```
Portfolio_Intelligence___Robo_Advisor.html
│
├── 🎨  Global CSS + animation keyframes
├── 📊  Financial data (ETFs, correlations, stress scenarios, quiz)
│
└── ⚛️  React Components
    ├── Landing / country selector
    ├── Quiz flow (6 questions + scoring)
    └── Results dashboard
        ├── Portfolio allocation chart
        ├── Monte Carlo SVG fan chart
        ├── Live KPI cards (Return · Volatility · Sharpe)
        ├── Historical stress test table
        ├── Tax-optimized account guide
        └── ETF-by-ETF breakdown
```

---

## ⚠️ Disclaimer

This tool is for **educational and portfolio demonstration purposes only.** It is not financial, tax, or investment advice. Projections are hypothetical — past performance does not guarantee future results.

**Methodology:** Modern Portfolio Theory (Markowitz 1952) · Box-Muller Monte Carlo (600 paths) · Full 8×8 covariance matrix.  
Canadian data reflects 2024 CRA guidelines. US data reflects 2024 IRS guidelines. Expense ratios are approximate.

*Consult a registered financial advisor before making any investment decisions.*

---

<div align="center">

Frontend complete. Backend coming soon.

⭐ *Follow along as the project develops — star the repo to stay updated!*

</div>
