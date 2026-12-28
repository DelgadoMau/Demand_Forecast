# Weekly Demand Forecast

A forecasting model that estimates the weekly demand of a tools category for the next 12 months, under three scenarios.

> **The data is fictitious.** This project shows a working method, not results from a real operation.

## Problem

Planning purchases and inventory requires knowing how much will be sold. The goal is to forecast 52 weeks of demand from just over two years of history, and to compare different models using only past information to predict the future.

## Data

`demand_data.csv` contains 118 weeks, from December 30, 2019 to March 28, 2022.

| Variable | Description |
|---|---|
| `ds` | First day of the week |
| `y` | Units sold |
| `price` | Average selling price |
| `opu` | Share of the category's products on promotion |
| `holidays` | Number of holidays in the week |
| `cyber` | 1 if there was a cyber sales event |
| `mobility` | Google mobility indicator (pandemic effect) |
| `oil_price`, `copper_price` | Oil and copper prices |
| `perc_zero_stock` | Share of stores with stockouts |

## Method

1. **Exploration and cleaning**, with every decision explained.
2. **Split by date**: 104 weeks to train (2020 and 2021) and the last 13 weeks to test (January to March 2022).
3. **A single scikit-learn Pipeline** with error correction, imputation, scaling, encoding and model, to prevent data leakage.
4. **GridSearchCV with time series cross-validation** (4 rounds of 13 weeks) to compare Ridge, Random Forest and Gradient Boosting. The metric is the mean absolute error (MAE).
5. **Models saved with joblib**, then loaded to run the test against a baseline: always predicting the training average.
6. **Retraining on the 117 usable weeks**, with the same hyperparameters, to forecast April 2022 to March 2023.

## Assumptions

**Data cleaning**

- The demand of 47,912,000 units (August 10, 2020) is a typing error and is corrected to 47,912.
- The week with zero demand (January 27, 2020) is a recording error and is excluded.
- Prices of 0 or above 60,000 are errors. They are treated as missing and imputed with the median.
- Promotion is used as a yes/no variable, because it takes only three values.
- Oil and copper prices are left out: they are highly correlated (0.88) and their future values would have to be assumed.

**Forecast**

- Price, stockouts and mobility stay at the median of the last 13 weeks.
- Promotions, cyber events and holidays fall in the same weeks as the previous year.
- Only price and stockouts change between scenarios:

| Scenario | Price | Stores with stockouts |
|---|---|---|
| Base | 29,106 | 3.2% |
| Optimistic | 32,017 (+10%) | 1.6% |
| Pessimistic | 26,196 (-10%) | 15.0% |

The optimistic scenario uses a higher price because, in this data, higher prices are associated with higher sales. This is a correlation, not a causal effect.

## Results

| Model | Validation MAE | Test MAE | Test RMSE | Test error % |
|---|---|---|---|---|
| **Gradient Boosting** | **7,911** | 5,624 | 6,508 | 37.1% |
| Ridge | 9,848 | **4,518** | **6,390** | **29.8%** |
| Random Forest | 10,005 | - | - | - |
| Baseline (average) | - | 6,526 | 6,773 | 43.0% |

Error % is the MAE divided by the average weekly sales in the test. Only the two models with the lowest validation error went on to the test.

Gradient Boosting had the lowest validation error and is the main model. Ridge did better in the test, but 13 weeks is too short a period to pick a winner, so both are kept.

![Actual and predicted sales in test](images/test_predictions.png)

Forecast for the 52 weeks from April 2022 to March 2023, in units:

| Scenario | Gradient Boosting | Ridge |
|---|---|---|
| Base | 1,345,354 | 1,276,392 |
| Optimistic | 1,362,438 (+1.3%) | 1,363,056 (+6.8%) |
| Pessimistic | 1,176,649 (-12.5%) | 1,129,498 (-11.5%) |

![Sales forecast by scenario](images/forecast.png)

## Saved models (joblib)

| File | Content | Purpose |
|---|---|---|
| `final_models.joblib` | Gradient Boosting and Ridge trained on the 104 training weeks | Freeze the models evaluated in the test |
| `forecast_models.joblib` | The same models trained on all 117 weeks | Generate the forecast |

The Pipelines use two functions defined in the notebook, `flag_errors` and `create_seasonality`. To load the files from another notebook or script, define those functions there first:

```python
import joblib

# Define flag_errors and create_seasonality first (copy them from the notebook)
models = joblib.load("forecast_models.joblib")
sales = models["Gradient Boosting"].predict(weeks)
```

`weeks` is a table with the columns `ds`, `price`, `perc_zero_stock`, `holidays`, `mobility`, `promo` and `cyber`, prepared as in the notebook. The files should be opened with the versions listed in `requirements.txt`. As with any joblib file, only load them if you trust their source.

## Limitations

- There are just over two years of data, marked by the pandemic and by stockouts. The forecast is useful for the overall level of sales, not for weekly peaks.
- The test uses the actual price, stockouts and mobility of those weeks. In a real forecast these values must be assumed, so the error could be higher.
- With stockouts, sales probably underestimate real demand.
- The models should not be used to set prices.
- The week number goes from 52 to 1 at the start of the year, so the drop in January 2023 appears abruptly.

## How to run it

Requires Python 3.12 or later.

```bash
pip install -r requirements.txt
jupyter notebook demand_forecast.ipynb
```

The CSV file must be in the same folder as the notebook.

## Contents

| File | Description |
|---|---|
| `demand_forecast.ipynb` | Full analysis, from exploration to conclusions |
| `demand_data.csv` | Fictitious data |
| `final_models.joblib`, `forecast_models.joblib` | Trained models |
| `requirements.txt` | Libraries and versions |
| `images/` | Charts used in this README |

## Author

Mauren Delgado Mora
