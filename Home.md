<!--
---
title: smooth Wiki
slug: Home
summary: Wiki home. Function index, R↔Python parity matrix, links to parameter and method pages.
status: stable
applies_to: [all]
related: [Glossary, Roadmap, Installation, Resources, R-Python-differences]
---
-->

# smooth Wiki

The **smooth** package implements Single Source of Error (SSOE) state-space models for forecasting and time series analysis. It is available for both R (CRAN) and Python (PyPI, port in active development).

## Navigation aids

- [Glossary](Glossary.md) — terminology and overloaded names (`ar` vs `ar_order` vs `AR` vs `"ar"`, ETS letters, state-component names).
- [Roadmap](Roadmap.md) — what is R-only or not yet ported to Python.
- [R-Python-differences](R-Python-differences.md) — numerical-parity status between the two implementations.
- [Installation](Installation.md) — installation instructions.
- [Resources](Resources.md) — academic references and DOIs.
- `llms.txt` (machine-readable index of every wiki page).

## Quick Links

- [CRAN Package](https://cran.r-project.org/package=smooth)
- [PyPI Package](https://pypi.org/project/smooth/)
- [GitHub Repository](https://github.com/config-i1/smooth)
- [ADAM Online Book](https://openforecast.org/adam/)

## Forecasting functions

| Function | R | Python | Description |
|---|---|---|---|
| [ADAM](ADAM.md) | `adam()` | `ADAM` | Unified ETS + ARIMA + regression in SSOE form. |
| [AutoADAM](AutoADAM.md) | `auto.adam()` | `AutoADAM` | Automatic distribution and ARIMA-order selection. |
| [ES](ES.md) | `es()` | `ES` | Exponential Smoothing wrapper for ADAM. |
| [CES](CES.md) | `ces()`, `auto.ces()` | `CES`, `AutoCES` | Complex Exponential Smoothing. |
| [MSARIMA](MSARIMA.md) | `msarima()`, `auto.msarima()` | `MSARIMA`, `AutoMSARIMA` | Multiple Seasonal ARIMA. |
| [SSARIMA](SSARIMA.md) | `ssarima()` | — | State Space ARIMA. *R-only — see [Roadmap](Roadmap.md).* |
| [GUM](GUM.md) | `gum()` | — | Generalised Univariate Model. *R-only — see [Roadmap](Roadmap.md).* |
| [SMA](SMA.md) | `sma()` | `SMA` | Simple Moving Average. |
| [OM](OM.md) | `om()`, `omg()`, `auto.om()`, `oes()` | `OM`, `OMG`, `AutoOM` | Occurrence model for intermittent demand. |

### Utility

| Function | R | Python | Description |
|---|---|---|---|
| [msdecompose](msdecompose.md) | `msdecompose()` | `msdecompose()` | Multiple seasonal decomposition. |

## Getting Started

### Python

```python
from smooth import ADAM, AutoADAM, ES, msdecompose

# Automatic ETS model selection
model = ADAM(model="ZXZ", lags=12)
model.fit(y)
forecasts = model.predict(h=12)

# Automatic distribution and ARIMA selection
model = AutoADAM(model="ZZZ", lags=[1, 12],
                 orders={"ar": 2, "i": 2, "ma": 2})
model.fit(y)

# Simple Exponential Smoothing
model = ES(model="ZXZ")
model.fit(y)

# Time series decomposition
result = msdecompose(y, lags=[12], type='additive')
```

### R

```r
library(smooth)

# Automatic model selection
model <- adam(y, model="ZXZ", lags=12)
forecast(model, h=12)

# Automatic distribution and ARIMA selection
model <- auto.adam(y, model="ZZZ",
                   orders=list(ar=2, i=2, ma=2, select=TRUE),
                   distribution=c("dnorm","dlaplace","ds"))

# Exponential Smoothing
model <- es(y, model="ZXZ", h=12)
```

[ADAM](ADAM.md) is the entry point for most forecasting tasks. It provides unified ETS + ARIMA + regression, multiple seasonality, several error distributions, intermittent-demand handling, external regressors, and automatic selection.

## Parameter pages (shared across functions)

| Page | Parameters documented |
|---|---|
| [Model-Specification](Model-Specification.md) | `model`, ETS taxonomy, automatic-selection codes |
| [Orders-and-Lags](Orders-and-Lags.md) | `orders`, `lags`, `ar_order` / `i_order` / `ma_order` |
| [Loss-Functions](Loss-Functions.md) | `loss` (likelihood, MSE, MAE, HAM, multi-step, LASSO, RIDGE, custom) |
| [Bounds](Bounds.md) | `bounds` and stability conditions on smoothing parameters |
| [Initialisation](Initialisation.md) | `initial` (backcasting / optimal / two-stage / complete / provided) |
| [Persistence](Persistence.md) | `persistence` (alpha, beta, gamma, delta), `phi` |
| [Explanatory-Variables](Explanatory-Variables.md) | `formula`, `xreg`, `X`, `regressors` |
| [Model-Estimation](Model-Estimation.md) | optimiser, IC, Hessian, advanced options |

## Method pages (extractors on fitted models)

| Page | Methods documented |
|---|---|
| [Fitted-Values-and-Forecasts](Fitted-Values-and-Forecasts.md) | `fitted`, `actuals`, `forecast` / `predict` |
| [Coefficients-and-Parameters](Coefficients-and-Parameters.md) | `coef`, `confint`, `vcov`, `coefbootstrap` |
| [Residuals-and-Errors](Residuals-and-Errors.md) | `residuals`, `rstandard`, `rstudent`, `rmultistep`, `multicov`, `outlierdummy` |
| [Likelihood-and-Information-Criteria](Likelihood-and-Information-Criteria.md) | `logLik`, `AIC` / `BIC` / `AICc` / `BICc`, `accuracy`, `pls` |
| [Model-Information](Model-Information.md) | `nobs`, `nparam`, `sigma`, `modelType`, `modelName`, `orders`, `lags` |
| [Visualisation-and-Output](Visualisation-and-Output.md) | `print`, `summary`, `plot`, `xtable` |
| [Refitting-and-Reforecasting](Refitting-and-Reforecasting.md) | `reapply`, `reforecast` |
| [Scale-Model](Scale-Model.md) | `sm` — R-only ([Roadmap](Roadmap.md)) |
| [Simulation-Functions](Simulation-Functions.md) | `sim.*` family — R-only ([Roadmap](Roadmap.md)) |

## Functionality matrix

| Capability | Wiki page |
|---|---|
| Estimate ETS (fixed type) | [ADAM](ADAM.md), [ES](ES.md) |
| ETS model selection (default pool) | [ADAM](ADAM.md), [ES](ES.md) |
| ETS selection from a user-supplied pool | [ADAM](ADAM.md), [ES](ES.md) |
| AIC-weighted combination of ETS forecasts | [ADAM](ADAM.md), [ES](ES.md) |
| ADAMX (fixed regressors) | [Explanatory-Variables](Explanatory-Variables.md) |
| ADAMX (stepwise regressor selection) | [Explanatory-Variables](Explanatory-Variables.md) |
| ADAMX (adaptive — time-varying regressor coefficients) | [Explanatory-Variables](Explanatory-Variables.md) |
| Multiple seasonal ETS (e.g. daily + weekly) | [ADAM](ADAM.md), [ES](ES.md) |
| Point forecasts (mean / median) | [Fitted-Values-and-Forecasts](Fitted-Values-and-Forecasts.md) |
| Prediction intervals (analytical / simulated / semiparametric) | [Fitted-Values-and-Forecasts](Fitted-Values-and-Forecasts.md) |
| Cumulative forecasts | [Fitted-Values-and-Forecasts](Fitted-Values-and-Forecasts.md) |
| ARIMA (fixed orders) | [MSARIMA](MSARIMA.md), [ADAM](ADAM.md) |
| ARIMA (automatic order selection) | [AutoADAM](AutoADAM.md), [MSARIMA](MSARIMA.md) |
| Multiple seasonal ARIMA | [MSARIMA](MSARIMA.md), [ADAM](ADAM.md) |
| ETS + ARIMA combined | [ADAM](ADAM.md), [AutoADAM](AutoADAM.md) |
| Advanced loss functions | [Loss-Functions](Loss-Functions.md) |
| Fixed error distribution | [ADAM](ADAM.md), [ES](ES.md) |
| Automatic distribution selection | [AutoADAM](AutoADAM.md) |
| Outlier detection (use all) | [AutoADAM](AutoADAM.md), [ADAM](ADAM.md) |
| Outlier detection (stepwise) | [AutoADAM](AutoADAM.md), [ADAM](ADAM.md) |
| Occurrence model (intermittent demand) | [OM](OM.md) |
| Scale model (heteroscedasticity) | [Scale-Model](Scale-Model.md) — R-only |
| Diagnostic plots | [Visualisation-and-Output](Visualisation-and-Output.md) |
| Multi-step forecast errors | [Residuals-and-Errors](Residuals-and-Errors.md) |

## Numerical equivalence

The R and Python implementations produce identical results to machine precision across most outputs (coefficients, log-likelihood, fitted values, residuals, forecasts, information criteria, and `vcov` / `confint` / `summary` for `OM`, `OMG`, and `ADAM` with `initial="backcasting"`). The remaining gap is on `vcov` for `initial="optimal"` / `"two-stage"` ADAM, at the finite-difference Hessian floor (~1e-3 relative). See [R-Python-differences](R-Python-differences.md).
