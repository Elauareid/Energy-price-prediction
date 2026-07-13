# Day-ahead electricity price forecasting — NO5 (Bergen)

Forecasting the next day's hourly spot price in Norwegian price area **NO5** from price
history, calendar patterns, and weather.

This is step 1 of a two-part project.

## Data


[hvakosterstrommen.no](https://www.hvakosterstrommen.no/). Hourly spot price, NO5, 2023–2025 
[MET Frost](https://frost.met.no/). Hourly temperature and wind, Bergen (station SN50540). Free API, requires a client ID 

Data is fetched once and cached in `data/`, so the notebook runs from disk without hitting the APIs.

## Method

1. Gather price data.
2. Predict price for 2025 by different methods.
    1. Using hourly data from the day before.
    2. Using hourly data from the same day the week before.
    3. Using price difference from day before.
    4. Using a linear regressions model with one-hot encoding and features above.
    5. Using a XGBoost model with the features above and weather data.

## Results

MAE on the 2025 test set:

| Model | MAE (NOK/kWh) |
| Naive baseline (persistence) | 0.132 |
| Linear regression (calendar only) | 0.299 |
| Linear regression (calendar and last_24) | 0.147 |
| Linear regression (calendar, last_24 and difference) | 0.136 |
| XGBoost (difference, last_24, last_168) | 0.128 |
| XGBoost + temperature + wind | 0.122 |

## How to run

```bash
python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Open `notebooks/01_utforsk_data.ipynb` and run all cells. The notebook loads the cached data in
`data/`, so it runs without any API key.

To **re-fetch** the weather, get a free client ID from [frost.met.no](https://frost.met.no/auth/requestCredentials.html)
and put it in a file `frost_key.txt` in the project root (already git-ignored).

## Tech stack

Python · pandas · scikit-learn · XGBoost · matplotlib · requests · Jupyter

## Next steps

- Feed the forecast into the battery optimization model (predict-then-optimize).
- Tune hyperparameters on a proper validation split (train 2023 / validate 2024 / test 2025).
- Swap observed weather for the Yr forecast API to make the forecast fully realistic.

## Data attribution

- Spot price data from [hvakosterstrommen.no](https://www.hvakosterstrommen.no/).
- Weather data from the [Norwegian Meteorological Institute (MET Norway)](https://frost.met.no/), licensed under [NLOD](https://data.norge.no/nlod/en/2.0) / [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
