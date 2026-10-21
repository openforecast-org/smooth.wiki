<!--
---
title: ES — Exponential Smoothing
slug: ES
summary: Wrapper around ADAM for pure ETS models without ARIMA components.
status: stable
applies_to: [r, python]
related: [ADAM, Model-Specification, Persistence]
---
-->
# ES - Exponential Smoothing

ES (Exponential Smoothing) is a wrapper around [[ADAM]] that provides a simplified interface for pure ETS (Error-Trend-Seasonal) models without ARIMA components.

## Function signatures

### R

```r
es <- function(y, model="ZXZ", lags=c(frequency(y)), persistence=NULL, phi=NULL,
               initial=c("backcasting","optimal","two-stage","complete","gradient"),initialSeason=NULL,
               ic=c("AICc","AIC","BIC","BICc"),
               loss=c("likelihood","MSE","MAE","HAM","MSEh","TMSE","GTMSE","MSCE","GPL"),
               h=0, holdout=FALSE,
               bounds=c("usual","admissible","none"),
               smoother=c("default","ma","lowess","supsmu","global"),
               silent=TRUE,
               xreg=NULL, regressors=c("use","select"), initialX=NULL, ...)
```

### Python

```python
class ES(ADAM):
    def __init__(
        self,
        model: Union[str, List[str]] = "ZXZ",
        lags: Optional[List[int]] = None,
        persistence: Optional[Dict[str, float]] = None,
        phi: Optional[float] = None,
        initial: Union[str, Dict[str, Any], None] = "backcasting",
        initial_season: Optional[NDArray] = None,
        ic: Literal["AIC", "AICc", "BIC", "BICc"] = "AICc",
        loss: LOSS_OPTIONS = "likelihood",
        h: Optional[int] = None,
        holdout: bool = False,
        bounds: Literal["usual", "admissible", "none"] = "usual",
        smoother: SmootherType = SMOOTHER_DEFAULT,
        verbose: int = 0,
        regressors: Literal["use", "select"] = "use",
        initial_X: Optional[NDArray] = None,
        **kwargs,
    ) -> None:

    def fit(self, y: NDArray, X: Optional[NDArray] = None)
```

ES rejects ADAM-only kwargs (`ar_order`, `i_order`, `ma_order`, `orders`, `arima_select`, `constant`, `ets`) with a `ValueError`. Use [[ADAM]] for models with ARIMA components or a constant term.

## Overview

The ES class implements the classical taxonomy of 30 ETS models in Single Source of Error (SSOE) state-space form. It uses normal distribution for errors by default and provides automatic model selection.

ES always uses the conventional ETS formulation (Hyndman et al. 2008) — the `ets` parameter is not exposed. If you need the `"adam"` ETS reformulation, use `ADAM(ets="adam")` directly.

## Mathematical Form
See [[ADAM]] for more details.

## Model Taxonomy

All 30 ETS models are supported:

| Trend \ Seasonal | N (None) | A (Additive) | M (Multiplicative) |
|------------------|----------|--------------|-------------------|
| N (None) | ANN, MNN | ANA, MNA | ANM, MNM |
| A (Additive) | AAN, MAN | AAA, MAA | AAM, MAM |
| Ad (Additive Damped) | AAdN, MAdN | AAdA, MAdA | AAdM, MAdM |
| M (Multiplicative) | AMN, MMN | AMA, MMA | AMM, MMM |
| Md (Multiplicative Damped) | AMdN, MMdN | AMdA, MMdA | AMdM, MMdM |

## Model Specification

See [[ADAM]] for more details.


## Python Usage

```python
from smooth import ES
import numpy as np

y = np.array([112, 118, 132, 129, 121, 135, 148, 148, 136, 119, 104, 118])

# Simple Exponential Smoothing
model = ES(model="ANN")
model.fit(y)
forecasts = model.predict(h=6)

# Holt-Winters with automatic selection
model = ES(model="ZXZ", lags=[12])
model.fit(y)
print(f"Selected model: {model.model_name}")  # e.g., "ETS(AAA)"

# Damped trend model
model = ES(model="AAdN")
model.fit(y)
print(f"Damping parameter: {model.phi_:.3f}")

# Select best from a pool of models
model = ES(model=["ANN", "AAN", "AAA"], lags=[12])
model.fit(y)

# Model combination
model = ES(model="CCC", lags=[12])
model.fit(y)
```

## R Usage

```r
library(smooth)

# Simple Exponential Smoothing
model <- es(y, model="ANN")

# Automatic model selection
model <- es(y, model="ZZZ", lags=12)

# Holt-Winters additive
model <- es(AirPassengers, model="AAA", h=18, holdout=TRUE)
forecast(model, h=18)

# With holdout for validation
model <- es(y, model="ZXZ", h=12, holdout=TRUE)
```

## With External Regressors

In R the regressors go in `xreg` (or in `y` as a data frame with a formula, see [[Explanatory-Variables]]); in Python they go in `X` of `fit()` and `predict()`.

