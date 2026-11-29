# PepsiCo Super Bowl Advertising Impact & Stock Movement Analysis

## Business Problem & Objective
This team project investigates whether PepsiCo's (`PEP`) Super Bowl advertising windows and engagement metrics—alongside market momentum, volatility, seasonality, and quarterly operating fundamentals—help predict next-day stock direction (`target_up_next_day`) and forward-looking equity returns.

## Dataset & Feature Overview
- **Row Count:** Daily `PEP` market history spanning 2007 through late 2026 (`5,008` raw daily trading rows)[cite: 7], providing thousands of observations for modeling.
- **Independent Variables (19 Features):** Lagged daily returns (`return_lag1`, `return_lag2`), rolling volatility (`vol_5d`, `vol_20d`), price momentum (`mom_5d`, `mom_20d`), volume ratio (`vol_ratio_20d`), calendar/Super Bowl window indicators (`month`, `day_of_week`, `days_since_sb`, `is_post_sb_10d`, `is_q1_window`), aggregated Super Bowl ad metrics (`ad_count`, `ad_mean_views`, `ad_mean_likes`, `ad_mean_comments`), and Q1 financial context (`q1_revenue_musd`, `q1_op_income_musd`, `q1_op_margin`).

## Modeling Approach & Workflow
1. **Exploratory Data Analysis (EDA):** Inspect distributions, missing values, historical `PEP` price and volume trends, brand ad engagement, and Q1 revenue/operating margins.
2. **Leakage-Free Time-Series Split & Scaling:** Use a chronological 80/20 split and fit `StandardScaler` exclusively on training data.
3. **Classification Models (`TimeSeriesSplit` + `GridSearchCV`):** Tune and compare `LogisticRegression`, `DecisionTreeClassifier`, and `KNeighborsClassifier` using Accuracy, Precision, Recall, F1 Score, ROC AUC, confusion matrices, and feature signal plots.
4. **Forward-Looking Return Regression:** Evaluate continuous forward return forecasts across short- and long-term horizons (such as 5-day, 1-year / 252-day, and 5-year / 1,260-day returns) using `Ridge` and `RandomForestRegressor`.

## Repository Contents
- `PepsiCo_SuperBowl_Ad_Impact_Analysis.ipynb` — Google Colab notebook containing data ingestion, EDA, feature engineering, model tuning, evaluation, and forward-looking regressions[cite: 4, 11].
- `README.md` — Project overview, dataset summary, modeling methodology, and references[cite: 11].

## References (Non-Vendor, Different Parties)
1. **Independent Third-Party News Report:** Associated Press (AP News), *"Why advertisers are paying record prices to get your attention during the Super Bowl"* (Jan. 29, 2025) — https://apnews.com/article/super-bowl-ads-commercials-pepsi-bud-fox-04ec2eddd72bb7569abad6afc1475655
2. **Target Organization Regulatory Filing:** PepsiCo, Inc., *Form 10-K Annual Report for the Fiscal Year Ended December 27, 2025* (SEC EDGAR) — https://www.sec.gov/Archives/edgar/data/77476/000007747626000007/pep-20251227.htm
