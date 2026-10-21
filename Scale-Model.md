<!--
---
title: Scale Model (sm)
slug: Scale-Model
summary: `sm()` models the scale (variance) of the error term dynamically; available in both R and Python.
status: stable
applies_to: [r, python, adam]
related: [ADAM, Likelihood-and-Information-Criteria, Residuals-and-Errors, Model-Information, Refitting-and-Reforecasting]
---
-->
# Scale Model (sm)

`sm()` creates a model for the scale (variance) of the error term based on a fitted [[ADAM]] model. This allows modelling heteroscedasticity using ETS or ARIMA (with explanatory variables) structures for the scale parameter, similar to GARCH or GAMLSS approaches.

The scale model is a second ADAM, fitted to a transform of the location model's residuals and scored by the *location* model's log-likelihood, with the scale model's fitted values supplying the distribution's scale at each observation.

> **Note**: The scale model only works with models estimated via maximum likelihood (`loss="likelihood"`).

## Function signatures

### R

```r
sm.adam <- function(object, model="YYY", lags=NULL,
                    orders=list(ar=c(0),i=c(0),ma=c(0),select=FALSE),
                    constant=FALSE, formula=NULL,
                    regressors=c("use","select","adapt"), data=NULL,
                    persistence=NULL, phi=NULL, initial=c("optimal","backcasting"), arma=NULL,
                    ic=c("AICc","AIC","BIC","BICc"), bounds=c("usual","admissible","none"),
                    silent=TRUE, ...)
```

### Python

```python
from smooth import sm

def sm(
    location: Any,
    model: Optional[str] = None,
    lags: Optional[Any] = None,
    orders: Optional[Any] = None,
    constant: Optional[bool] = None,
    regressors: Optional[str] = None,
    X: Optional[Any] = None,
    **kwargs: Any,
) -> Any:

# method of a fitted ADAM
def sm(self, **kwargs)
```

Also available as a method: `model.sm(...)`, which is the usual way to call it. The two are the same function — `sm(model, ...)` mirrors R's call form.

Only arguments passed explicitly are forwarded to `adam()`/`ADAM`. This mirrors R, where the matched call means `sm()`'s own signature defaults never reach `adam()` — so the scale model is fitted with `initial="backcasting"` (ADAM's default) unless told otherwise, despite `"optimal"` heading R's formal.

## Overview

In many time series the variance of errors changes over time. The scale model extends ADAM by:

- modelling the scale parameter dynamically over time
- supporting ETS and ARIMA structures for scale dynamics
- allowing explanatory variables to affect the variance
- enabling automatic model selection for the scale component

## Mathematical framework

For a location model:

```
y_t = mu_t + epsilon_t,   epsilon_t ~ distribution(0, scale_t)
```

the scale model estimates the scale dynamically:

```
scale_t = f(states, regressors)
```

where `f()` can follow ETS, ARIMA, or regression structures. The scale is the distribution's parameter as in the ADAM monograph ([Chapter 17](https://openforecast.org/adam/ADAMscaleModelFormulation.html)): `sigma_t^2` for `dnorm` (so the model is fitted to the squared residuals), `s_t` for `dlaplace`, `ds`, `dgnorm` and so on — the same quantity as the constant scale of the location model, see [[Model-Information#the-scale]].

## `implant()` is not needed in Python

R needs a separate `implant()` verb because it cannot modify a fitted object in place — `sm()` returns a scale model, and `implant()` returns a *new* merged object. Python assigns instead:

### R

```r
scaleModel <- sm(locationModel)
mergedModel <- implant(locationModel, scaleModel)
```

### Python

```python
scale_model = location.sm()
location.scale_model = scale_model
```

The assignment does everything `implant()` does: it validates that what is being attached really is a scale model, and switches the location model's log-likelihood and parameter count over to it. Setting `location.scale_model = None` detaches it again, which R has no equivalent for.

`sm()` still returns the scale model rather than attaching it, so the two-step control R gives you is preserved — inspect the scale model first, adopt it only if you want it.

## At a glance

