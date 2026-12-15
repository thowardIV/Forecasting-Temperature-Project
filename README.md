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

## Models & Performance Summary
| Model | 50-Month Test (MAPE / MAE / MSE) | 5-Month Test (MAPE / MAE / MSE) | Insights & Findings |
| --- | :---: | :---: | --- |
| Seasonal ARIMA `(1,1,1)(1,1,1)` | 10.110% / 1.359 / 3.081 | 11.913% / 1.324 / 2.159 | Captures broad seasonal movement using 1st-order and 12-step seasonal differencing, but produced the highest MAPE in both holdout windows and overpredicted late-2020 months. |
| Additive Winters | 8.615% / 1.250 / 2.495 | 9.885% / 1.148 / 1.882 | Best overall model: Achieved the lowest test MAPE, MAE, and MSE across both validation windows (plus lowest 5-month RMSE of `1.372`). Best matches the series' constant-amplitude seasonality. |
| Multiplicative Winters | 8.690% / 1.262 / 2.536 | 10.341% / 1.178 / 2.008 | Close runner-up with strong generalization (5-month RMSE: `1.417`), though allowing seasonal swings to scale with series level slightly trailed the additive form. |
| Multiple Regression | 8.699% / 1.268 / 2.540 | 11.082% / 1.246 / 2.232 | Strong baseline (Adjusted R2=0.9219R^2 = 0.9219R2=0.9219, VIF<10\\text{VIF} < 10VIF<10) with the lowest in-sample fit MAPE (`8.315%`) and fit MSE (`2.461`) on the 50-month split, but higher squared error on the final 5-month holdout. |

## Visual Insights

### 1. Exploratory Time-Series & Seasonality Diagnostics
| Monthly Temperature Time-Series Plot | Autocorrelation Function (ACF) Plot |
| :---: | :---: |
| ![Monthly Temperature Time-Series Plot](assets/TimeSeries.png) | ![Autocorrelation Function (ACF) Plot](assets/TempACFPlot.png) |
| *Strong indicator of seasonality with no trend.* | *Confirms seasonality with spikes every 12 lags.* |

### 2. Holdout Forecast Comparisons
| All Models vs. Actual Temperature Plot (Final 5-Month Holdout) | Additive Winters Predicted vs. Actual Full Time Series |
| :---: | :---: |
| ![All Models vs. Actual Temperature Plot (Final 5-Month Holdout)](assets/TempPrevsActPlot.png) | ![Additive Winters Predicted vs. Actual Full Time Series](assets/TempAddWinPrevsActPlot.png) |
| *All four models track the late 2020 upward trend with Additive Winters staying closest to actual temperatures.* | *Additive Winters closely mirrors the repeating 12 month cycle across 2000-2020*|

## Key Insights & Practical Recommendations
1. **Seasonality Structure (Additive vs. Multiplicative):**
   - Both the time-series plot and ACF confirmed a highly regular 12 month cycle with no clear trend and consistent seasonality
   - Because seasonal amplitude stayed roughly consistent, Additive Winters consistently outperformed Multiplicative Winters,
2. **Model Selection & Out-of-Sample Generalization:**
   - Relying solely on in-sample fit would have favored Multiple Regression, which had the lowest fit MAPE (`8.135%`) and fit MSE (`2.461`) in the 50 month split
   - Evaluating across both a 50 month and 5 month holdout showed that Additive Winters generalized best while being more parsimonious than Seasonal ARIMA and requiring fewer estimated terms than regression
3. **Commercial Application & Future Work:**
   - **Operational Planning:** Reliable monthly temperature forecasts can support seasonal inventory, energy demand, and scheduling decisions in weather sensiive industries,
   - **Next Steps:** Future iterations can incorporate additional meteorological predictors from the dataset (such as rainfall, relative humidity, and specific humidity) into regression models. We could also evaluate performance across rolling or varied forecast horizons.



