# Pair_Trading

#Cointegration-Based Pairs Trading Strategy (NSE Stocks)

#Overview
This project implements a statistical arbitrage strategy using pairs trading on Indian equity stocks. We identify stock pairs that move together over time (i.e., are co-integrated) and build a market-neutral trading strategy based on their spread behavior.

#Objective
Use Cointegration tests to identify stock pairs with long-term relationships.

Construct a trading strategy using z-score of spread for buy/sell signal generation.

Backtest the performance of the strategy on real stock data.

#Tools & Libraries
Python, pandas, statsmodels, matplotlib, yfinance, pandas_datareader

#Statistical Techniques: Cointegration (Engle-Granger test), ADF Test, Rolling Mean/Std Dev, Z-Score

#Methodology
Data Collection
Downloaded adjusted close prices of 48 NSE-listed stocks (2013–2021) using Yahoo Finance API.

Cointegration Testing
Used Engle-Granger method to identify statistically co-integrated pairs (p-value < 0.05).

Z-Score Calculation
Calculated the spread between co-integrated pairs and standardized it using a rolling window.

Trading Strategy

Buy: Z-score > 1.5

Sell: Z-score < -1.5

Exit when Z-score reverts toward 0.

Backtesting
Implemented trading logic and calculated cumulative hedged PnL.

#Results
Best Pair: HDFC.NS & BAJAJFINSV.NS

Profit in test window (Nov 2020 – Jun 2021): ₹1,152

Confirmed stationarity of spread (ADF p-value < 0.01)