| Operation | R | Python |
|-----------|---|--------|
| Fit a scale model | `sm(model)` | `model.sm()` |
| Attach it | `implant(location, scale)` | `location.scale_model = scale` |
| Detach it | — | `location.scale_model = None` |
| Is one attached? | `is.scale(model$scale)` | `model.scale_model is not None` |
| The scale, per observation | `extractScale(model)` | `model.extract_scale()` |
| The implied standard deviation | `extractSigma(model)` | `model.extract_sigma()` |
| Where the scale lives | `model$scale` holds either a number or a model | `model.scale` stays a float; the model lives in `model.scale_model` |
| Explanatory variables | `formula=` with `data=` | `X=` |

R overloads a single `$scale` slot to hold either a number or a model and tells them apart with `is.scale()`. Python keeps `scale` a float and gives the model its own attribute, so the return type never changes underfoot. See [[R-Python-differences]].

## Parameters

| Parameter | Type | Default | Description | R | Python |
|-----------|------|---------|-------------|---|--------|
| `object` / `location` | `adam` / `ADAM` | — | Fitted location model. | Yes | Yes |
| `model` | character / `str` | `"YYY"` | ETS model for the scale (`"NNN"` for no dynamics). | Yes | Yes |
| `lags` | numeric vector / `list[int]` | location model's | Lags for seasonal scale components. | Yes | Yes |
| `orders` | list / `dict` | no ARIMA | ARIMA orders for the scale. | Yes | Yes |
| `constant` | logical / `bool` | `FALSE` | Include a constant. | Yes | Yes |
| `regressors` | character / `str` | `"use"` | `"use"`, `"select"`, `"adapt"`. | Yes | Yes |
| `formula` / `X` | formula / array | none | Explanatory variables for the scale. | `formula=` | `X=` |
| `initial` | character / `str` | `"backcasting"` | Initialisation method. See [[Initialisation]]. | Yes | Yes |
| `ic` | character / `str` | `"AICc"` | Information criterion. | Yes | Yes |
| `bounds` | character / `str` | `"usual"` | Parameter bounds. See [[Bounds]]. | Yes | Yes |
| `persistence`, `phi`, `arma` | numeric | `NULL` | Fixed parameters. | Yes | via `**kwargs` |
| `silent` | logical | `TRUE` | Suppress output. | Yes | `verbose=` |

## Supported distributions

`sm()` errors rather than silently mis-scoring an unsupported distribution.

| Distribution | Supported | Scale response fitted |
|--------------|-----------|-----------------------|
| `dnorm` | Yes | `e^2` |
| `dlaplace` | Yes | `abs(e)` |
| `ds` | Yes | `0.5 * abs(e)^0.5` |
| `dgnorm` | Yes | `(beta * abs(e)^beta)^(1/beta)` |
| `dlnorm` | Yes | `log(e)^2` |
| `dgamma` | Yes | `(e - 1)^2` |
| `dinvgauss` | Yes | `(e - 1)^2 / e` |
| `dalaplace` | R only | `e * (alpha - (e <= 0))` |
| `dlogis`, `dt`, log-variants | No | R's loss function has no branch for them either |

For `dgamma`, `dinvgauss` and the log-domain distributions `e` is the ratio `y / fitted`, which is what `residuals()` returns for those — see [[Residuals-and-Errors]].

## Output

`sm()` returns a fitted model of the same class as the location model, with these additions:

| Element | R | Python | Description |
|---------|---|--------|-------------|
| Model name | `$model` | `.model_name` | Scale model specification |
| Fitted scale | `fitted()` | `.fitted` | Fitted scale values: σ²ₜ for `dnorm`, sₜ for `dlaplace` etc. |
| Standardised residuals | `residuals()` | `.residuals` | Location model's residuals, rescaled to the unit distribution |
| Scale forecast | `$forecast` | `.predict(h=...)` | Scale forecasts |
| States | `$states` | `.states` | Scale states |
| Log-likelihood | `logLik()` | `.loglik` | The location model's likelihood at the fitted scale |

`extractScale()` / `extract_scale()` of the location model returns the scale model's fitted values as they are: they are the scale itself, in the same parameterisation as the constant scale (σ² for `dnorm`). `extractSigma()` / `extract_sigma()` converts them to standard deviations.

