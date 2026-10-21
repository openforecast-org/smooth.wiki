<!--
---
title: Explanatory Variables
slug: Explanatory-Variables
summary: External regressors via `formula`/`xreg` (R) and `X` (Python); the `regressors` mode.
status: stable
applies_to: [adam, es, ssarima, msarima, ces, gum]
related: [ADAM, Persistence, Initialisation]
---
-->
# Explanatory Variables

This page documents how to include external regressors (explanatory variables) in smooth models.

## At a glance

| Argument | Type | Default | Valid values | Applies to |
|---|---|---|---|---|
| `formula` (R) | formula | `NULL` | Any R `y ~ x1 + x2 + …` (no intercept term — the level state acts as the intercept). | R `adam`, `auto.adam`, `om`, `omg`. |
| `xreg` (R) | matrix or data.frame | `NULL` | Numeric columns aligned with `y`. | R `es`, `ces`, `msarima`, `ssarima`, `gum`. |
| `X` (Python) | `np.ndarray` of shape `(n, p)`, or `pd.DataFrame` | `None` (pass at `.fit(y, X)` and again at `.predict(h, X)`) | Numeric features. Drop any intercept column (e.g. from `greybox.formula()`). | Python `ADAM`, `ES`, `CES`, `MSARIMA`, `OM`, `OMG`. |
| `regressors` | string | `"use"` | `"use"`, `"select"`, `"adapt"` (`"integrate"` is GUM-only). | All functions that accept regressors. |
| `initialX` (R) / `initial_X` (Python) | numeric vector | `NULL` / `None` | Initial regressor coefficients. | R: `es`, `ces`, `msarima`, `ssarima`, `gum`. Python: `ES`, `MSARIMA`, `AutoMSARIMA`. |

## Overview

Smooth models support explanatory variables (exogenous regressors) that can improve forecasts when external factors influence the time series. This creates models like ETSX (ETS with regressors) or ARIMAX (ARIMA with regressors).

## Parameters for Explanatory Variables

| Parameter | R | Python | Description |
|-----------|---|--------|-------------|
| `formula` | Yes | — (use `formula()` from `greybox`) | Formula for variable relationships |
| `xreg` / `X` | Yes | Yes (`X` arg to `fit()`) | External regressors matrix |
| `regressors` | Yes | Yes (`"use"`, `"select"`, `"adapt"` in `ADAM` / `MSARIMA`; see the table at the bottom for the others) | How to handle regressors: `"use"`, `"select"`, `"adapt"` |

**Note**: In R, `formula` is not a compulsory argument and can be skipped if no variables transformation is required and the response variable is in the first column.

## Using formula

### R

The `formula` parameter uses R's formula syntax to specify the response and regressors. This is the primary interface for `adam()`.

```r
# Data with explanatory variables
data <- cbind(y, x1, x2, x3)

# Use a subset of variables
model <- adam(data, model="AAN", formula=y ~ x1 + x2)

# Include a deterministic trend (auto-generated, no need to have it in the data)
model <- adam(data, model="AAN", formula=y ~ x1 + x2 + trend)

# All variables plus trend
model <- adam(data, model="AAN", formula=y ~ . + trend)

# All variables except x3
model <- adam(data, model="AAN", formula=y ~ . - x3)
```

### Python

Python has no native formula interface, but the `greybox` package provides a `formula()` function that parses R-style formula strings against a pandas DataFrame and returns `(y, X)`.

**Important**: `formula()` includes an intercept column `"(Intercept)"` in `X`. Because smooth ADAM already captures the intercept through its level state, drop this column before calling `fit()`.

```python
import pandas as pd
from greybox import formula
from smooth import ADAM

# Build a DataFrame with the response and regressors
df = pd.DataFrame({"y": y, "x1": x1, "x2": x2})

# Parse formula — returns (y Series, X DataFrame with intercept column)
y_vec, X_mat = formula("y ~ x1 + x2", data=df)
X_mat = X_mat.drop(columns="(Intercept)")   # drop intercept; ADAM handles it via level

model = ADAM(model="AAN", regressors="use")
model.fit(y_vec, X_mat)
```

### Special Terms (R/Python)

| Term | Description |
|------|-------------|
| `trend` | Adds a deterministic trend column (1, 2, …, n) — auto-generated if absent from data |
| `.` | All columns in the data except the response |
| `-1` | Remove intercept |
| `log(x)`, `sqrt(x)` | In-formula transformations of regressors |
| `log(y)` | Transform the response variable |
| `x^2` or `I(x^2)` | Polynomial / protected arithmetic terms |

#### Examples in Python

```python
# Add a deterministic trend as an extra regressor
y_vec, X_mat = formula("y ~ x1 + x2 + trend", data=df)
X_mat = X_mat.drop(columns="(Intercept)")

# Log-transform a regressor
y_vec, X_mat = formula("y ~ log(x1) + x2", data=df)
X_mat = X_mat.drop(columns="(Intercept)")

# Polynomial regressor
y_vec, X_mat = formula("y ~ x1 + x1^2", data=df)
X_mat = X_mat.drop(columns="(Intercept)")
```

