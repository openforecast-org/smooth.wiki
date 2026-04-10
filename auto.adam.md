# auto.adam - Automatic ADAM Model Selection

`auto.adam()` is an automatic model selection function that extends [[ADAM]] by selecting the most appropriate error distribution and/or ARIMA orders. It estimates models with different distributions and returns the best one based on the selected information criterion.

> **Note**: `auto.adam()` is currently available only in R.

## Overview

While `adam()` allows selecting ETS components and explanatory variables, it does not automatically select the most suitable distribution. It has support for the order selection, but in reality what this does is calls for `auto.adam()`, which does all the heavy lifting.

In comparison with `adam()`, `auto.adam()` supports:

1. **Distribution selection**: Testing multiple probability distributions (Normal, Laplace, S, Generalised Normal, Log-Normal, Inverse Gaussian, Gamma) and selecting the best one based on IC
2. **ARIMA order selection**: When `orders=list(..., select=TRUE)`, automatically selecting optimal AR, I, and MA orders
3. **Outlier detection**: Optionally detecting and handling outliers
4. **Parallel processing**: Supporting parallel estimation for faster computation

Although it (2) and (3) are available in `adam()` as well, in reality `adam()` will just call for `auto.adam()` to do those things for him.

## R Usage

### Basic Distribution Selection

```r
library(smooth)

# Select best distribution among Normal, Laplace, and S
model <- auto.adam(BJsales, "XXX",
                   distribution=c("dnorm","dlaplace","ds"),
                   h=12, holdout=TRUE)

# Test all available distributions
model <- auto.adam(y, "ZZZ",
                   distribution=c("dnorm","dlaplace","ds","dgnorm",
                                  "dlnorm","dinvgauss","dgamma"),
                   h=12, holdout=TRUE)
```

### With ARIMA Order Selection

```r
# ETS + ARIMA with automatic ARIMA order selection
# Test AR up to 2, I up to 2, MA up to 2
model <- auto.adam(BJsales, "XXN",
                   orders=list(ar=2, i=2, ma=2, select=TRUE),
                   distribution="default",
                   h=12, holdout=TRUE)

# Seasonal ARIMA selection
model <- auto.adam(AirPassengers, "ZZZ",
                   lags=c(1, 12),
                   orders=list(ar=c(3,3), i=c(2,1), ma=c(3,3), select=TRUE),
                   h=12, holdout=TRUE)
```

### With Outlier Detection

```r
# Detect outliers and include all of them as dummies
model <- auto.adam(AirPassengers, "PPP",
                   outliers="use",
                   distribution="default",
                   h=12, holdout=TRUE)

# Detect outliers and select significant ones (on the 1% level)
model <- auto.adam(AirPassengers, "ZZZ",
                   outliers="select",
                   level=0.99,
                   h=12, holdout=TRUE)
```

### Parallel Processing

```r
# Automatic core detection
model <- auto.adam(BJsales, "ZZZ",
                   parallel=TRUE,
                   h=12, holdout=TRUE)

# Specify number of cores
model <- auto.adam(BJsales, "ZZZ",
                   parallel=4,
                   h=12, holdout=TRUE)
```

### With Explanatory Variables

```r
# With explanatory variables
BJData <- cbind(BJsales, BJsales.lead)
model <- auto.adam(BJData, "AAN",
                   distribution=c("dnorm","dlaplace"),
                   regressors="select",
                   h=18, holdout=TRUE)
```

## Parameters

| Parameter | Type (R) | Type (Python) | Default | Description |
|-----------|----------|---------------|---------|-------------|
| `data` | vector/ts/matrix | TBA | - | Time series data (or matrix with response + regressors) |
| `model` | character | TBA | "ZXZ" | ETS model specification (see [[ADAM]]) |
| `lags` | numeric vector | TBA | frequency(data) | Seasonal lags |
| `orders` | list | TBA | list(ar=c(3,3), i=c(2,1), ma=c(3,3), select=TRUE) | ARIMA orders with `select=TRUE` for auto-selection |
| `formula` | formula | TBA | NULL | Formula for explanatory variables |
| `regressors` | character | TBA | "use" | How to handle regressors: "use", "select", "adapt" |
| `occurrence` | character | TBA | "none" | Occurrence model type (see [[OES]]) |
| `distribution` | character vector | TBA | c("dnorm",...) | Distributions to test |
| `outliers` | character | TBA | "ignore" | Outlier handling: "ignore", "use", "select" |
| `level` | numeric | TBA | 0.99 | Confidence level for outlier detection |
| `h` | integer | TBA | 0 | Forecast horizon |
| `holdout` | logical | TBA | FALSE | Use holdout validation |
| `persistence` | numeric vector | TBA | NULL | Fixed smoothing parameters |
| `phi` | numeric | TBA | NULL | Fixed damping parameter |
| `initial` | character | TBA | "backcasting" | Initialization method |
| `arma` | list | TBA | NULL | Fixed AR/MA parameters |
| `ic` | character | TBA | "AICc" | Information criterion for selection |
| `bounds` | character | TBA | "usual" | Parameter bounds |
| `silent` | logical | TBA | TRUE | Suppress output |
| `parallel` | logical/integer | TBA | FALSE | Enable parallel processing |
| `ets` | character | TBA | "conventional" | ETS implementation type |

