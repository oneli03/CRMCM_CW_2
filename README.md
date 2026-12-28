# MSFT next day price prediction (6BUIS017W - Task A)

Predicts the next trading day's adjusted Microsoft closing price with linear regression (MA20, MA50)
and a random forest (MA20, EMA20, MA50, RSI). Both are compared with a baseline that predicts no change.
A further experiment tests a forest that predicts the gap between the next price and EMA20.

## Contents
- CRMCM2_TaskA.ipynb: all code, charts and results
- data/msft_daily.csv: the price data used (Yahoo Finance; see `data/extraction_date.txt`)
- outputs/: saved figures and result tables
- requirements.txt: package versions


The notebook always uses the saved price file (local copy first, then the copy in this repository), so results are reproducible. Random seed: 42.
## Results

Test period: 241 trading days, using indicators from 15 January to 30 December 2025.

| Rank | Model | Inputs | MAE ($) | RMSE ($) | R² |
|---|---|---|---|---|---|
| 1 | Simple rule (tomorrow = today) | Today's price | **4.48** | **6.52** | **0.983** |
| 2 | Random forest, EMA20 gap (follow-up experiment) | Four indicators | 6.23 | 8.59 | 0.971 |
| 3 | Linear regression | MA20, MA50 | 11.47 | 15.22 | 0.910 |
| 4 | Random forest, original | Four indicators | 42.17 | 50.45 | 0.010 |

MAE and RMSE are errors in dollars, so lower is better.

![Both models against the actual price](outputs/A7_comparison.png)

## Where to find each task

| Task | What the notebook does | Saved output |
|---|---|---|
| A1 | Plots the five-year price, rolling volatility and falls from the peak | `A1_price.png`, `A1_volatility_drawdown.png` |
| A2 | Calculates and validates four indicators | `A2_indicators.png`, `A2_feature_dataset.csv` |
| A3 | Splits the data by date and prevents leakage | `A3_split.csv` |
| A4 | Fits linear regression on MA20 and MA50 | Shown in the notebook |
| A5 | Tests the regression and examines its errors | `A5_linear_test.png`, `A5_errors.png` |
| A6 | Shows the fitted equation and checks its stability | Shown in the notebook |
| A7 | Tunes the random forest and compares the models | `A7_tuning.csv`, `A7_results.csv`, `A7_comparison.png`, `A7_feature_vs_algorithm.csv` |
| A7 follow-up | Tests a way to reduce the forest's error | `A7_improvement.csv`, `A7_improvement.png` |

## Data

| Item | Detail |
|---|---|
| Source | [Yahoo Finance](https://finance.yahoo.com/quote/MSFT/history/), downloaded with `yfinance` on 27 December 2026 |
| Price | Adjusted close, in US dollars |
| Period | 4 January 2021 to 31 December 2025 |
| Trading days | 1,255, with no missing prices or duplicate dates |
| Rows used for modelling | 1,205 |

Fifty rows are left out: the first 49, because MA50 needs 50 prices, and the last one, because it has no next day. Weekends and holidays are not filled in.

Over the period the price rose from $207.17 to $479.64 (131.5%). Its deepest fall from a peak was 37.1%, reached on 3 November 2022.

## Indicators

| Indicator | What it measures |
|---|---|
| MA20 | Average of the latest 20 closing prices |
| EMA20 | 20-day average that gives recent prices more weight |
| MA50 | Average of the latest 50 closing prices |
| RSI14 | Balance of recent gains and losses, from 0 to 100, using Wilder's smoothing |

Each indicator was calculated a second time with separate code, and the two sets of values matched.

## Method

**Split:** the earliest 963 rows train the models and the latest 241 test them. One row between them is removed, because its target is the first test day's price.

**Linear regression equation:**

```
Next-day price = 5.3451 + 1.2449 × MA20 − 0.2577 × MA50
```

MA20 and MA50 are very closely related (correlation 0.989, VIF 46.4), so the separate coefficients should be read with caution.

**Random forest tuning:** 18 combinations of settings were compared with five time-ordered folds, using training data only.

| Setting | Values tried | Original forest | EMA20 gap forest |
|---|---|---|---|
| Maximum depth | 4, 8, no limit | No limit | 4 |
| Minimum samples per leaf | 1, 5, 20 | 5 | 5 |
| Share of features per split | 0.5, 1.0 | 1.0 | 1.0 |
| Number of trees | 300 (fixed) | 300 | 300 |
| Validation RMSE ($) | | 22.44 | 6.34 |

## What the results show

**1. The original forest hit a ceiling.** It averages prices from its training data, so it cannot predict above the highest one, $458.57. The real price was higher on 145 of the 241 test days. Its average error was $61.03 on those days and $13.68 on the rest.

**2. The extra indicators helped, but the forest did not.** Running both algorithms on both sets of inputs separates the two effects:

| Test RMSE ($) | MA20, MA50 | All four indicators |
|---|---|---|
| Linear regression | 15.22 | 8.22 |
| Random forest | 62.23 | 50.45 |

**3. Changing the question reduced the error.** The follow-up forest predicts how far the next price will be from EMA20, then adds EMA20 back. This lets its predictions rise with the market.

![Original and improved random forest](outputs/A7_improvement.png)

**4. A high R² can mislead.** Linear regression scored 0.910, yet its RMSE was more than twice that of the simple rule.

## Repository contents

```
CRM_CM_CW_2-/
├── msft_prediction.ipynb     code, charts and results
├── README.md
├── requirements.txt          package versions
├── data/
│   ├── msft_daily.csv        saved price data
│   └── extraction_date.txt
└── outputs/                  7 charts and 6 result tables
```


