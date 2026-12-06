# Forecasting Irish Hospital Waiting Lists

This is the code and data from my MSc Data Analytics thesis at TUS (Technological University of the Shannon: Midlands Midwest). My supervisor was Orla Watson.

The thesis title is *Forecasting Inpatient and Day-Case Hospital Waiting Lists in Ireland: A Comparative Study of Time-Series and Machine Learning Models*.

## What I wanted to find out

Waiting lists are a big problem in the Irish health system, and I wanted to see if they can be forecast well enough to help with planning. I compared four models, two classical time-series models (ARIMA and SARIMA) and two machine learning models (Random Forest and XGBoost), and tried to answer two questions:

1. How accurately can each model predict the monthly number of people on the inpatient and day-case waiting list in Ireland?
2. Which model works best for patients who have been waiting 18 months or more?

## Data

Everything comes from the NTPF (National Treatment Purchase Fund) open data. I used two files:

- `by_hosiptal_waiting_time.csv`: waiting list numbers by hospital and time band, January 2014 to April 2026
- `By_specality_data.csv`: waiting list numbers by specialty and age group, April 2021 to April 2026



## How I did it

I cleaned the two files and added them up into monthly national totals, plus a separate series for the 18+ month group. Then I did some exploring: trends, seasonality, decomposition, ADF tests for stationarity and ACF/PACF plots.

For ARIMA and SARIMA I picked the orders with a grid search on AIC. For Random Forest and XGBoost I built lag features (1, 3, 6 and 12 months), rolling averages and calendar features, and tuned them with GridSearchCV and TimeSeriesSplit.

The train/test split is by date, not random. Everything before January 2023 is training and everything after is testing. I scored the models with MAE, RMSE and MAPE.

## Results

For the national monthly waiting list, SARIMA was clearly the best.

| Model | MAE | RMSE | MAPE |
|---|---|---|---|
| SARIMA (0,1,1)(1,1,1,12) | 5,116.70 | 5,559.35 | 5.63% |
| Random Forest | 9,770.52 | 13,822.84 | 9.58% |
| XGBoost | 11,270.44 | 15,608.65 | 11.10% |
| ARIMA (1,1,0) | 11,333.67 | 15,050.01 | 11.27% |

For patients waiting 18+ months the answer was different. XGBoost had the lowest MAE and RMSE, while ARIMA was a tiny bit better on MAPE (9.64% vs 9.66%). SARIMA did badly here, with a MAPE of 33.55%, even though it had the lowest AIC. So a good AIC didn't mean good forecasts on new data.

| Model | MAE | RMSE | MAPE |
|---|---|---|---|
| XGBoost | 713.28 | 851.84 | 9.66% |
| ARIMA (0,1,2) | 756.87 | 861.86 | 9.64% |
| SARIMA | 2,534.61 | 2,658.00 | 33.55% |

I also tried the models on ten large hospitals and four specialties. XGBoost had the lowest RMSE in 7 of the 10 hospitals. For specialties it depended: Random Forest did best for General Surgery, Orthopaedics and Urology, and ARIMA for Ophthalmology.

My main takeaway is that no single model was best everywhere. SARIMA suits the smooth, seasonal national totals, and XGBoost handles the messier long-wait numbers better.

## Limitations

I only used the waiting list numbers themselves. I didn't include things like staffing, bed capacity or other factors that probably affect waiting lists. In future I'd like to try LSTM models and an ensemble of SARIMA and XGBoost.

## Contact

Harshath Kumar Reddy Katta
LinkedIn: https://www.linkedin.com/in/katta-harshath-kumar-reddy-41740127a/
