# Quantitative Portfolio & Risk Analytics

## From Raw Return Ledgers to Portfolio & Sharpe Clarity

> 📊 **[Launch Interactive Portfolio & Sharpe Analyzer](https://p4rastoo.github.io/portfolio-risk-sharpe-analyzer/)** — Click to open the live interactive report in your browser (compare Whale funds, Algorithmic strategies, S&P/TSX 60, and custom `OTEX` / `L` / `SHOP` weights, inspect charts and correlation heatmaps, and export `portfolio_risk_summary.txt`).

## 💡 Executive Summary
* **The Challenge:** Comparing algorithmic trading strategies, "whale" investor portfolios, the S&P/TSX 60 benchmark, and a custom stock portfolio across returns, volatility, rolling risk, beta, and risk-adjusted return (Sharpe ratio) requires consistent time-series alignment and clear visual comparisons.
* **The Solution:** A Pandas and Python quantitative workflow (`notebooks/portfolio_risk_analysis.ipynb`) paired with an interactive browser dashboard (`index.html`) that cleans raw return and price CSVs, computes risk and Sharpe metrics, and exports a concise summary (`reports/portfolio_risk_summary.txt`).
* **The Value:** Clear, side-by-side visibility into which strategies deliver stronger risk-adjusted returns rather than raw gains alone.

## 🎯 Skills & Capabilities Demonstrated
* **Time-Series & Risk Analysis:** Computes daily and cumulative returns, 252-day annualized standard deviation, 21-day rolling volatility (and 21-day half-life EWM), 60-day rolling beta against the S&P/TSX 60, correlation matrices, and Sharpe ratios.
* **Data Wrangling & Portfolio Construction:** Parses `DateTimeIndex` series, cleans raw price/return CSVs (`algo_returns.csv`, `whale_returns.csv`, `sp_tsx_history.csv`, `otex_historical.csv`, `l_historical.csv`, `shop_historical.csv`), and builds weighted multi-stock portfolios (`OTEX`, `L`, `SHOP`).
* **Executive Reporting:** Translates quantitative metrics into an interactive web report and a shareable summary file (`reports/portfolio_risk_summary.txt`).

## 📖 How It Works: From Raw Return Ledgers to Portfolio & Sharpe Clarity

### 1. The Ordinary World
Historical daily returns and index prices sit across separate CSV files (`data/raw/whale_returns.csv`, `data/raw/algo_returns.csv`, `data/raw/sp_tsx_history.csv`, and custom stock histories `otex_historical.csv`, `l_historical.csv`, `shop_historical.csv`). On their own, raw tables and closing prices do not show who truly outperforms on a risk-adjusted basis or how portfolios behave relative to the S&P/TSX 60.

### 2. The Call to Adventure
Evaluating strategies solely by raw gains or gut instinct can mislead investment decisions when one portfolio takes far more risk than another. The mission was clear: build a structured quantitative analysis in `notebooks/portfolio_risk_analysis.ipynb`—and an interactive report—to measure returns, volatility, rolling beta, correlations, and Sharpe ratios consistently.

### 3. Crossing the Threshold
Using Python and Pandas (`pandas`, `numpy`, `pathlib`), the pipeline loads each CSV, converts dates into a sorted `DateTimeIndex`, checks and drops null values, converts S&P/TSX 60 closing prices into daily returns, and aligns the series into a unified return comparison DataFrame.

### 4. Trials, Volatility & Turning Points
Across the analysis window, the pipeline evaluates how each strategy performs and shifts over time:
* **Cumulative & Daily Returns:** Tracks compounding growth and daily return distributions across Whale portfolios, Algorithmic strategies, S&P/TSX 60, and custom stock allocations.
* **Volatility & Rolling Risk:** Measures daily and 252-day annualized standard deviation, 21-day rolling standard deviation (plus 21-day half-life EWM), and portfolio correlations against the benchmark.
* **Beta & Sharpe Ratios:** Calculates 60-day rolling beta relative to the S&P/TSX 60 and compares annualized Sharpe ratios to see which strategy offers the strongest return per unit of risk.

### 5. The Return with the Elixir
At the end of the workflow, portfolio metrics resolve into a clear comparative conclusion and a concise executive summary (`reports/portfolio_risk_summary.txt`)—turning raw market and fund files into actionable portfolio insights.

---

## 📁 Project Structure

```text
portfolio-risk-sharpe-analyzer/
├── data/
│   └── raw/
│       ├── algo_returns.csv
│       ├── whale_returns.csv
│       ├── sp_tsx_history.csv
│       ├── otex_historical.csv
│       ├── l_historical.csv
│       └── shop_historical.csv
├── notebooks/
│   └── portfolio_risk_analysis.ipynb
├── reports/
│   └── portfolio_risk_summary.txt
├── index.html
└── README.md
