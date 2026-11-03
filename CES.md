<!--
---
title: CES — Complex Exponential Smoothing
slug: CES
summary: Alternative to ETS using complex-valued smoothing parameters.
status: stable
applies_to: [r, python]
related: [ADAM, Persistence]
---
-->
# CES - Complex Exponential Smoothing

CES (Complex Exponential Smoothing) is an alternative to ETS that uses complex-valued smoothing parameters. It captures both the level and the "potential" of the time series, making it particularly useful for series with complex seasonal patterns or smooth trends without abrupt changes.

CES is available in both R (`ces()` / `auto.ces()`) and Python (`CES` / `AutoCES`). The Python port is a direct translation of the R algorithm and produces numerically equivalent results when the same NLopt version (`nlopt>=2.10.0`) is used on both sides.

## Function signatures

### R

```r
ces <- function(y, seasonality=c("none","simple","partial","full"), lags=c(frequency(y)),
                initial=c("backcasting","optimal","two-stage","complete","gradient"), a=NULL, b=NULL,
                loss=c("likelihood","MSE","MAE","HAM","MSEh","TMSE","GTMSE","MSCE","GPL"),
                h=0, holdout=FALSE, bounds=c("admissible","none"), silent=TRUE,
                model=NULL, xreg=NULL, regressors=c("use","select","adapt"), initialX=NULL, ...)

auto.ces <- function(y, seasonality=c("none","simple","partial","full"), lags=c(frequency(y)),
                     initial=c("backcasting","optimal","two-stage","complete","gradient"),
                     ic=c("AICc","AIC","BIC","BICc"),
                     loss=c("likelihood","MSE","MAE","HAM","MSEh","TMSE","GTMSE","MSCE","GPL"),
                     h=0, holdout=FALSE,
                     bounds=c("admissible","none"),
                     silent=TRUE, xreg=NULL, regressors=c("use","select","adapt"), ...)
```

### Python

```python
class CES:
    def __init__(
        self,
        seasonality: SEASONALITY_OPTIONS = "none",
        lags: Optional[List[int]] = None,
        initial: str = "backcasting",
        a: Optional[complex] = None,
        b: Optional[Union[complex, float]] = None,
        loss: Union[LOSS_OPTIONS, Callable[..., float]] = "likelihood",
        h: Optional[int] = None,
        holdout: bool = False,
        bounds: Literal["admissible", "none"] = "admissible",
        ic: Literal["AIC", "AICc", "BIC", "BICc"] = "AICc",
        verbose: int = 0,
        regressors: Literal["use", "select"] = "use",
        fi: bool = False,
        step_size: Optional[float] = None,
        nlopt_kwargs: Optional[Dict[str, Any]] = None,
        head_length: Optional[int] = None,
    ) -> None:

class AutoCES:
    def __init__(
        self,
        seasonality: Optional[List[str]] = None,
        lags: Optional[List[int]] = None,
        initial: str = "backcasting",
        ic: Literal["AIC", "AICc", "BIC", "BICc"] = "AICc",
        loss: Union[LOSS_OPTIONS, Callable[..., float]] = "likelihood",
        h: Optional[int] = None,
        holdout: bool = False,
        bounds: Literal["admissible", "none"] = "admissible",
        verbose: int = 0,
        **kwargs,
    ) -> None:
```

`nlopt_kwargs` holds the settings of the two optimisers that R takes in `...`: `B`, `lb`, `ub`, the first stage (`algorithm0`, default `"NLOPT_LN_BOBYQA"`, `maxeval0`, `maxtime0`, `xtol_rel0`, `xtol_abs0`, `ftol_rel0`, `ftol_abs0`) and the second stage (`algorithm`, default `"NLOPT_LN_NELDERMEAD"`, `maxeval`, `maxtime`, `xtol_rel`, `xtol_abs`, `ftol_rel`, `ftol_abs`). An unknown key raises a `ValueError`.

## Overview

Unlike traditional ETS models that require explicit trend specification, CES uses complex numbers to automatically capture both stationary and non-stationary behaviour. The model estimates complex smoothing parameters `a` (and `b`, for partial and full seasonality) that determine the dynamics. The transition is driven in companion-matrix form by the real and imaginary parts of those parameters, so a single complex coefficient encodes both the speed of level adaptation and the "momentum" carried into the next period.

## Seasonality Types

| Type | Code | Description |
|------|------|-------------|
| None | `"none"` | No seasonality, simple CES |
| Simple | `"simple"` | Lagged CES (uses t-m observation) |
| Partial | `"partial"` | Real seasonal component (additive-like) |
| Full | `"full"` | Complex seasonal component (adaptive) |

A seasonal CES needs a lag above 1 that fits in the sample: without one (`lags=1`, data without a
frequency in R, no `lags` in Python), it is CES(none), with a warning, in both languages. A lag
above the in-sample size is dropped first, as in `adam()`.

## Python Usage

