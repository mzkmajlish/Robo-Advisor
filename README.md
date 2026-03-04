<div align="center">

# 📊 Portfolio Intelligence
### *A Robo Advisor That Actually Teaches You Investing*

<br>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)

<br>

> A fully client-side investment advisor that profiles your risk tolerance, builds an optimized ETF portfolio,  
> and runs Monte Carlo simulations — all in **one single HTML file**. No backend. No login. No nonsense.

<br>

[![Made for beginners](https://img.shields.io/badge/Designed%20for-Beginners%20to%20Intermediate-1C604F?style=flat-square)](.)
[![Countries](https://img.shields.io/badge/Supports-🍁%20Canada%20%7C%20🇺🇸%20United%20States-2472A4?style=flat-square)](.)
[![No install](https://img.shields.io/badge/Setup-Zero%20Installation-success?style=flat-square)](.)

</div>

---

## 🎯 Who Is This For?

This tool is built for **anyone curious about investing** — no finance degree, no brokerage account, no prior knowledge required.

Whether you've never invested a single dollar and just want to see what a real portfolio looks like, or you're an intermediate investor who wants to stress-test different risk levels and compare outcomes — this is your **consequence-free sandbox** to explore and learn.

The goal isn't to make decisions for you. It's to help you build intuition:

- *What actually changes when I go from Conservative to Aggressive?*
- *How much does my time horizon affect projected returns?*
- *What would my portfolio have looked like during the 2008 crash?*

No money on the line. Just an approachable, interactive way to understand how portfolios are built and what drives the numbers behind them.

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

## 🚀 Getting Started

No installation. No npm. No config. Just open the file.

```bash
# Clone the repo
git clone https://github.com/yourusername/portfolio-intelligence.git

# Open in your browser
open Portfolio_Intelligence___Robo_Advisor.html
```

> Works fully offline after first load. Google Fonts requires an internet connection on first visit.  
> Tested in Chrome, Firefox, Edge, and Safari.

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

Built for learning. Designed for everyone. Open the file and start exploring.

⭐ *If this helped you understand investing, consider leaving a star!*

</div>