### Distribution Options

| Distribution | Code | Description | Constraints |
|--------------|------|-------------|-------------|
| Normal | `"dnorm"` | Gaussian distribution | None |
| Laplace | `"dlaplace"` | Double exponential | None |
| S | `"ds"` | S distribution | None |
| Generalised Normal | `"dgnorm"` | Flexible shape parameter | None |
| Log-Normal | `"dlnorm"` | For positive data | y > 0 |
| Inverse Gaussian | `"dinvgauss"` | For positive data | y > 0 |
| Gamma | `"dgamma"` | For positive data | y > 0 |

**Note**: Distributions requiring positive data (`dlnorm`, `dinvgauss`, `dgamma`) are automatically dropped if the data contains non-positive values and/or a pure ARIMA is estimated and the default list of distributions was not amended. The latter is done to avoid positive distributions with additive ARIMA nature.

### Distribution Selection

1. Fit models with each specified distribution
2. Calculate information criterion (AIC, AICc, BIC, or BICc) for each
3. Return the model with the lowest IC value

### ARIMA Order Selection

When `orders=list(ar=..., i=..., ma=..., select=TRUE)`:

1. The function first selects optimal differencing orders (I)
2. Then selects MA orders based on ACF of residuals and IC
3. Then selects AR orders based on PACF of residuals and IC
4. Checks additional IMA(d,d) and other restrictive types of models

The selection avoids redundant components when ETS is present:
- If ETS has level (A or M error), non-seasonal d and q are set to 0
- If ETS has damping, non-seasonal AR is set to 0
- If ETS has seasonality, seasonal D and Q are set to 0

This mechanism is explained in detail in [Section 15.2](https://openforecast.org/adam/ARIMASelection.html) of Svetunkov (2023).

### Outlier Handling

| Option | Description |
|--------|-------------|
| `"ignore"` | No outlier detection (default) |
| `"use"` | Detect outliers at specified `level` and include them as dummy variables |
| `"select"` | Detect outliers, create leads/lags, and select significant ones |

## Parallel Processing Requirements

For parallel execution, the following packages are required:
- `foreach` (required)
- `doMC` (Linux/Mac) or `doParallel` (all platforms)

## Output

Returns an object of class "adam" (same as [[ADAM]]) containing the same set of attributes.


## Examples

### Complete Workflow

```r
library(smooth)

# 1. Basic automatic selection
model <- auto.adam(AirPassengers, "ZZZ",
                   lags=c(1,12),
                   h=12, holdout=TRUE,
                   silent=FALSE)

# 2. View selected model
print(model)
summary(model)

# 3. Diagnostics
plot(model, which=c(1,2,4,6))

# 4. Forecast
modelForecast <- forecast(model, h=24, interval="prediction")
plot(modelForecast)
```

### ETS + ARIMA Selection

```r
# Select both ETS components and ARIMA orders
model <- auto.adam(AirPassengers, "XXN",
                   orders=list(ar=c(2,2), i=c(2,1), ma=c(2,2), select=TRUE),
                   lags=c(1, 12),
                   distribution=c("dnorm","dlaplace","ds","dgnorm"),
                   h=12, holdout=TRUE)
```

## Important Notes

1. **Parameter restrictions**: When using `auto.adam()`, do not provide fixed `persistence`, `phi`, `initial`, `arma`, or `B` parameters, as this contradicts the model selection purpose.

2. **Computation time**: Testing multiple distributions and ARIMA orders can be time-consuming. Use `parallel=TRUE` to speed up computation.

3. **Pure ARIMA**: For pure ARIMA models (no ETS), positive-only distributions (`dlnorm`, `dinvgauss`, `dgamma`) are automatically excluded.

## References

- Svetunkov, I. (2023). *Forecasting and Analytics with the Augmented Dynamic Adaptive Model (ADAM)*. Chapman and Hall/CRC. [DOI: 10.1201/9781003452652](https://doi.org/10.1201/9781003452652). Online: https://openforecast.org/adam/
- Svetunkov, I. (2023). Smooth forecasting with the smooth package in R. arXiv:2301.01790. [DOI: 10.48550/arXiv.2301.01790](https://doi.org/10.48550/arXiv.2301.01790)

## See Also

- [[ADAM]] - Base ADAM function
- [[ES]] - Exponential Smoothing wrapper
- [[MSARIMA]] - Multiple Seasonal ARIMA
- [[OES]] - Occurrence ETS for intermittent demand
- [[Home]] - Package overview
