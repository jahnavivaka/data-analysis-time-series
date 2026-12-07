# A Comparative Study of Forecasting Models for Household Electricity Demand Forecasting

## Project Overview

This project investigates and compares different time-series forecasting techniques to predict household electricity consumption for the next 24 hours using historical electricity usage data.

The study explores benchmark forecasting methods, statistical models, machine learning and a time-series foundation model (Chronos) to evaluate their forecasting performance and identify suitable approaches for household electricity demand prediction.

## Dataset

**Dataset:** Individual Household Electric Power Consumption

**Source:** UCI Machine Learning Repository

https://doi.org/10.24432/C58K54

The dataset contains household electricity consumption measurements recorded at one-minute intervals.

### Data Pre-processing
- Checked and handled missing values.
- Interpolated short periods of missing observations.
- Carefully handled longer missing periods.
- Converted the data into hourly observations.
- Selected `Global_active_power` as the target variable.

## Exploratory Data Analysis

Exploratory Data Analysis (EDA) was performed to understand electricity consumption patterns.

The analysis included:
- Hourly electricity consumption visualisation.
- Time-series trend analysis.
- Seasonal decomposition.
- Stationarity testing using the Augmented Dickey-Fuller (ADF) test.
- ACF and PACF plots to examine autocorrelation.

The analysis identified repeated daily electricity consumption patterns, supporting the use of seasonal forecasting models.

## Forecasting Models

The following models were implemented and evaluated.

### 1. Benchmark Forecasting Models
Five benchmark approaches were considered:
- Mean Forecast
- Naive Forecast
- Daily Seasonal Naive
- Weekly Seasonal Naive
- Drift Forecast

These models established baseline forecasting performance for comparison with more advanced approaches.

### 2. SARIMA Model

A Seasonal Autoregressive Integrated Moving Average (SARIMA) model was developed to capture daily seasonal patterns in household electricity consumption.

Model parameters were selected using grid search and Akaike Information Criterion (AIC). The model generated 24-hour forecasts with confidence intervals.

### 3. SARIMAX Model

SARIMAX was developed by incorporating additional measured variables:

- Global_reactive_power
- Voltage
- Global_intensity

The objective was to investigate whether additional explanatory variables could improve forecasting accuracy.

### 4. Random Forest Regression

A Random Forest Regressor was implemented as a feature-based machine learning model.

The model used historical electricity consumption, lagged observations and time-based features to learn electricity usage patterns. The last 14 days were used as the testing period.

### 5. Chronos Foundation Model

Chronos, a pre-trained time-series foundation model, was used to forecast household electricity consumption.

The model used 512 historical hourly observations and generated multiple forecast samples. The median of the generated samples was selected as the final 24-hour forecast.

## Model Evaluation

The models were evaluated using the following metrics:

- **MAE:** Mean Absolute Error
- **RMSE:** Root Mean Squared Error
- **MAPE:** Mean Absolute Percentage Error
- **ME:** Mean Error

## Results and Model Comparison

The following table summarises the final reported model evaluation results.

| Model | MAE | RMSE | MAPE (%) |
|---|---:|---:|---:|
| Mean | 0.8058 | 0.8914 | 127.4615 |
| Naive | 0.8835 | 1.2056 | 58.1204 |
| Seasonal Naive | 0.4632 | 0.6799 | 55.3918 |
| Moving Average | 0.8058 | 0.8828 | 136.6907 |
| SARIMA | 0.5413 | 0.6406 | 78.0121 |
| SARIMAX | 0.4482 | 0.6219 | 58.5624 |
| Random Forest | 0.6111 | 0.6944 | 106.9008 |
| Chronos | 0.5861 | 0.9151 | 47.5976 |

**Key Findings:**

- SARIMAX achieved the lowest MAE (0.4482) and RMSE (0.6219).
- Seasonal Naive provided a strong benchmark performance.
- Chronos achieved the lowest MAPE (47.5976%) among the compared models.
- No single model performed best across every evaluation metric.

## Technologies and Libraries Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn
- PyTorch
- Chronos

## Project Execution

1. Open the Google Colab notebook using the link below.
2. Load the household electricity consumption dataset.
3. Execute the data preprocessing and exploratory analysis sections.
4. Perform stationarity testing and seasonal analysis.
5. Train and evaluate the benchmark forecasting models.
6. Implement SARIMA and SARIMAX models.
7. Train the Random Forest model using engineered features.
8. Generate forecasts using the Chronos foundation model.
9. Compare model performance using evaluation metrics and forecast visualisations.

## Limitations and Future Improvements

The models may not accurately predict sudden changes in household electricity consumption. Future improvements could include extending the testing period, incorporating weather-related variables, exploring additional machine learning models such as XGBoost and LSTM, and evaluating models using future exogenous variables that are genuinely available at prediction time.

## Conclusion

This study demonstrates the application of statistical, machine learning and foundation models for household electricity demand forecasting. SARIMAX achieved the lowest MAE and RMSE, while Chronos achieved the lowest MAPE. However, the availability of future explanatory variables and differences in model performance across evaluation metrics must be considered before selecting a model for practical forecasting.

## Author

**Jahnavi Vaka**

MSc Data Science  
University of Hertfordshire

**Google Colab:**  
https://colab.research.google.com/drive/1Tyt070OA26aLyKuGK9XDvs6SHTgbiOz7?usp=sharing



