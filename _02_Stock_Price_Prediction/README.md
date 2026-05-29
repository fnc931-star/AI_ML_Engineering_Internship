# Task 2: Stock Price Prediction Using Machine Learning

A short-term stock price prediction project that uses historical market data to forecast the next day's closing price. This task compares two popular stocks — **Apple (AAPL)** and **Tesla (TSLA)** — and evaluates two different machine learning models to see which one predicts better.

## Objective

Use historical stock data fetched directly from Yahoo Finance to train regression models that predict the next day's closing price based on features like Open, High, Low, and Volume.

## Dataset

- **Source:** Yahoo Finance via the `yfinance` Python library
- **Stocks:** Apple Inc. (AAPL) and Tesla Inc. (TSLA)
- **Features used:** Open, High, Low, Volume
- **Target variable:** Close Price

## What This Project Does

- Fetches real-time historical stock data using the `yfinance` API
- Inspects and cleans the data before modeling
- Engineers features and splits data into training and testing sets
- Trains and compares two models — **Linear Regression** and **Random Forest**
- Evaluates both models using MAE and RMSE scores
- Visualizes actual vs predicted closing prices for both stocks

## Models Used

| Model | Type |
|---|---|
| Linear Regression | Simple baseline regression model |
| Random Forest | Ensemble-based regression model |

## Tech Stack

- **Python** — core language
- **yfinance** — fetching stock market data
- **pandas, NumPy** — data handling
- **scikit-learn** — model training and evaluation
- **matplotlib, seaborn** — visualization

## Skills Practiced

- Fetching data using a real-world financial API
- Time series data handling and feature engineering
- Training and comparing regression models
- Evaluating models with MAE and RMSE
- Plotting actual vs predicted values for visual comparison

---

> Part of a 2-month AI/ML Engineering Internship — each task explores a different area of machine learning from data to deployment.
