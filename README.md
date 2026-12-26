# YesBankProject

# Yes Bank Stock Price Analysis & Prediction

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=flat&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=flat)

## Project Overview
This project performs an end-to-end exploratory data analysis (EDA) and predictive modeling on historical stock price data for **Yes Bank**. The objective is to uncover key trends, understand the impact of major corporate and market events (such as the 2018 crisis and 2020 restructuring) on stock volatility, and build a regression model to predict the monthly closing price.

---

## Key Objectives
- **Exploratory Data Analysis (EDA):** Analyze historical price distributions, seasonal trends, volatility, and correlations across features (`Open`, `High`, `Low`, `Close`).
- **Feature Engineering:** Handle date-time transformations, check for skewness/outliers, and evaluate multicollinearity.
- **Predictive Modeling:** Train, evaluate, and compare regression models to forecast the monthly closing stock price.
- **Actionable Insights:** Summarize business and financial takeaways regarding risk, drawdown periods, and price behavior.

---

## Dataset Summary
- **Source:** Historical Yes Bank Stock Data (`data_YesBank_StockPrices.csv`)
- **Features:**
  - `Date`: Month and Year of the recorded price
  - `Open`: Opening stock price for the month
  - `High`: Highest price reached during the month
  - `Low`: Lowest price reached during the month
  - `Close`: Closing stock price for the month *(Target Variable)*

---

## Tech Stack
- **Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn (`LinearRegression`, `Ridge`, `Lasso`, `RandomForestRegressor`, `XGBoost`)
- **Environment:** Jupyter Notebook

---

## Repository Structure
```text
YesBankProject/
├── data/
│   └── data_YesBank_StockPrices.csv   # Raw historical dataset
├── notebooks/
│   └── YesBank_Stock_Analysis.ipynb   # Main EDA & Modeling notebook
├── images/                            # Saved charts & visualizations (optional)
├── requirements.txt                   # Project dependencies
└── README.md                          # Project documentation