```r
# ETSX model
es(y, model="ZXZ", xreg=X)

# ETSX with regressors selection
es(y, model="ZXZ", xreg=X, regressors="select")
```

```python
model = ES(model="ZXZ", regressors="select").fit(y, X=X)
model.predict(h=6, X=X_future)
```


## Parameters

| Parameter | Type (R) | Type (Python) | Default | Description |
|-----------|----------|---------------|---------|-------------|
| `model` | character/vector | str/List[str] | "ZXZ" | ETS model specification |
| `lags` | numeric vector | List[int]/None | `frequency(y)` | Seasonal period(s) |
| `persistence` | list/vector | Dict[str, float]/None | NULL | Fixed smoothing parameters |
| `phi` | numeric | float/None | NULL | Damping parameter |
| `initial` | character/list | str/Dict/None | "backcasting" | Initialisation method: "backcasting", "optimal", "two-stage", "complete", "gradient" |
| `initialSeason` / `initial_season` | numeric vector | NDArray/None | NULL / None | Fixed initial seasonal indices |
| `ic` | character | str | "AICc" | Information criterion |
| `loss` | character | str | "likelihood" | Loss function. R accepts the nine values of the signature; Python accepts every ADAM loss (see [[Loss-Functions]]) |
| `bounds` | character | str | "usual" | Parameter bounds |
| `h` | integer | int/None | 0 | Forecast horizon |
| `holdout` | logical | bool | FALSE | Use holdout validation |
| `smoother` | character | str | "default" | Smoother of the initial decomposition: "default", "ma", "lowess", "supsmu", "global" (see [[Initialisation]]) |
| `silent` / `verbose` | logical | int | TRUE / 0 | Printing during fitting |
| `xreg` / `X` in `fit()` | matrix/data.frame | NDArray | NULL / None | Explanatory variables |
| `regressors` | character | str | "use" | "use" or "select" |
| `initialX` / `initial_X` | numeric vector | NDArray/None | NULL / None | Fixed initial values of the regressors' parameters |

## Fitted Attributes

| Element (R) | Element (Python) | Type (R) | Type (Python) | Description |
|-------------|------------------|----------|---------------|-------------|
| `modelName()` | `model_name` | character | str | Full model name (e.g., "ETS(AAN)") |
| `modelType()` | `model_type` | character | str | ETS type code only (e.g., "AAN") |
| `persistence` | `persistence_vector` | vector | Dict | Smoothing parameters, named `alpha`, `beta`, `gamma` (one `gamma` per seasonal lag, e.g. `gamma1`, `gamma2`). Also `persistence_level_`, `persistence_trend_`, `persistence_seasonal_` in Python |
| `phi` | `phi_` | numeric | float/None | Dampening parameter (φ), None if no dampening |
| `initial` | `initial_value` | list | Dict | Initial state values |
| `states` | `states` | matrix | NDArray | State matrix over time |
| `transition` | `transition` | matrix | NDArray | Transition matrix F |
| `measurement` | `measurement` | matrix | NDArray | Measurement matrix W |
| `fitted` | `fitted` | ts | pd.Series | Fitted values |
| `residuals` | `residuals` | ts | pd.Series | Residuals |
| `forecast` | `predict(h).mean` | ts | pd.Series | Point forecasts |
| `logLik` | `loglik` | numeric | float | Log-likelihood value |
| `AICc` | `aicc` | numeric | float | Corrected AIC |
| `B` | `coef` | vector | NDArray | All estimated parameters |
| `distribution` | `distribution_` | character | str | Error distribution used |
| `loss` | `loss_` | character | str | Loss function used |
| `scale` | `scale` | numeric | float | Scale of the distribution (σ² for `dnorm`), the maximum likelihood estimate |
| `sigma()` | `sigma` | numeric | float | De-biased standard deviation of the residuals |

See [[ADAM]] for complete list of fitted attributes.

## Relationship to ADAM

ES is a simplified interface to ADAM with:
- No ARIMA components (`orders=NULL`)
- Normal distribution for errors (`distribution="dnorm"`), in both languages, also for multiplicative error models
- Focus on pure ETS models

For models combining ETS and ARIMA, use [[ADAM]] directly.

## References

- Svetunkov, I. (2023). *Forecasting and Analytics with the Augmented Dynamic Adaptive Model (ADAM)*. Online book: https://openforecast.org/adam/
- Svetunkov, I. (2023). Smooth forecasting with the smooth package in R. [arXiv:2301.01790](https://arxiv.org/abs/2301.01790)
- Hyndman, R.J., et al. (2008). *Forecasting with Exponential Smoothing: The State Space Approach*. Springer.

## See Also

### Related Functions
- [[ADAM]] - Full ADAM model with ARIMA support
- [[CES]] - Complex Exponential Smoothing
- [[SMA]] - Simple Moving Average

### Parameter Documentation
- [[Model-Specification]] - Model string notation and selection
- [[Loss-Functions]] - Loss function options
- [[Initialisation]] - State initialization methods
- [[Persistence]] - Smoothing parameters
- [[Bounds]] - Parameter restrictions