```python
from smooth import CES, AutoCES
import numpy as np

y = ...  # e.g. the 144 monthly AirPassengers values

# Simple CES (no seasonality)
model = CES(seasonality="none", h=8, holdout=True)
model.fit(y)
fc = model.predict(h=8)

# Prediction intervals, through ADAM's forecaster as R's forecast() does
fc = model.predict(h=8, interval="prediction", level=[0.8, 0.95])

# CES with simple seasonality
model = CES(seasonality="simple", lags=[1, 12], h=18, holdout=True)
model.fit(y)
print(f"a = {model.a_}")        # complex smoothing parameter
print(model.model_name)         # e.g. "CES(simple)"

# CES with partial seasonality (real seasonal component)
model = CES(seasonality="partial", lags=[1, 12], h=18, holdout=True)
model.fit(y)
print(f"b = {model.b_}")        # real-valued for partial

# CES with full seasonality (complex seasonal component)
model = CES(seasonality="full", lags=[1, 12], h=18, holdout=True)
model.fit(y)

# Automatic seasonality selection
best = AutoCES(lags=[1, 12], h=18, holdout=True, ic="AICc").fit(y)
print(best.model_name)          # fit() returns the selected CES
print(best.ICs)                 # dict: IC of each candidate seasonality
fc = best.predict(h=18)
```

> **Note**: strict R-parity in the two-stage NLopt path (BOBYQA stage-1 → Nelder-Mead stage-2) requires `nlopt>=2.10.0`. Older NLopt versions still fit, but the stage-1 trajectory may diverge slightly from R; the Python `CES.fit()` emits a `RuntimeWarning` in that case.

## R Usage

```r
library(smooth)

# Simple CES (no seasonality)
ces(BJsales, h=8, holdout=TRUE)

# CES with simple seasonality
ces(AirPassengers, h=18, holdout=TRUE, seasonality="simple")

# CES with partial seasonality (additive-like)
ces(AirPassengers, h=18, holdout=TRUE, seasonality="partial")

# CES with full seasonality (most flexible)
ces(AirPassengers, h=18, holdout=TRUE, seasonality="full")

# Automatic seasonality selection
auto.ces(AirPassengers, h=18, holdout=TRUE)
```

### With External Regressors

> **Note**: External regressors go in `xreg` in R and in `X` of `fit()` / `predict()` in Python. Python supports `regressors="use"` and `"select"`; `"adapt"` is R-only. `"select"` works as in `adam()`: `stepwise()` selects the regressors on the in-sample errors of the model without them, and the model is refitted with the selected ones. The coefficients start from ALM with a trend on the observed values. See [[Explanatory-Variables]].

```r
# CES with explanatory variables (R)
ces(y, h=12, xreg=X, regressors="use")

# Automatic regressor selection (R)
ces(y, h=12, xreg=X, regressors="select")
```

```python
# CES with explanatory variables (Python)
model = CES(seasonality="partial", lags=[1, 12], h=12)
model.fit(y, X=X)
fc = model.predict(h=12, X=X_future)

# Automatic regressor selection (Python)
CES(seasonality="partial", lags=[1, 12], regressors="select").fit(y, X=X)
```

## Parameters

| Parameter | Type (R) | Type (Python) | Default | Description |
|-----------|----------|---------------|---------|-------------|
| `y` | vector/ts | NDArray | - | Time series data |
| `seasonality` | character | str (Literal) | `"none"` | Seasonality type: `"none"` / `"simple"` / `"partial"` / `"full"` |
| `lags` | numeric vector | List[int]/None | `frequency(y)` (R) / `[1]` (Python) | Seasonal lag(s) |
| `a` | complex | complex/None | NULL | First smoothing parameter (estimated if NULL/None) |
| `b` | complex | complex/float/None | NULL | Second smoothing parameter (estimated if NULL/None; real for partial, complex for full) |
| `initial` | character | str | `"backcasting"` | Initialisation method: `"backcasting"` / `"optimal"` / `"two-stage"` / `"complete"` / `"gradient"` |
| `loss` | character / function | str / callable | `"likelihood"` | Loss function: a name, or a custom function of `actual`, `fitted` and `B` (see [[Loss-Functions]]) |
| `h` | integer | int/None | 0 | Forecast horizon |
| `holdout` | logical | bool | FALSE | Use holdout validation |
| `bounds` | character | str | `"admissible"` | `"admissible"` (forecastability, see [[Bounds]]) or `"none"` |
| `ic` | character | str | `"AICc"` | Information criterion (`AutoCES` only in Python) |
| `xreg` (R) / `X` (Python) | matrix | NDArray/DataFrame | NULL/None | External regressors |
| `regressors` | character | str | `"use"` | How to handle regressors: `"use"` / `"select"` / `"adapt"` in R, `"use"` / `"select"` in Python |
| `initialX` | numeric vector | — | NULL | R only: fixed initial values of the regressors' parameters |
| `model` | ces object | — | NULL | R only: a previously estimated `ces()` model to reuse |
| `silent` / `verbose` | logical | int | TRUE / 0 | Printing during fitting |
| — / `fi` | — | bool | False | Python only: compute the Fisher Information in `fisher_information_` (R: `FI=TRUE` in `...`) |
| — / `step_size` | — | float/None | None | Python only: step of the Hessian behind the Fisher Information (R: `stepSize` in `...`) |
| — / `nlopt_kwargs` | — | dict/None | None | Python only: optimiser settings, see above (R: in `...`) |
| — / `head_length` | — | int/None | None | Python only: length of the head of backcasting (R: `headLength` in `...`) |

