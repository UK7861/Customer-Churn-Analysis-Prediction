# Customer Churn Analysis and Prediction

## Project Overview
This project analyzes telecom customer churn to identify why customers leave and which factors are most associated with churn risk. It includes data cleaning, KPI analysis, EDA, visualizations, and machine learning models.

## Business Problem
Telecom companies lose revenue when customers churn. The objective is to identify churn drivers and build a baseline model that predicts whether a customer is likely to churn.

## Dataset
- File: `WA_Fn-UseC_-Telco-Customer-Churn.csv`
- Rows: ~7,043
- Target: `Churn`

## Workflow
1. Data understanding and type checks
2. Data cleaning (`TotalCharges` conversion and null handling)
3. KPI summary
4. Churn analysis by contract, tenure, payment method, internet service, and charges
5. Visualization of key churn patterns
6. Model training (Logistic Regression, Random Forest)
7. Model evaluation (accuracy, precision, recall, F1-score, confusion matrix)

## Key Findings
- Month-to-month customers have the highest churn.
- First-year customers have the highest churn risk.
- Electronic check users churn more than automatic payment users.
- Fiber optic users show higher churn than DSL users.
- Higher monthly charges are associated with higher churn risk.

## Model Summary
- Logistic Regression performed slightly better for churn detection.
- Random Forest provided useful feature importance.
- Top drivers included `TotalCharges`, `tenure`, `MonthlyCharges`, contract type, and payment method.

## Business Recommendations
- Focus retention offers on month-to-month and first-year customers.
- Encourage automatic payment methods.
- Improve onboarding and early-lifecycle customer support.
- Investigate pricing and service experience for fiber optic customers.

## Files Included
- `Customer_Churn_Analysis_and_Prediction.ipynb`
- `Customer_Churn_Analysis_and_Prediction.html`
- `WA_Fn-UseC_-Telco-Customer-Churn.csv`

