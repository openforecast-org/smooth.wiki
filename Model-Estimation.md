<!--
---
title: Model Estimation
slug: Model-Estimation
summary: Estimation arguments: optimiser, information criterion, FI Hessian, advanced options.
status: stable
applies_to: [adam]
related: [ADAM, Loss-Functions, Bounds, Coefficients-and-Parameters]
---
-->
# Model Estimation

This page documents the estimation parameters shared across ADAM and related functions. These parameters control the optimisation process, initial values, and advanced estimation options.

## At a glance

| Argument | Type | Default | Valid values | Applies to |
|---|---|---|---|---|
| `ic` | string | `"AICc"` | `"AIC"`, `"AICc"`, `"BIC"`, `"BICc"` | All forecasting functions. |
| `bounds` | string | `"usual"` (CES/SSARIMA: `"admissible"`) | See [[Bounds]]. | All forecasting functions. |
| `silent` (R) / `verbose` (Python) | logical / int | R: `TRUE`. Python: `0`. | R: `TRUE`/`FALSE`. Python: 0–3. | All forecasting functions. |
| `FI` (R, in `...`) / `fi` (Python) | logical / bool | `FALSE` / `False` | `TRUE`/`FALSE` | R `adam` and its wrappers, `om`, `omg`. Python `ADAM` and its wrappers, `CES`. |
| `stepSize` (R) / `step_size` (Python) | numeric | `~1.22e-4` (= ε^(1/4)) | Positive float. | FI / vcov calculation. |
| `nIterations` (R) / `n_iterations` (Python) | int | `2` for backcasting, `1` otherwise | Positive int. | Backcasting refinement loops. |
| `headLength` (R, in `...`) / `head_length` (Python) | int | `NULL` / `None` (= the maximum lag) | Non-negative int; `0` switches the head filtering off. | Backcasting; see [[Initialisation]]. |
| `smoother` | string | `"default"` | `"default"`, `"ma"`, `"lowess"`, `"global"`, `"supsmu"` (Python computes it with LOWESS) | `adam`/`ADAM`, `es`/`ES`, `om`/`OM`, `omg`/`OMG`, `oes`, `oesg`. `"default"` → `"ma"` for `initial="optimal"`, `"global"` otherwise. Used by `msdecompose`. |
| NLopt options | R: `...`. Python: `nlopt_kwargs` dict. | Algorithm-specific. | See [NLopt Optimiser Parameters](#nlopt-optimizer-parameters) below. | All. |

<a id="nlopt-optimizer-parameters"></a>
## NLopt Optimiser Parameters

The smooth package uses NLopt for numerical optimisation. These parameters control the optimisation behaviour:

| Parameter | R (via `...`) | Python (via `nlopt_kwargs`) | Default | Description |
|-----------|---------------|--------|---------|-------------|
| `algorithm` | Yes | Yes | `"NLOPT_LN_NELDERMEAD"` | Optimiser algorithm |
| `maxeval` | Yes | Yes | 40×len(B), at least 1000 with regressors | Maximum evaluations |
| `maxtime` | Yes | Yes | -1 (no limit) | Maximum time (seconds) |
| `xtol_rel` | Yes | Yes | 1e-6 | Relative parameter tolerance |
| `xtol_abs` | Yes | Yes | 1e-8 | Absolute parameter tolerance |
| `ftol_rel` | Yes | Yes | 1e-8 | Relative function tolerance |
| `ftol_abs` | Yes | Yes | 0 | Absolute function tolerance |
| `print_level` | Yes | Yes | 0 | Verbosity (0=silent, 3=detailed, 41=initials + final output) |

The parameters are documented in the [nlopt](https://nlopt.readthedocs.io/en/latest/) project.

### R Usage

```r
# Pass NLopt parameters via ...
model <- adam(y, model="AAN",
              algorithm="NLOPT_LN_SBPLX",
              maxeval=1000,
              maxtime=600,
              xtol_rel=1e-8,
              print_level=1)
```

### Python Usage

```python
# Pass NLopt parameters via nlopt_kwargs dict
model = ADAM(model="AAN", nlopt_kwargs={
             "algorithm": "NLOPT_LN_SBPLX",
             "maxeval": 1000,
             "maxtime": 600,
             "xtol_rel": 1e-8,
             "print_level": 1
})
model.fit(y)
```

## Initial Parameter Vector (B)

`B` is the flat vector of all parameters passed to the optimiser. Providing it overrides the automatically computed starting point. Providing `lb`/`ub` replaces the automatically computed bounds entirely — the values are used as-is without adjustment.

The order of parameters in `B` depends on what the model estimates:

1. Smoothing parameters (alpha, beta, gamma, delta) — always first
2. Damping parameter (phi) — if a damped trend is used
3. ARMA coefficients — if ARIMA components are present
4. Initial ETS states (level, trend, seasonal) — only when `initial="optimal"` or `"two-stage"`
5. Initial ARIMA states — only when `initial="optimal"` or `"two-stage"`
6. External regressor coefficients — unless `initial="complete"`
7. Constant term — if included

With the default `initial="backcasting"`, initial states are not in `B`, so for a simple `AAN` model `B` is just `[alpha, beta]`.

### R Usage

In R, `B`, `lb`, and `ub` are passed via `...` to `adam()`. They are flat numeric vectors in the same order as `B` above.

```r
# AAN with backcasting: B = [alpha, beta]
model <- adam(y, model="AAN",
              B=c(0.3, 0.1),   # starting point: alpha=0.3, beta=0.1
              lb=c(0, 0),      # lower bounds
              ub=c(1, 1))      # upper bounds

# ANA (no trend) with backcasting: B = [alpha, gamma]
model <- adam(y, model="ANA", lags=12,
              B=c(0.4, 0.2),
              lb=c(0.1, 0.05),
              ub=c(0.9, 0.5))
```

If `B` is outside the supplied bounds, R adjusts the bounds slightly to accommodate it.

### Python Usage

In Python, pass `B`, `lb`, and `ub` inside `nlopt_kwargs` (`B_initial` is accepted as an alias of `B`). When provided, they are used exactly as given — the internally computed starting point and bounds are not used. They apply to the estimated model only and are ignored during model selection.

```python
# AAN with backcasting: B = [alpha, beta]
model = ADAM(model="AAN",
             nlopt_kwargs={
                 "B": [0.3, 0.1],           # starting point: alpha=0.3, beta=0.1
                 "lb": [0, 0],              # lower bounds
                 "ub": [1, 1],              # upper bounds
             })
model.fit(y)

# ANA (no trend) with backcasting: B = [alpha, gamma]
model = ES(model="ANA", lags=12,
           nlopt_kwargs={
               "B": [0.4, 0.2],
               "lb": [0.1, 0.05],
               "ub": [0.9, 0.5],
           })
model.fit(y)
```

You can supply only some of the three — for example, set bounds without fixing a starting point:

```python
# Override only bounds, keep automatic starting point
model = ADAM(model="AAN",
             nlopt_kwargs={"lb": [0.05, 0.01], "ub": [0.8, 0.4]})
model.fit(y)
```

See [[Bounds]] for details on parameter boundaries and stability restrictions.

## Smoother Parameter

The `smoother` parameter controls how `msdecompose` obtains the initial states — the level and the trend, together with the initial seasonal indices (and the seasonal profiles for multiple-seasonal models). It is a documented argument of `adam`/`ADAM`, `es`/`ES`, `om`/`OM`, `omg`/`OMG` and (R-only) `oes`/`oesg`. Available options:

| Value | R | Python | Description |
|-------|---|--------|-------------|
| `"default"` | Yes | Yes | `"ma"` for `initial="optimal"`, `"global"` otherwise — **default** |
| `"ma"` | Yes | Yes | Moving Average (the classical centred moving-average decomposition) |
| `"lowess"` | Yes | Yes | LOcally WEighted Scatterplot Smoothing |
| `"global"` | Yes | Yes | Global model fitted to the data |
| `"supsmu"` | Yes | Accepted, computed with LOWESS | Friedman's SuperSmoother |

### R Usage

```r
model <- adam(y, model="AAN")                             # "default" -> "global" (backcasting)
model <- adam(y, model="AAN", initial="optimal")         # "default" -> "ma"
model <- adam(y, model="AAN", smoother="lowess")         # force lowess
```

### Python Usage

```python
model = ADAM(model="AAN")                                # "default" -> "global" (backcasting)
model = ADAM(model="AAN", initial="optimal")             # "default" -> "ma"
model = ADAM(model="AAN", smoother="lowess")             # force lowess
model.fit(y)
```

See [[msdecompose]] for more details on the decomposition process.

## Fisher Information

The Fisher Information matrix can be computed for uncertainty quantification: `FI=TRUE` in R (in `...`), `fi=True` in Python. Both use the same finite-difference Hessian in the shared C++ core. `vcov(type="hessian")` computes it on demand in both languages, so the argument is needed only to keep the matrix in the fitted object.

> **`vcov()` defaults to OPG, not the Hessian.** For coefficient uncertainty,
> `vcov()` / `confint()` / `summary()` now default to the **OPG / BHHH**
> covariance (`type="opg"`) — positive semi-definite by construction, so it is
> finite at boundary estimates where the observed Hessian is indefinite. The
> observed Fisher Information described here is `type="hessian"`. See
> [[Coefficients-and-Parameters]] for the full comparison.

| Parameter (R / Python) | Default | Description |
|-----------|---------|-------------|
| `FI` / `fi` | `FALSE` / `False` | Whether to compute the Fisher Information matrix. |
| `stepSize` / `step_size` | ~1.22e-4 (= ε^(1/4)) | Step size for Hessian calculation. |

### R Usage

```r
model <- adam(y, model="AAN",
              FI=TRUE,
              stepSize=1e-5)

# Access Fisher Information
model$FI
```

> **R constraint**: `adam(..., FI=TRUE)$FI` currently holds the flag `TRUE`, not the
> matrix. The observed Fisher Information is obtained with `solve(vcov(model, type="hessian"))`,
> or in Python with `model.fisher_information_`.

### Python Usage

```python
model = ADAM(model="AAN", fi=True, step_size=1e-5).fit(y)
model.fisher_information_
```

The Fisher Information is used for computing standard errors and confidence intervals of parameters. This is done automatically by the `vcov()` method in R, see [[Coefficients-and-Parameters]].

## Backcasting Iterations

Backcasting is used to refine initial state estimates by iterating between forward and backward passes:

| Parameter | R | Python | Default | Description |
|-----------|---|--------|---------|-------------|
| `nIterations` | Yes | - | 2 | Number of backcasting iterations |
| `n_iterations` | - | Yes | 2 | Number of backcasting iterations |
| `headLength` | Yes | - | maximum lag | Length of the head of backcasting (see [[Initialisation]]) |
| `head_length` | - | Yes | maximum lag | Length of the head of backcasting |

### R Usage

```r
model <- adam(y, model="AAN", nIterations=5)
```

### Python Usage

```python
model = ADAM(model="AAN", n_iterations=5)
model.fit(y)
```

Higher values may improve initial state estimates but increase computation time.

## Related Pages

- [[Initialisation]] - State initialisation methods
- [[Loss-Functions]] - Loss functions for estimation
- [[Bounds]] - Parameter bounds and stability
- [[ADAM]] - Main ADAM function documentation
- [[ES]] - Exponential Smoothing documentation

## References

- Svetunkov, I. (2023). *Forecasting and Analytics with the Augmented Dynamic Adaptive Model (ADAM)*. Chapman and Hall/CRC. Online: https://openforecast.org/adam/.