## Using X matrix

For simpler cases, pass a regressor matrix directly — no formula parsing needed.

### R

`xreg` is supported in `es()`, `ssarima()`, `msarima()`, `ces()`, and `gum()`.

```r
# Create regressor matrix
X <- cbind(promo=promo_data, holiday=holiday_dummy)

# ETS with regressors
model <- es(y, model="AAN", xreg=X)

# ARIMA with regressors
model <- ssarima(y, orders=c(1,1,1), xreg=X)
```

In ADAM, the formula can be skipped, which will tell the function to use all variables as is:

```r
model <- adam(xreg, model="ANN")
```

Notes:
- Columns are variables, rows are observations
- Row count should match the in-sample length (or full series length including holdout)
- For forecasting, provide new values via the `newdata` parameter in `forecast()`

### Python

Pass a NumPy array or pandas DataFrame as `X` to `fit()`. Column names from a DataFrame are preserved as regressor names.

```python
import numpy as np
import pandas as pd
from smooth import ADAM

# Pass X as a NumPy array
X = np.column_stack([promo_data, holiday_dummy])
model = ADAM(model="AAN", regressors="use")
model.fit(y, X)

# Pass X as a DataFrame — column names are preserved
X_df = pd.DataFrame({"promo": promo_data, "holiday": holiday_dummy})
model.fit(y, X_df)
print(model.coef_names)   # [..., 'promo', 'holiday']
```

Row count rules:
- `len(X) == len(y)` — normal usage; with `holdout=True`, last `h` rows of X are the holdout regressors
- `len(X) > len(y)` — silently trimmed to `len(y)`
- `len(X) < len(y)` — last row repeated to fill, with a `UserWarning`

## The `regressors` Parameter

The `regressors` parameter controls how explanatory variables are treated:

| Value | Description | Use case |
|-------|-------------|----------|
| `"use"` | Use all provided regressors with fixed coefficients | Confident in your variable selection |
| `"select"` | Stepwise selection based on an information criterion | Unsure which variables are useful |
| `"adapt"` | Time-varying coefficients updated via ETS-like smoothing | Relationships change over time |

### `regressors="use"`

#### R

```r
model <- adam(data, model="AAN", regressors="use")
coef(model)
```

#### Python

```python
model = ADAM(model="AAN", regressors="use")
model.fit(y, X)
print(model.coef)   # includes xreg coefficients
```

### `regressors="select"`

Automatically selects which regressors to retain using a stepwise procedure (`stepwise()` function from the `greybox` package) based on an information criterion. The model is fitted without the regressors, `stepwise()` selects them on its in-sample errors, and the model is refitted with the selected ones (`regressors="use"`). This holds for `adam()` / `ADAM` and the functions built on it, `ces()` / `CES`, `gum()` and `ssarima()`. The occurrence models (`om()`, `omg()`, `oes()` / `OM`, `OMG`) select them with `stepwise(distribution="plogis")` on the occurrence indicator of all the in-sample observations instead (see [[OM]]).

In R, `adam()`, `om()` and `omg()` apply a `formula` to the data before selecting: its transformations, interactions and factors are expanded as `model.matrix()` expands them, and the selection runs over the resulting columns. The model is refitted with the formula terms of the selected columns, so a selected dummy brings back its whole factor, and `y~log(x1)+x2` with `log(x1)` selected becomes `y~log(x1)`. When nothing is selected, the model is refitted on the response only and its formula is `y~1`. Python has no `formula`: the selection runs over the columns of `X` as given.

#### R

```r
model <- adam(data, model="AAN", regressors="select")
# Check which variables were retained
coef(model)
formula(model)   # the terms of the retained variables, y~1 if none
```

#### Python

```python
model = ADAM(model="AAN", regressors="select")
model.fit(y, X)    # X may have more columns than needed
# Check which variables were kept: they are among the estimated parameters
print(model.coef_names)
print(model.model_name)   # "ETSX(...)" if any was kept, "ETS(...)" if none
```

### `regressors="adapt"`

Regressor coefficients are updated over time using a smoothing mechanism similar to ETS states. Useful when the effect of a regressor changes (e.g., promotional effect changes over time).

The smoothing parameters of the coefficients (`delta1`, `delta2`, …) are estimated and kept in `[0, 1]` in both languages. They are reported with the other persistence parameters (R: `model$persistence`; Python: `model.persistence_vector`, `model.persistence_xreg_`).

#### R

```r
model <- adam(data, model="AAN", formula=y ~ x1 + x2, regressors="adapt")
```

#### Python

```python
model = ADAM(model="AAN", regressors="adapt")
model.fit(y, X)
model.persistence_xreg_   # [delta1, delta2]
```

## Initial Values

There are several options for initialisation of models:

