# Hotazel Steam: Forecasting Model Comparison

A regression analysis comparing two single-variable OLS models for forecasting monthly steam revenue, built in Python with `pandas`, `statsmodels`, and `matplotlib`.

## Overview

Hotazel Steam sells steam to industrial and residential customers. This notebook tests which of two candidate drivers better predicts monthly revenue:

- **Model 1** — revenue as a function of `production` (units of steam produced)
- **Model 2** — revenue as a function of `heatDD` (heating degree days)

Models are trained on 2011–2013 data and evaluated on held-out 2014 data using MAPE.

## Data

`AICPA_regressionAnalysisData.csv` — 48 monthly observations (Jan 2011 – Dec 2014), 6 columns:

| Column | Description |
|---|---|
| `type` | Split flag: `dt4training` (36 rows) or `dt4testing` (12 rows) |
| `date` | Month-end date |
| `revenue` | Monthly revenue (target variable) |
| `production` | Steam production volume |
| `coolDD` | Cooling degree days |
| `heatDD` | Heating degree days |

## Method

1. **Load and inspect** — read the CSV, confirm dtypes and null counts
2. **Convert dates** — cast `date` to datetime, plot revenue over time (clear seasonal winter peaks)
3. **Correlation check** — screen predictors before modelling
4. **Train/test split** — split on the `type` column rather than randomly, preserving chronological order
5. **Fit both models** — `sm.OLS` with an added constant, trained on 2011–2013
6. **Forecast and score** — predict 2014 revenue, compute MAPE for each model
7. **Visual comparison** — plot actual vs. both forecasts

## Correlations with Revenue

| Predictor | Correlation |
|---|---|
| `heatDD` | 0.69 |
| `production` | 0.63 |
| `coolDD` | −0.17 |

`coolDD` is weak and negatively signed, so it is excluded from both models.

## Results

| | Model 1 (production) | Model 2 (heatDD) |
|---|---|---|
| R² | 0.397 | 0.428 |
| Adj. R² | 0.379 | 0.411 |
| F-statistic | 22.35 | 25.44 |
| Prob (F-stat) | 3.86e-05 | 1.51e-05 |
| Coefficient | 18.99 | 9,991.26 |
| Intercept | 4,897,663.26 | 10,333,861.28 |

**Fitted equations**

```
Model 1:  revenue = 18.99 × production + 4,897,663.26
Model 2:  revenue = 9,991.26 × heatDD + 10,333,861.28
```

**Out-of-sample accuracy (2014)**

| Model | MAPE |
|---|---|
| Model 1 (production) | 25.42% |
| Model 2 (heatDD) | 21.65% |

**Model 2 wins** — heating degree days is the better single predictor, beating production by roughly 3.8 percentage points of MAPE.

## Interpretation Notes

- Model 2 tracks winter months well (Dec 2014 error: 3%) but breaks down in summer, when `heatDD` hits zero and the model can only ever predict the intercept
- Model 1 shows large condition number (1.47e+06), flagging potential numerical instability
- Neither model exceeds R² of 0.43 — a multivariate model combining `production` and `heatDD` is the obvious next step
- MAPE is computed as the mean of `|actual − predicted| / actual` across the 12 test months

## Requirements

```
pandas
numpy
matplotlib
statsmodels
```

## Running It

Place `AICPA_regressionAnalysisData.csv` in the same directory as the notebook, then run all cells in order.

## Author

Haaris Mian

---

Want me to save this as an actual `README.md` file you can drop straight into the repo?
