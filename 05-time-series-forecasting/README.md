# 05 · Time-Series Forecasting

**Level:** Intermediate  
**Prerequisites:** Modules 01–04 and basic time-series concepts

## Goals

- Build a forecasting dataset without using information from the future.
- Compare a learned model with naive and seasonal-naive baselines.
- Use chronological holdouts or rolling-origin validation.
- Analyze errors across time, forecast horizons and operating conditions.

## Lesson outline

1. Trend, seasonality, calendar effects and sampling frequency.
2. Lagged features and rolling statistics; prevent look-ahead leakage.
3. Chronological train/validation/test splits and rolling-origin evaluation.
4. Naive baselines, MAE/RMSE and horizon-specific error analysis.

## Lab · Forecast load or renewable generation

Choose a time series and forecast horizon. Start with a persistence or seasonal-naive forecast. Build lag/calendar features using only information available at forecast time, then compare one ML model. Plot predictions and errors over a held-out future period. State whether weather or other external features were available at prediction time.

## Deliverable

A forecast report with time zone, units, sampling frequency, horizon, split dates, baseline, model, metrics by horizon and limitations.