| `initial` | xreg in B? | Notes |
|-----------|-----------|-------|
| `"backcasting"` (default) | Yes | xreg coefficients optimised alongside α, β |
| `"optimal"` | Yes | ETS states also optimised |
| `"two-stage"` | Yes | Two-stage optimisation |
| `"complete"` | No | Complete backcasting, only smoothing parameters are estimated |
| `"gradient"` | No | The coefficients are solved with the initial states by least squares for additive-error models; multiplicative-error models fall back to backcasting (see [[Initialisation]]) |

Coefficients provided in `initial` are never in `B`: they are used as given.

### R

```r
# Provide the regressor coefficients: taken by name, or in the order
# of the variables when unnamed
model <- adam(data, model="AAN", formula=y ~ x1 + x2,
              initial=list(xreg=c(x1=0.5, x2=-0.3)))
```

### Python

```python
# Provide the regressor coefficients: a list in the order of the columns of X,
# or a dict by their names, e.g. {"xreg": {"x1": 0.5, "x2": -0.3}}
model = ADAM(model="AAN", regressors="use",
             initial={"xreg": [0.5, -0.3]})
model.fit(y, X)
```

When `initial["xreg"]` is not supplied, initial coefficients are estimated automatically via `greybox.ALM` using the in-sample data. Provided coefficients are used as they are, not optimised (only `B` sets the starting values of the optimiser, see [[Model-Estimation]]). A dict is taken by the names of the columns of `X`, a list in their order, as R takes a named or an unnamed vector. The `"xreg"` key can be combined with other keys:

```python
# Fix the level and the regressor coefficients
model = ADAM(model="AAN", regressors="use",
             initial={"level": 10.0, "xreg": [0.5, -0.3]})
model.fit(y, X)
```

The length of `initial["xreg"]` must match the number of regressors; a `ValueError` is raised otherwise. All five initialisation modes (`"backcasting"`, `"optimal"`, `"two-stage"`, `"complete"`, `"gradient"`) work with regressors.

## Forecasting with Explanatory Variables

Future values of the regressors must be provided for the forecast horizon.

### R

```r
model <- adam(data, model="AAN", formula=y ~ x1 + x2)

new_data <- data.frame(x1=new_x1, x2=new_x2)
fc <- forecast(model, h=12, newdata=new_data)
```

### Python

```python
model = ADAM(model="AAN", regressors="use")
model.fit(y, X)

# Forecast with known or projected future regressor values
X_future = pd.DataFrame({"x1": new_x1, "x2": new_x2})   # shape (h, p)
fc = model.predict(h=12, X=X_future)
print(fc.mean)
```

If `X` was a NumPy array during `fit()`, pass a NumPy array of shape `(h, p)` to `predict()`.

## Support by Function

| Function | `formula` (R) | `xreg` (R) | `X` (Python) | `regressors` |
|----------|---------------|------------|--------------|--------------|
| ADAM | Yes | — | Yes | `"use"`, `"select"`, `"adapt"` |
| ES | — | Yes | Yes | `"use"`, `"select"` |
| MSARIMA | — | Yes | Yes | `"use"`, `"select"`, `"adapt"` |
| CES | — | Yes | Yes | R: `"use"`, `"select"`, `"adapt"`; Python: `"use"`, `"select"` |
| OM / OMG | Yes (`formula`) | — | Yes | `"use"`, `"select"`, `"adapt"` |
| OES (R-only) | — | Yes | — | `"use"`, `"select"` |
| SSARIMA (R-only) | — | Yes | — | `"use"`, `"select"`, `"adapt"` |
| GUM (R-only) | — | Yes | — | `"use"`, `"select"`, `"adapt"`, `"integrate"` |

Cells marked "—" mean the surface does not exist on that function. In R, `ces()` also accepts `"adapt"`; Python `CES` accepts `"use"` and `"select"`.

### GUM Special Option

GUM supports an additional `regressors="integrate"` option, which applies integrated updating to the explanatory variable parameters. In that case, the transition matrix for the regressors will be estimated.

## Best Practices

1. **Variable selection**: Start with `regressors="select"` if unsure which variables are useful.
2. **Adaptive coefficients**: Use `regressors="adapt"` when relationships might change over time.
3. **Future values**: Ensure you have reliable forecasts or known values for regressors over the forecast horizon.
4. **Multicollinearity**: Check for correlation among regressors; selection can help here.
5. **Formula (Python)**: Always drop the `"(Intercept)"` column returned by `greybox.formula()` before passing `X` to smooth — the model level state already serves as the intercept.

## References

- Svetunkov, I. (2023). *Forecasting and Analytics with the Augmented Dynamic Adaptive Model (ADAM)*. Online: https://openforecast.org/adam/.
    - Explanatory variables in ADAM: [Chapter 10](https://openforecast.org/adam/ADAMX.html).
- Hyndman, R.J., et al. (2008). *Forecasting with Exponential Smoothing: The State Space Approach*. Springer.

## See Also

- [[ADAM]] - Main ADAM function
- [[Loss-Functions]] - Including LASSO/RIDGE regularisation
- [[Initialisation]] - Setting initial values for regressors
- [[Model-Information]] - Extracting model components
