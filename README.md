# MSFT next-day price prediction (6BUIS017W, Task A)

Predicts the next trading day's adjusted Microsoft closing price with linear regression (MA20, MA50)
and a random forest (MA20, EMA20, MA50, RSI). Both are compared with a baseline that predicts no change.
A further experiment tests a forest that predicts the gap between the next price and EMA20.

## Contents
- `msft_prediction.ipynb`: all code, charts and results
- `data/msft_daily.csv`: the price data used (Yahoo Finance; see `data/extraction_date.txt`)
- `outputs/`: saved figures and result tables
- `requirements.txt`: package versions

## How to run
1. `pip install -r requirements.txt jupyter`
2. Open `msft_prediction.ipynb` and choose **Run All**.

The notebook always uses the saved price file (local copy first, then the copy in this repository), so results are reproducible. Random seed: 42.
