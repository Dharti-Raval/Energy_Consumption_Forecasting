# Energy_Consumption_Forecasting

Developed an end-to-end time series forecasting pipeline on household energy consumption data (hourly granularity)
Performed extensive feature engineering: lag features, rolling statistics, cyclical time encoding, and trend-based transformations
Implemented and tuned XGBoost (tree-based model) using time-series cross-validation and randomized search
Built a Bidirectional LSTM model to capture temporal dependencies in sequential data
Designed an ensemble model (linear blending) combining ML and deep learning predictions for improved accuracy
Evaluated performance using RMSE, MAE, and R², with ensemble outperforming individual models
Applied SHAP explainability to interpret feature importance and model behavior
Conducted residual analysis and seasonal decomposition to uncover trends and weekly patterns
Generated reliable 7-day and 30-day future forecasts for energy consumption
