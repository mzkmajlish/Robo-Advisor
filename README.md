# Portfolio Intelligence

A robo-advisor that runs in your browser. You answer six questions about your goals and how you'd react to a crash, and it builds you an ETF portfolio for Canada or the US, projects it forward and shows how it would have held up in past crashes.

I built it for people who are curious about investing but have never seen what a real portfolio looks like. No account, no sign-up, nothing to install.

**Try it:** https://mzkmajlish.github.io/Robo-Advisor/

![Monte Carlo projection for an Aggressive Canadian portfolio](screenshot.png)

## What it does

- A six-question risk quiz that puts you in one of five profiles, from Conservative to Very Aggressive
- An eight-ETF mix for each profile, using TSX-listed funds for Canada or US funds for the US
- Expected return, volatility and Sharpe ratio for the mix, worked out from asset-class assumptions and a correlation matrix
- A Monte Carlo projection (600 paths) from your starting amount, monthly contribution and time horizon
- Stress tests against five crashes: Black Monday 1987, the dot-com bust, 2008, COVID and the 2022 rate shock
- Which accounts to fill first: TFSA, FHSA and RRSP in Canada, or the 401(k) match and Roth IRA in the US
- A one-fund option (XEQT, VEQT, VT and similar) for anyone who doesn't want to manage eight ETFs. If your answers say you want zero maintenance, this is what it shows first.
- A stock lookup for 34 tickers with a price, a target and a buy or hold call. These numbers are a fixed snapshot written into the app, not live data.

## How it's built

Everything is in `index.html`. React 18 and Babel load from a CDN, the charts are hand-drawn SVG and all the maths runs in the browser.

| Function | What it does |
|---|---|
| `portStats` | Portfolio return, volatility and Sharpe ratio from the weights, asset stats and correlation matrix |
| `growthPath` | Expected balance year by year with monthly contributions |
| `monteCarlo` | 600 simulated paths, with normal draws from the Box-Muller transform |
| `scoreToProfile` | Turns quiz scores into one of the five profiles |

The asset returns, volatilities, correlations and crash drawdowns are fixed estimates written into the app. The next step is a FastAPI backend that pulls real price history so those numbers come from data instead.

## Running it locally

Download `index.html` and open it in Chrome, Firefox, Safari or Edge. It needs an internet connection the first time to load React and the fonts.

This is a learning tool, not financial advice. Contribution limits are the 2024 figures.
