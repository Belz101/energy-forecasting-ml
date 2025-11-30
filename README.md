# Energy Forecasting ML Project

## Overview
This project predicts electricity consumption using historical time-series data.  
It demonstrates a full end-to-end machine learning workflow including data loading, exploratory data analysis, feature engineering, model training, advanced modeling, forecasting, and polished visualizations.

**Key Highlights:**
- Predict electricity consumption for 370 clients/points
- Time-series forecasting using Linear Regression, XGBoost, and Prophet
- Feature engineering includes lag features, rolling averages, and time-based attributes
- Recruiter-ready visualizations of consumption trends and forecasts

---

## Folder Structure

energy-forecasting-ml/
├─ data/
│ ├─ raw/ # original datasets (zip, CSV)
│ └─ processed/ # cleaned & feature-engineered data
├─ models/ # trained ML models
├─ notebooks/
│ ├─ 01-data-loading.ipynb
│ ├─ 02-eda.ipynb
│ ├─ 03-feature-engineering.ipynb
│ ├─ 04-model-training.ipynb
│ ├─ 05-advanced-modeling.ipynb
│ └─ 06-visualizations-reporting.ipynb
├─ src/ # reusable Python functions/modules
├─ .gitignore
├─ README.md
└─ requirements.txt


---

## Notebooks Overview

| Notebook | Description |
|----------|-------------|
| 01-data-loading.ipynb | Load and extract dataset |
| 02-eda.ipynb | Exploratory Data Analysis and visualization |
| 03-feature-engineering.ipynb | Create lag, rolling, and time-based features |
| 04-model-training.ipynb | Train baseline Linear Regression model |
| 05-advanced-modeling.ipynb | Train XGBoost, Prophet; forecast and compare models |
| 06-visualizations-reporting.ipynb | Polished plots and recruiter-ready reporting |

---

**Prophet Forecast:**  
- Visualised 30-day forecast of total electricity consumption  
- Trends captured daily, weekly, and yearly seasonality

---

## Visualizations

- Total Consumption vs XGBoost Predictions  
- Prophet 30-Day Forecast  
- Monthly Average Consumption

---

## Author

Belaboh Gideon

GitHub: Belz101

Email: gbelaboh@gmail.com

