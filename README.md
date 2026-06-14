# Algorithmic Strategy Backtester & Monte Carlo Risk Simulator

A production-grade quantitative finance pipeline built entirely from scratch using pure Python (**Pandas**, **NumPy**, and **Matplotlib**). This system bypasses high-level black-box backtesting libraries to historical test a dual-indicator trading strategy on Gold (XAUUSD) time-series data and run statistical risk forecasting.

## 🛠️ System Architecture & Features
- **Data Pipeline:** Automated financial data ingestion using the `yfinance` API, implementing raw OHLCV cleaning and formatting.
- **Vectorized Technical Indicators:** Hand-coded Moving Average Crossover (10/20 SMA) and Relative Strength Index (14 RSI) computed mathematically via Pandas.
- **Execution & Accounting Engine:** Simulations of historical trade executions tracking Entry/Exit bounds, compounding capital, and factoring realistic broker commissions (0.2%).
- **Advanced Quantitative Metrics:** Automated calculations of institutional metrics: Win Rate, Profit Factor, Sharpe Ratio, and Maximum Drawdown.
- **Predictive Risk Modeling:** Integrated a **Monte Carlo Simulator** running 1,000 randomized bootstrap iterations to test equity path permutations and stress-test risk variance.

## 📊 Performance Analytics Metrics
- **Initial Capital:** $10,000
- **Timeframe Covered:** 5-Year Historical Daily Data (2021 - 2026)
- **Primary Risk Engine:** Monte Carlo Risk Resampling (1,000 Forecasted Paths)

## 🚀 Technical Stack
- **Language:** Python 3
- **Data Engineering:** Pandas, NumPy
- **Statistical Visualization:** Matplotlib
