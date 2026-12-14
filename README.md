# Cinema Audience Forecasting

Forecasting daily audience counts for ~827 cinema theatres across India.
Ranked 679 / 2,592 (top 27%) in a 3-month forecasting competition.

## Problem
Predict daily audience per theatre from online (BookNow) and counter
(CinePOS) booking data, theatre metadata and calendar information.

## Approach
1. EDA of 8 datasets: missing values, target skew, day-of-week pattern
2. Mapped CinePOS and BookNow theatre IDs and aggregated bookings to theatre-date level
3. Engineered 50+ features: calendar, booking lead-time, lag (1-28 days),
   rolling-window statistics, theatre and weekday baselines
4. Time-based validation (last 2 months held out)
5. Compared Random Forest, LightGBM, XGBoost; tuned the best with randomized search

## Results
| Model | Validation R2 |
|---|---|
| Random Forest | 0.559 |
| LightGBM | 0.557 |
| XGBoost | 0.544 |
| Tuned Random Forest | 0.560 |
Baseline: 0.34

## Limitations and next steps
- Lag/rolling features at test time use last known values (recursive forecasting would be better)
- Baseline statistics should be computed on training data only
- Larger hyperparameter search with time-series CV

## Data
Not included. Download from the competition page: <link>

## How to run
pip install -r requirements.txt
Open notebooks/cinema_forecasting.ipynb
