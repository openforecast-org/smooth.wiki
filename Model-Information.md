<!--
---
title: Model Information Methods
slug: Model-Information
summary: Dimensional and scale info on fitted models: nobs, nparam, sigma, modelType, etc.
status: stable
applies_to: [all]
related: [ADAM, Coefficients-and-Parameters]
---
-->
# Model Information Methods

This page documents methods for extracting dimensional and scale information from fitted smooth models.

## Summary Table

| Function | Returns | R | Python |
|----------|---------|---|--------|
| `nobs()` | Number of observations | `nobs(model)` | `model.nobs` |
| `nparam()` | Parameter counts | `nparam(model)` | `model.nparam` |
| `sigma()` | Residual standard deviation | `sigma(model)` | `model.sigma` |
| `extractScale()` | Scale parameter(s) — only meaningful with [Scale-Model](Scale-Model.md). | `extractScale(model)` | — (see [Roadmap](Roadmap.md)) |

For model type methods (`modelType()`, `modelName()`, `errorType()`), see [Model-Specification](Model-Specification.md).

For structural methods (`orders()`, `lags()`), see [Orders-and-Lags](Orders-and-Lags.md).

For formula method, see [Explanatory-Variables](Explanatory-Variables.md).

## Basic Model Information

### nobs()

Returns the number of observations used in model estimation.

#### R Usage

```r
model <- adam(AirPassengers, "MMM", lags=12, h=12, holdout=TRUE)

# Number of observations
nobs(model)  # 132 (144 - 12 holdout)
```

#### Python Usage

```python
from smooth import ADAM

model = ADAM(model="MMM", lags=12)
model.fit(y)

# Number of observations
n = model.nobs
```

#### Output

**R**: Returns an integer with the number of in-sample observations.

**Python**: Returns an int with the number of observations used for fitting.

#### Note

When `holdout=TRUE`, `nobs()` returns the number of in-sample observations (excluding holdout).

### nparam()

Returns the number of estimated parameters in the model, broken down by category.

#### R Usage

```r
model <- adam(AirPassengers, "MMM", lags=12)

# Number of estimated parameters
nparam(model)
```

#### Python Usage

```python
from smooth import ADAM

model = ADAM(model="MMM", lags=12)
model.fit(y)

# Number of estimated parameters
n_params = model.nparam
```

#### Output

**R**: Returns the number of estimated parameters, with detailed breakdown available via `model$nParam`.

**Python**: Returns an int with the total number of estimated parameters.

#### Example

```r
model <- adam(AirPassengers, "MAM", lags=12)
nparam(model)
```

The more detailed information about parameters can be accessed via:
```r
model$nParam
```


## Scale of the model

### sigma()

Returns the residual standard deviation (scale parameter) of the model.

#### R Usage

```r
model <- adam(AirPassengers, "MMM", lags=12)

# Residual standard deviation
sigma(model)
```

#### Python Usage

```python
from smooth import ADAM

model = ADAM(model="MMM", lags=12)
model.fit(y)

# Residual standard deviation
scale = model.sigma
```

#### Output

**R**: Returns a numeric value with the residual standard deviation.

**Python**: Returns a float with the scale/standard error estimate.

#### Note

The scale of the sigma depends on the type of the error in the model. If it was the additive error, the scale will be in the original units. If it was the multiplicative one, sigma will have the interpretation closer to variability percents.


### extractScale()

Extracts the scale parameter from the model, including time-varying scale if a [Scale-Model](Scale-Model.md) was fitted.

> **Python**: Not yet implemented.

#### R Usage

```r
# Basic model
model <- adam(AirPassengers, "MMM", lags=12)
extractScale(model)  # Single value

# With scale model
scaleModel <- sm(model, model="MNM", lags=12)
fullModel <- implant(model, scaleModel)
extractScale(fullModel)  # Time series of scale values
```

## References

- Svetunkov, I. (2023). *Forecasting and Analytics with the Augmented Dynamic Adaptive Model (ADAM)*. Chapman and Hall/CRC. Online: https://openforecast.org/adam/.

## See Also

- [ADAM](ADAM.md) - Main ADAM function
- [Model-Specification](Model-Specification.md) - Model type methods (modelType, modelName, errorType)
- [Orders-and-Lags](Orders-and-Lags.md) - orders() and lags() methods
- [Explanatory-Variables](Explanatory-Variables.md) - formula() method
- [Coefficients-and-Parameters](Coefficients-and-Parameters.md) - Extracting parameters
- [Visualisation-and-Output](Visualisation-and-Output.md) - Model output methods
- [Scale-Model](Scale-Model.md) - Time-varying scale
