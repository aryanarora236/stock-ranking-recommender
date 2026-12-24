# Ranking S&P 500 stocks like a recommender

Weekly ranking of S&P 500 stocks with 12-1 momentum, a LightGBM ranker and a small transformer trained
with a ListNet loss, evaluated walk-forward out of sample (2016-2024) after costs.
Everything is in `ranking.ipynb`; outputs are written to `results/`.

## Run

```
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/jupyter notebook ranking.ipynb     # then Kernel > Restart & Run All
```

Prices and model scores are cached in `data/` (not committed), so the first run downloads prices from
yfinance and retrains both models, about 45 minutes, mostly the transformer. Later runs take under a minute.
Set `REFRESH = True` in the config cell to force a fresh download and retrain.

## Data

- Prices: [yfinance](https://github.com/ranaroussi/yfinance).
- Point-in-time S&P 500 membership: [fja05680/sp500](https://github.com/fja05680/sp500) (MIT), saved as
  `data/sp500_historical_components.csv`.
