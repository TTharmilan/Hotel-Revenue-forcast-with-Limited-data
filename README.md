# 📌 Hotel Revenue Forecast with Limited Data

Utilizing different techniques to find the best suitable model/architecture for forecasting when the available data is limited.


## 🏨 Hotel Revenue Forecasting – Dubai

This project aims to forecast **daily hotel revenue** across different **meal periods** and **revenue centers** using **1 year and 4 months** of historical transaction-level data from a hotel in **Dubai**.

---

## 🎯 Project Objectives

- Forecast daily revenue for each meal period: **Breakfast**, **Lunch**, and **Dinner**.
- Predict total daily revenue per **revenue center** for the next **3 months**.
- Better **Accuracy**, Lesser **Training time**, and Less **Resource Usage**

---

## 🧠 Techniques & Tools Used

### 🔧 Data Preprocessing
- Data Cleaning
- Missing value handling
- Time-Series Aggregation

### 🧱 Feature Engineering
- Time-based features: Day of Week, Month, Holidays, etc.
- Lag features & Rolling averages
- Cyclical encoding
- Fourier series seasonality
- Revenue dynamics & Revenue Ratio based features
- categorical encoding

### 🔍 Exploratory Data Analysis
- Revenue distribution and trends
- Correlation analysis

### 🤖 Modeling Approaches
- Tree-based: **XGBoost**, **LightGBM**
- Time-series: **Facebook Prophet**
- Deep Learning: **LSTM**, **N-BEATS**, **N-BEATSx**
- Ensemble methods

---

## 📉 Evaluation Metrics

- **MAE** – Mean Absolute Error  
- **RMSE** – Root Mean Squared Error  
- **MAPE** – Mean Absolute Percentage Error  

---

## 📊 Visualization & Interpretation

- Forecast plots for the next 3 months  
- Feature importance analysis  
- Actual vs. predicted revenue trends  

---

## 🗂️ Dataset Overview

| Column Name        | Description                                 |
|--------------------|---------------------------------------------|
| `Date`             | Date of the transaction                     |
| `MealPeriod`       | Type of meal: Breakfast / Lunch / Dinner    |
| `CheckTotal`       | Revenue generated for the transaction       |
| `RevenueCenterName`| One of 9 revenue centers in the hotel       |

📅 **Time Range**: 1 year and 4 months of daily transaction-level data

---

## 📈 Model Outputs

- Daily revenue forecasts by:
  - Meal Period (Breakfast, Lunch, Dinner)
  - Revenue Center (9 total)
- Forecast visualizations (Actual vs. Predicted)
- Feature importance and correlation analysis