The standardised residuals follow the unit distributions of [Chapter 17](https://openforecast.org/adam/ADAMscaleModelFormulation.html): N(0, 1), Laplace(0, 1), S(0, 1), GN(0, 1, β), logN(−1/2, 1) and Gamma(σ⁻², 1).

## Effect on the location model

Once attached, the scale model changes:

- **Log-likelihood** — becomes the scale model's, which is the location model's likelihood evaluated at the time-varying scale.
- **Parameter count** — gains the scale model's parameters and loses the single constant scale they replace. Information criteria account for this automatically, so `AICc` before and after is directly comparable. See [[Likelihood-and-Information-Criteria]].
- **Prediction intervals** — widen and narrow with the estimated scale instead of being flat. This applies to the analytical, simulated and reforecast paths alike; see [[Refitting-and-Reforecasting]]. The scale model's forecasts are de-biased as the constant scale is, with the scale model's parameters counted as the scale ones; see [[Model-Information#degrees-of-freedom-and-de-biasing]]. A flat scale model sitting on the estimated scale reproduces the intervals of the model without it.

## Usage

### R

```r
# 1. Fit the location model
locationModel <- adam(AirPassengers, "MMM", lags=12, h=12, holdout=TRUE)

# 2. Fit the scale model
scaleModel <- sm(locationModel, model="YYY")

# 3. Merge them
mergedModel <- implant(locationModel, scaleModel)

# 4. Forecast with the time-varying scale
forecast(mergedModel, h=24, interval="prediction")

extractScale(mergedModel)
```

### Python

```python
from smooth import ADAM

# 1. Fit the location model
location = ADAM(model="MMM", lags=[1, 12], h=12, holdout=True)
location.fit(y)

# 2. Fit the scale model
scale_model = location.sm(model="YYY")

# 3. Attach it — no implant() needed
location.scale_model = scale_model

# 4. Forecast with the time-varying scale
location.predict(h=24, interval="prediction")

location.extract_scale()
```

### With explanatory variables

#### R

```r
scaleModel <- sm(locationModel, model="NNN",
                 formula=drivers~law+PetrolPrice,
                 regressors="select")
```

#### Python

```python
scale_model = location.sm(model="NNN", X=X, regressors="select")
```

### ARIMA scale model

#### R

```r
scaleModel <- sm(locationModel, model="NNN", orders=list(ar=1, i=0, ma=1))
```

#### Python

```python
scale_model = location.sm(model="NNN", orders={"ar": 1, "i": 0, "ma": 1})
```

## Model selection guidelines

### When to use a scale model

- Residual variance appears to change over time
- Squared residuals show patterns
- ACF of squared residuals shows significant autocorrelation
- You need prediction intervals that adapt to changing variance

### Choosing the scale model type

| Pattern | Recommended model |
|---------|-------------------|
| Constant variance | No scale model needed |
| Slowly changing variance | `model="MNN"` |
| Seasonal variance | `model="MNM"` |
| Variance depends on level | `model="YYY"` (automatic selection) |
| Variance depends on covariates | `model="NNN"` with regressors |

## Comparison with GARCH

| Feature | `sm()` | Traditional GARCH |
|---------|--------|-------------------|
| Framework | State space (ETS/ARIMA) | ARMA for variance |
| Seasonality | Native support | Requires extensions |
| Regressors | Supported | Limited |
| Forecasting | Integrated with location | Separate |
| Interpretation | Smoothing parameters | ARCH/GARCH coefficients |

## Important notes

1. **Likelihood estimation required**: the location model must have been fitted with `loss="likelihood"`.
2. **Estimation order**: fit the location model first, then the scale model.
3. **Model complexity**: a scale model adds parameters. Compare information criteria to check that it earns them.
4. **Multiplicative errors**: scale models are particularly useful for multiplicative error models, where variance is proportional to level.

## References

- Svetunkov, I. (2023). *Forecasting and Analytics with the Augmented Dynamic Adaptive Model (ADAM)*. Chapman and Hall/CRC. Online: https://openforecast.org/adam/.
    - Scale model: [Chapter 17](https://openforecast.org/adam/ADAMscaleModel.html).

## See Also

- [[ADAM]] — Main ADAM function
- [[Likelihood-and-Information-Criteria]] — How attaching a scale model changes the ICs
- [[Residuals-and-Errors]] — What `residuals()` returns per distribution
- [[Refitting-and-Reforecasting]] — Uncertainty analysis with a time-varying scale
- [[Model-Information]] — Extracting model components
- [[R-Python-differences]] — Numerical parity status
