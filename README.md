# Microsoft (MSFT) Stock Data Analysis & Price Prediction Model

A data analysis project covering nearly 40 years of Microsoft (MSFT) daily stock data — from its 1986 IPO through early 2025 — including exploratory analysis, feature engineering, and a linear regression model for closing price.

## Table of Contents
- [Overview](#overview)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Usage](#usage)
- [Analysis Workflow](#analysis-workflow)
- [Results](#results)
- [A Note on Interpreting the Results](#a-note-on-interpreting-the-results)
- [Possible Next Steps](#possible-next-steps)
- [Disclaimer](#disclaimer)

## Overview

This project walks through a complete, beginner-friendly data analysis pipeline applied to Microsoft's historical stock prices:

1. Load and clean raw daily price data
2. Visualize long-term price trends
3. Engineer a daily returns feature
4. Explore correlations between price, volume, and returns
5. Train a linear regression model to predict closing price
6. Evaluate and visualize model performance

## Dataset

| | |
|---|---|
| **File** | `Microsoft Stock Data.csv` |
| **Records** | 9,800 daily observations |
| **Date range** | March 13, 1986 – February 3, 2025 |
| **Missing values** | None |

| Column | Type | Description |
|---|---|---|
| `Date` | datetime | Trading date (used as the index) |
| `Open` | float | Opening price |
| `High` | float | Intraday high |
| `Low` | float | Intraday low |
| `Close` | float | Closing price |
| `Adj Close` | float | Close price adjusted for splits/dividends |
| `Volume` | int | Shares traded that day |

> The dataset opens on **1986-03-13** — Microsoft's actual IPO date. Prices are split-adjusted, which is why the earliest values are fractions of a dollar despite the IPO price being $21/share at the time.

## Project Structure

```
├── Microsoft Stock Data.csv          # Raw input data
├── microsoft_stock_analysis.ipynb    # Main analysis notebook
└── README.md                         # This file
```
*(Notebook filename above is a suggestion — rename to match your actual file.)*

## Requirements

```bash
pip install pandas matplotlib seaborn scikit-learn
```

## Usage

1. Place `Microsoft Stock Data.csv` in the same directory as the notebook (or update the file path in the first cell — the original path `/content/Microsoft Stock Data.csv` is specific to Google Colab).
2. Open the notebook in Jupyter, VS Code, or Google Colab.
3. Run all cells in order.

## Analysis Workflow

### 1. Data Loading & Preprocessing
Load the CSV, convert `Date` to a proper datetime type, and set it as the DataFrame index.

### 2. Price Trend Visualization
A line chart of `Close` price across the full date range shows MSFT's trajectory from under $1, through the dot-com run-up around 2000, a long consolidation period through the 2000s, and a sharp acceleration from the mid-2010s onward toward ~$450.

### 3. Feature Engineering
`Daily Return` is calculated as the percentage change in `Close` from the prior trading day. The first row (NaN, since there's no prior day) is dropped.

| Statistic | Value |
|---|---|
| Count | 9,799 |
| Mean | 0.11% |
| Std Dev | 2.11% |
| Min | -30.12% |
| 25th percentile | -0.92% |
| Median | 0.03% |
| 75th percentile | 1.12% |
| Max | 19.57% |

### 4. Correlation Analysis
A correlation heatmap across all numeric columns shows:
- `Open`, `High`, `Low`, `Close`, and `Adj Close` are nearly perfectly correlated with each other (≈1.00) — expected, since they all come from the same trading day
- `Volume` is moderately negatively correlated with price (≈ -0.37)
- `Daily Return` is essentially uncorrelated with every other column (≈0.00)

### 5. Train/Test Split
- **Features:** `Open`, `High`, `Low`, `Volume`
- **Target:** `Close`
- `Adj Close` was deliberately excluded as a feature to avoid the most obvious form of data leakage
- Split: 80% train / 20% test, `random_state=42`

| Set | Shape |
|---|---|
| `X_train` | (7,839, 4) |
| `X_test` | (1,960, 4) |
| `y_train` | (7,839,) |
| `y_test` | (1,960,) |

### 6. Feature Scaling
`StandardScaler` is fit on the training features only, then applied to both the training and test sets to avoid leaking test-set statistics.

### 7. Model Training
A `LinearRegression` model is trained on the scaled features.

### 8. Evaluation & Visualization
Predictions are compared to actual values using MSE and R², then plotted against actuals — first over the full history, then zoomed in on the most recent 200 trading days.

## Results

| Metric | Value |
|---|---|
| Mean Squared Error (MSE) | 0.4316 |
| R² | 1.0000 |

## A Note on Interpreting the Results

An R² of 1.0000 looks like a perfect model, but it mostly reflects the feature choice rather than genuine predictive power. `Open`, `High`, and `Low` are recorded on the *same trading day* as the target `Close`, and by definition `Low ≤ Close ≤ High` — so these features nearly determine `Close` through arithmetic rather than forecasting. The model is effectively solving for one same-day price using other same-day prices, not predicting a future, unknown value.

This makes it a solid exercise for practicing the regression workflow (scaling, splitting, evaluating), but it isn't a working stock-forecasting or trading model. A more realistic setup would use only *lagged* (past) data to predict a *future* price — e.g., predicting tomorrow's close using only information available today or earlier.

## Possible Next Steps

- Reframe as true forecasting: use lagged features (prior days' prices, rolling averages) to predict a *future* day's close
- Add technical indicators (moving averages, RSI, MACD, Bollinger Bands)
- Try models designed for sequential data (ARIMA, Prophet, LSTM)
- Backtest a simple trading strategy based on model predictions to test real-world viability
- Incorporate broader market or macroeconomic data for additional context

## Disclaimer

This project is for educational purposes only. It is not financial advice, and the model should not be used to make investment decisions.
