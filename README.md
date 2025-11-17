# Job Duration Forecasting
This project builds machine learning models to forecast job durations using historical engineer, appliance, and diagnostic data. It was developed as part of a technical assessment and demonstrates an end-to-end workflow including data exploration, model building, hyperparameter tuning and final forecasting.

# Objective
The goal was to:
* Build a predictive model using cv_train.csv
* Forecast job durations for new jobs in cv_forecast.csv
* Populate the Job_Duration_Forecast column with predictions
  
The dataset included engineer identifiers, appliance categories, appliance model codes and four levels of diagnostic hierarchy.

# Exploratory Analysis
Key findings from initial analysis:
1. Strong engineer influence
Engineer ID was the most predictive feature.
This indicates variations in experience, speed, or job allocation complexity.

<img width="1160" height="593" alt="Job Duration by Top 15 Engineers" src="https://github.com/user-attachments/assets/74f4cec3-7f0c-4474-a493-10255c3f8d7b" />

2. Weak impact from diagnostic hierarchy
Despite domain relevance, diag_lv1–diag_lv4 contributed little to model performance.

3. Target distribution was skewed
Most jobs took 20–60 minutes, with a long tail of outliers (up to 370+ minutes).
<img width="972" height="581" alt="Distribution of Job Durations" src="https://github.com/user-attachments/assets/cec24921-413c-4e98-bbd5-52956b2ac394" />

# Modelling Approach
Three ensemble models were trained:
1. Random Forest Regressor

Baseline non-linear model
* MAE ≈ 12.75
* R² ≈ 0.12

2. XGBoost Regressor

Best performing model after hyperparameter tuning
* MAE ≈ 11.97
* Robust to outliers and highly non-linear interactions

3. LightGBM Regressor

Efficient and competitive
* MAE ≈ 12.00

# Why MAE?
Mean Absolute Error was chosen because:
* It is intuitive (minutes of error per prediction)
* It is robust to outliers compared with MSE
* It aligns with operational goals (better estimate of real job time)

# Final Model
The tuned XGBoost model was selected for the final forecasts:

Best XGBoost Params:
{
    'colsample_bytree': 0.7,
    'learning_rate': 0.01,
    'max_depth': 10,
    'min_child_weight': 3,
    'n_estimators': 600,
    'subsample': 0.9
}

# Results
The file cv_forecast_completed.csv contains all predicted durations for the 1,600 jobs.

These predictions were generated using the final XGBoost model fitted on the full training dataset.

# Limitations & Future Improvements
* Additional domain features (fault severity, parts required, travel time) could improve accuracy.
* Outliers could be modelled separately using mixture models or quantile regression.
* Diagnostic hierarchy features might need domain-guided transformations.


Rishi Kulkarni