## Model Selection with auto.ces / AutoCES

`auto.ces()` (R) and `AutoCES` (Python) fit the candidate seasonality types in turn and select the best by information criterion. Both prune the seasonality pool by sample size before fitting (e.g. `"full"` is skipped if `n ≤ 2*frequency + 7`).

```r
# R: automatic selection between seasonality types
auto.ces(y, h=12, holdout=TRUE)

# R: specify which seasonality types to try
auto.ces(y, h=12, seasonality=c("none", "simple", "partial", "full"))
```

```python
# Python: automatic selection; fit() returns the selected CES
AutoCES(lags=[1, 12], h=12, holdout=True).fit(y)

# Python: restrict the pool
AutoCES(seasonality=["none", "partial"], lags=[1, 12], h=12).fit(y)
```

## Complex Parameters Interpretation

The complex smoothing parameters `a = a_r + i·a_i` have the following interpretation:

- **Real part (a_r)**: Controls the speed of adaptation to level changes
- **Imaginary part (a_i)**: Controls the "momentum" or potential energy in the system

The interplay between real and imaginary parts allows CES to capture both trending and oscillating behaviours without explicit trend specification.

## Advantages Over ETS

1. **No explicit trend selection**: CES automatically adapts to trends
2. **Fewer model variants**: Only 4 seasonality types vs 30 ETS models
3. **Long memory processes**: Performs well on time series without abrupt changes; has the long-memory property.

## Fitted Attributes

| Element (R) | Element (Python) | Type (R) | Type (Python) | Description |
|-------------|------------------|----------|---------------|-------------|
| `modelName()` | `model_name` | character | str | Full model name (e.g. `"CES(partial)"`, `"CESX(full)"`) |
| `parameters$a` | `a_` | complex | complex / list[complex] | First smoothing parameter (list for simple seasonality with multiple lags) |
| `parameters$b` | `b_` | complex / numeric | complex / float / list | Second smoothing parameter (partial/full only) |
| `persistence` | `persistence_vector` | complex vector | NDArray | Persistence vector built from `Re(a) ± Im(a)` (and `b`) |
| `transition` | `transition` | matrix | NDArray | Companion-form transition matrix F |
| `measurement` | `measurement` | matrix | NDArray | Measurement matrix W |
| `initial` | `initial_value` | list | Dict[str, NDArray] | Initial state values (`"nonseasonal"` / `"seasonal"` / `"xreg"` keys) |
| `states` | `states` | matrix | NDArray | State matrix over time |
| `fitted` | `fitted` | ts | NDArray | Fitted values |
| `residuals` | `residuals` | ts | NDArray | Residuals |
| `forecast` | `predict(h).mean` | ts | pd.Series | Point forecasts |
| `logLik` | `loglik` | numeric | float | Log-likelihood |
| `AIC` / `AICc` / `BIC` / `BICc` | `aic` / `aicc` / `bic` / `bicc` | numeric | float | Information criteria |
| `scale` | `scale` | numeric | float | Scale of the error, σ² (see [[Model-Information]]) |
| `B` | `coef` | vector | NDArray | All estimated parameters (names in `coef_names`) |
| `nParam` | `n_param` | matrix | NParam | Number of estimated parameters |
| `ICs` (auto.ces) | `ICs` (model returned by `AutoCES.fit()`) | numeric vector | Dict[str, float] | Information criteria for each candidate seasonality |

`AutoCES.fit()` returns the selected, fitted `CES` instance (not the `AutoCES` object), mirroring R's `auto.ces` returning the chosen `ces` object. Call `predict()`, `summary()` and the other methods on the returned model.

## Relationship to ADAM

CES is mathematically distinct from the ETS family covered by [[ADAM]] and [[ES]]: the smoothing parameters are complex-valued and the state evolves through a companion-form transition matrix rather than the additive/multiplicative ETS recursion. It still uses the same C++ `adamCore` engine for state-space filtering and forecasting in the Python port (the `_adamCore` pybind module), which is why fitted attributes such as `states` / `transition` line up with the rest of the package.

## References

- Svetunkov, I., Kourentzes, N., & Ord, J.K. (2022). Complex exponential smoothing. *Naval Research Logistics*, 69(5), 697-717. [DOI: 10.1002/nav.22074](https://doi.org/10.1002/nav.22074)

## See Also

### Related Functions
- [[ADAM]] - Main unified framework
- [[ES]] - Traditional Exponential Smoothing
- [[GUM]] - Generalised Univariate Model

### Parameter Documentation
- [[Loss-Functions]] - Loss function options
- [[Explanatory-Variables]] - Using external regressors
- [[Initialisation]] - State initialisation methods
- [[Bounds]] - Parameter restrictions
