# 📊 Portfolio Intelligence — Robo Advisor

> A fully client-side, AI-style investment advisor that profiles your risk tolerance, builds an optimized ETF portfolio, and runs Monte Carlo simulations — all in a single HTML file. No backend. No login. No ads.

---

## 🎯 Who It's For

Portfolio Intelligence is designed for **anyone curious about investing** — you don't need a finance degree or a brokerage account to use it. It's built with beginners and intermediate investors in mind, prioritizing exploration and understanding over jargon and complexity.

Whether you're someone who has never invested a dollar and just wants to see what a portfolio even looks like, or someone with some experience who wants to stress-test different risk levels and compare outcomes — this tool gives you a hands-on, consequence-free sandbox to play in.

The goal isn't to make decisions for you. It's to help you build intuition: *what does shifting from Conservative to Aggressive actually change? How does a longer time horizon affect projected returns? What would my portfolio have looked like during the 2008 crash?* These are the kinds of questions the tool is designed to make tangible and visual, not abstract.

No account needed. No money on the line. Just an approachable, interactive way to understand how portfolios are constructed and what drives the numbers behind them.

---

## 🛠 Built With

| Technology | Role |
|---|---|
| **HTML5** | Document structure |
| **CSS3** | Animations, custom scrollbars, responsive layout |
| **JavaScript (ES6+)** | All application logic and financial computations |
| **React 18** (CDN) | Component-based UI and state management |
| **Babel** (CDN) | In-browser JSX transpilation |
| **SVG** | Animated portfolio growth chart |
| **Google Fonts** | Playfair Display · Instrument Sans · Cormorant Garamond |

No build tools, no npm, no bundler. Open the `.html` file and it runs.

---

## ✨ Features

### 🌍 Dual-Country Support
Switch between **Canada (CAD)** and **United States (USD)** mode. Each country gets its own ETF universe, benchmark index, risk-free rate, and tax account guidance.

### 🧠 Risk Assessment Quiz
A 6-question questionnaire covering investment goals, loss tolerance, time horizon, savings rate, involvement preference, and experience level. Answers are scored and mapped to one of five risk profiles.

| Profile | Description |
|---|---|
| Conservative | Capital preservation, bond-heavy |
| Moderate | Balanced growth and income |
| Moderately Aggressive | Growth-tilted with some bonds |
| Aggressive | Equity-heavy, minimal fixed income |
| Very Aggressive | Maximum equity exposure, long time horizon |

### 📐 Portfolio Construction (Modern Portfolio Theory)
Allocations are built using **Markowitz Mean-Variance Optimization** across an **8-asset universe** with a full **8×8 covariance matrix** derived from historical correlations.

**Canadian ETFs:** VCN.TO · VUN.TO · XEF.TO · XEC.TO · VAB.TO · BNDX · VRE.TO · HUC.TO

**US ETFs:** VTI · IWM · EFA · VWO · AGG · BNDX · VNQ · GSG

### 🎲 Monte Carlo Simulation
Projects portfolio growth using **600 simulation paths** generated via the **Box-Muller transform**. Visualized as an animated SVG fan chart showing median and confidence intervals over your investment horizon.

### 📉 Historical Stress Testing
See how your portfolio would have held up in five major market crises:

- 🏦 2008 Global Financial Crisis *(17 months)*
- 🦠 2020 COVID-19 Crash *(~1 month)*
- 💻 2000–2002 Dot-Com Bust *(30 months)*
- 📈 2022 Rate Shock *(~12 months)*
- 📉 1987 Black Monday *(~2 months)*

### 📊 Portfolio Analytics Dashboard
Live KPIs calculated from your allocation and investment amount:

- Expected Annual Return
- Annualized Volatility
- Sharpe Ratio (vs. country-specific risk-free rate)
- Benchmark comparison (S&P/TSX Composite or S&P 500)

### 🏦 Tax-Optimized Account Guidance

**Canada:** TFSA · FHSA · RRSP · Non-Registered (with 2024 CRA contribution limits)

**United States:** Roth IRA · 401(k) · Traditional IRA · Taxable Brokerage (with 2024 IRS limits)

Includes asset location optimization — which holdings belong in sheltered vs. taxable accounts.

### 🧩 All-in-One ETF Recommendations
For investors who want simplicity, each risk profile maps to one-ticker solutions (e.g. XEQT/VEQT for aggressive Canadians, or equivalent US funds).

### 💸 Adjustable Investment Amount
Slider-based input for monthly contribution and lump sum. All projections update in real time.

---

## 🚀 Getting Started

No installation required.

```bash
# Just open the file in any modern browser
open Portfolio_Intelligence___Robo_Advisor.html
```

Tested in Chrome, Firefox, Edge, and Safari. Works fully offline after initial load (Google Fonts requires internet on first visit).

---

## 📁 Project Structure

This is intentionally a **single-file application**. All logic, styles, data, and markup live in one `.html` file — ideal for sharing, embedding, or submitting as a standalone project artifact.

```
Portfolio_Intelligence___Robo_Advisor.html
├── Global CSS + animation keyframes
├── Financial data (ETFs, correlations, stress scenarios)
├── Risk quiz questions + scoring logic
├── React components
│   ├── Landing / country selector
│   ├── Quiz flow (6 questions)
│   ├── Results dashboard
│   │   ├── Portfolio allocation chart
│   │   ├── Monte Carlo SVG chart
│   │   ├── KPI cards
│   │   ├── Stress test table
│   │   ├── Tax account guide
│   │   └── ETF breakdown
│   └── Footer disclaimer
└── ReactDOM.createRoot render
```

---

## 💡 My Personal Recommendation

If you take nothing else away from this tool, take this: you don't need to overcomplicate it.

One of the strategies highlighted in the app — and the one I'd point most people toward — is the **all-in-one ETF approach**. A single fund like **XEQT** or **VEQT** (for Canadians) gives you instant exposure to the entire world: thousands of companies across dozens of countries, with a naturally heavier tilt toward the US market given its size and dominance in global equity. It rebalances itself, it's dirt cheap to hold, and it requires almost zero maintenance on your end.

To complement that, consider adding a focused position in something like **QQC** (CA) or **QQQM** (US) — which tracks the Nasdaq-100 and gives you amplified exposure to the US technology sector. Tech has been and continues to be one of the most powerful growth engines in modern markets, and layering a modest allocation of this on top of your all-in-one base lets you lean into that without abandoning global diversification.

That's really it. Two funds. Set up automatic contributions. Don't touch it.

Buy it, hold it, and forget it for 40 years — and let compounding do what no stock-picker or market-timer has ever consistently beaten over the long run. The best investment strategy is the one you can stick to, and this one's about as simple as it gets.

---

## ⚠️ Disclaimer

This tool is for **educational and portfolio demonstration purposes only**. It is not financial, tax, or investment advice. Projections are hypothetical — past performance does not guarantee future results.

Methodology is based on:
- Modern Portfolio Theory (Markowitz, 1952)
- Box-Muller Monte Carlo simulation (600 paths)
- Full 8×8 asset covariance matrix

Canadian ETF data based on TSX-listed instruments; expense ratios are approximate. TFSA/RRSP/FHSA rules reflect 2024 CRA guidelines. US rules reflect 2024 IRS guidelines.

**Consult a registered financial advisor before making any investment decisions.**

---

## 📄 License

This project was built for educational and demonstration purposes. Feel free to fork, adapt, or build upon it with attribution.
