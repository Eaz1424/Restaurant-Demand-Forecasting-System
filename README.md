# Restaurant Demand Forecasting System

### Predicting restaurant demand with data-driven insights.

---

## Overview

Running a restaurant efficiently is all about timing — too little stock and you disappoint customers, too much and you waste money.  
This project builds a **data-driven forecasting system** that helps restaurants **predict weekly customer demand** to make smarter decisions about **inventory, staffing, and promotions**.

With the help of **machine learning and time-series forecasting**, the system turns historical order data into accurate demand predictions and intuitive visual dashboards.

---

## Project Goals

- Predict weekly restaurant demand using real or simulated historical data.
- Identify the effects of **holidays, promotions, and weather** on order patterns.
- Help managers **reduce waste, prevent stockouts, and schedule staff efficiently**.
- Deliver simple and clear **visual dashboards** that make data accessible to non-technical teams.

---

## Key Features

**Time-Series Forecasting Model** – Combines a Seasonal ARIMAX model with a Random Forest regressor for robust weekly forecasts.  
**Feature Engineering** – Incorporates 20+ time-based and categorical features (day-of-week, holidays, promotions, weather).  
**Model Evaluation** – Achieved a **54% reduction in forecast error** versus a naive persistence baseline.  
**Power BI Dashboard** – Interactive charts display trends, seasonality, and predicted demand for easy business interpretation.  
**Scalable Framework** – Can be adapted for any chain or region with new data inputs.

---

## Tools & Technologies

| Category      | Tools Used                                                              |
| ------------- | ----------------------------------------------------------------------- |
| Programming   | Python                                                                  |
| Libraries     | Pandas, NumPy, Scikit-learn, Statsmodels (SARIMAX), Matplotlib, Seaborn |
| Visualization | Power BI                                                                |
| Data Handling | CSV / SQL-compatible datasets                                           |

---

## Insights Example

After training on ~110k rows of simulated daily restaurant sales rolled into 77 complete weekly aggregates:

- The model detected **clear weekend demand peaks** and **holiday spikes**.
- Promotion campaigns led to **~12% demand uplift** during targeted weeks.
- Weather factors (temperature, rainfall) surfaced as the strongest demand drivers in feature importance analysis.
- The Power BI dashboard enabled management to visualize these insights at a glance.

_(See sample visuals below)_

---

## Sample Results

| Metric                                | Naive Baseline | SARIMAX     | Random Forest |
| :------------------------------------ | :------------- | :---------- | :------------ |
| MAE (Mean Absolute Error)             | 3,243.7        | **1,473.2** | 1,717.8       |
| RMSE (Root Mean Square Error)         | 4,571.2        | **1,888.5** | 2,334.0       |
| MAPE (Mean Absolute Percentage Error) | 1.34%          | **0.62%**   | 0.71%         |

**Overall improvement: 54% reduction in forecast error (MAPE) versus the naive model**

---

## Model Visualizations

![Actual vs Predicted Weekly Demand](restaurant_demand_forecasting/assets/actual_vs_pred.png)

![SARIMAX Residual Diagnostics](restaurant_demand_forecasting/assets/sarimax_residuals.png)

![Random Forest Feature Importance](restaurant_demand_forecasting/assets/rf_feature_importance.png)

---

## Power BI Dashboard Preview (Have to rectify the x-axes :) 

![Restaurant Demand Forecast Dashboard](restaurant_demand_forecasting/assets/forecast_dashboard.png)

Interactive Power BI tiles showcase weekly demand trends, forecast comparisons, and the impact of promotions.

---

## How It Works (In Simple Terms)

1. **Collect Data** – Gather historical restaurant sales and external factors (like holidays or weather).
2. **Clean & Prepare Data** – Remove errors, fill gaps, and organize features.
3. **Train the Model** – Fit a SARIMAX model with exogenous drivers and a Random Forest regressor with engineered features.
4. **Forecast** – Generate weekly predictions for future demand and quantify confidence intervals.
5. **Visualize** – Import results into Power BI dashboards for management review.

---

## Future Enhancements

- Incorporate real weather and regional event data for better accuracy.
- Automate data refresh and dashboard updates.
- Deploy via a lightweight web app for real-time predictions.

---

## Contributors

**Eihab Aziz Zaidi**  
📧 [eaz003@outlook.com](mailto:eaz003@outlook.com)  
🔗 [LinkedIn](https://linkedin.com/in/eihab-zaidi-a139501bb) | [GitHub](https://github.com/Eaz1424)

---

## License

MIT License – free to use, modify, and share.

---

> 💬 _“Data doesn’t just forecast — it feeds better decisions.”_
