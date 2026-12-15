# Forecasting-Temperature-Project

## Project Overview
In this project, I worked with a team to forecast monthly temperatures using historical time-series data. This was done in SAS using 21 years of monthly temperature observations. We then compared various forecasting models to determine the most accurate and practical approach.

## Key objectives
1. **Forecast Monthly Temperature:** Build time-series and regression models to accurately predict recurring monthly temperature patterns.
2. **Capture Seasonality Effectively:** Evaluate how different modeling frameworks handle strong, stable 12-month seasonal cycles without a long-term trend.
3. **Model Optimization and Validation:** Compare in-sample fit and out-of-sample holdout accuracy accross a 50-month and 5-month dorecat horizon using MAPE, MAE, MSE, and RMSE.

## Dataset
- <a href="https://github.com/thowardIV/Forecasting-Temperature-Project/blob/main/assets/Rainfall_data.csv">Dataset</a>

## Slide Deck
- <a href="https://github.com/thowardIV/Forecasting-Temperature-Project/blob/main/assets/ForecastingTemperaturePresentation.pdf">Slide Deck</a>

## Project Paper
- <a href="https://github.com/thowardIV/Forecasting-Temperature-Project/blob/main/assets/ForecastingTemperatureFinalReport.pdf">Project Paper</a>

## Preprocessing
- Combined `Year`, `Month`, and `Day` fields into a single monthly `date` index in SAS across all 252 observations
- Created a sequential time index (t) and 11 monthly dummy variables (month1 - month11, with December as the baseline) for regression modeling
- Masked holdout observations to missing during training across two validation windows:
  - **50-Month Holdout:** First 202 months training/ last 50 months testing
  - **Final 5-Month Holdout:** First 247 months training/ last 5 months testing (Aug 2020 - Dec 2020)
 
## Key Variables
`Temperature`, `date`, `Year`, `Month`, `Day`, `t`, `month1`-`month11`

