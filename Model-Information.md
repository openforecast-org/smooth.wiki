<!--
---
title: Model Information Methods
slug: Model-Information
summary: Dimensional and scale info on fitted models: nobs, nparam, sigma, the scale, extractScale/extractSigma, and how the degrees of freedom and the de-biasing of the scale are computed.
status: stable
applies_to: [all]
related: [ADAM, Coefficients-and-Parameters, Likelihood-and-Information-Criteria, Scale-Model, Residuals-and-Errors, Fitted-Values-and-Forecasts]
---
-->
# Model Information Methods

This page documents methods for extracting dimensional and scale information from fitted smooth models, and explains how the [degrees of freedom and the de-biasing of the scale](#degrees-of-freedom-and-de-biasing) are calculated.

## Summary Table

| Function | Returns | R | Python |
|----------|---------|---|--------|
| `nobs()` | Number of in-sample observations | `nobs(model)` | `model.nobs` |
| `nparam()` | Number of estimated parameters | `nparam(model)` | `model.nparam` |
| `sigma()` | De-biased residual standard deviation | `sigma(model)` | `model.sigma` |
| Scale | Scale of the error distribution (maximum likelihood estimate) | `model$scale` | `model.scale` |
| `extractScale()` | The scale — a vector when a [[Scale-Model]] is attached, a scalar otherwise | `extractScale(model)` | `model.extract_scale()` |
| `extractSigma()` | Standard deviation implied by that scale | `extractSigma(model)` | `model.extract_sigma()` |
| `is.scale()` | Whether a scale model is attached | `is.scale(model$scale)` | `model.scale_model is not None` |

For model type methods (`modelType()`, `modelName()`, `errorType()`), see [[Model-Specification]].

For structural methods (`orders()`, `lags()`), see [[Orders-and-Lags]].

For formula method, see [[Explanatory-Variables]].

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

model = ADAM(model="MMM", lags=12, h=12, holdout=True)
model.fit(y)

# Number of observations
n = model.nobs
```

#### Output

**R**: Returns an integer with the number of in-sample observations. `nobs(model, all=FALSE)` counts the non-zero ones only, which is what an occurrence model's scale is estimated on.

**Python**: Returns an int with the number of observations used for fitting.

When `holdout=TRUE`, `nobs()` returns the number of in-sample observations (excluding holdout).

### nparam()

Returns the number of estimated parameters in the model.

#### R Usage

```r
model <- adam(AirPassengers, "MAM", lags=12)

# Number of estimated parameters
nparam(model)

# The breakdown: rows "Estimated" / "Provided", columns
# "internal", "xreg", "occurrence", "scale", "all"
model$nParam
```

#### Python Usage

```python
from smooth import ADAM

model = ADAM(model="MAM", lags=12)
model.fit(y)

# Number of estimated parameters
n_params = model.nparam
```

#### Output

**R**: The total of the "Estimated" row of `model$nParam`.

**Python**: A float — an integer for a single model, the information-criteria-weighted average for a combination (`model="CCC"`), which can be fractional, as in R.

What counts is described in [Degrees of freedom and de-biasing](#the-number-of-parameters).

## Scale of the model

### The scale

`model$scale` (R) / `model.scale` (Python) is the scale of the error distribution: the parameter of the distribution as written in the ADAM monograph ([Tables 11.1–11.2](https://openforecast.org/adam/ADAMETSEstimationLikelihood.html), [Chapter 17](https://openforecast.org/adam/ADAMscaleModel.html)), estimated by maximum likelihood (divided by T, not de-biased):

| Distribution | Scale | Maximum likelihood estimate | Variance of the error, `v(scale)` |
|---|---|---|---|
| `dnorm` | σ² | Σe²/T | σ² |
| `dlaplace` | s | Σ\|e\|/T | 2s² |
| `ds` | s | Σ√\|e\|/(2T) | 120s⁴ |
| `dgnorm` | s | (β Σ\|e\|^β/T)^(1/β) | s² Γ(3/β)/Γ(1/β) |
| `dlnorm` | σ² of log(1+e) | 2(1 − √(1 − Σlog²(1+e)/T)) | σ² (in logs) |
| `dinvgauss` | σ² (dispersion) | Σe²/(1+e)/T | σ² |
| `dgamma` | σ² | Σe²/T | σ² |

For the multiplicative error and the log-domain distributions `e` is the relative error. The scale is what the likelihood uses, and what `sm()` models (see [[Scale-Model]]). With R, `$scale` holds the scale model instead once one is implanted; use `extractScale()` to get the values.

### sigma()

Returns the de-biased standard deviation of the residuals:

```
sigma = sqrt(SS / df)
```

where `SS` is Σe² for the additive distributions, Σlog²(residuals) for the log-domain ones and Σ(residuals − 1)² for `dinvgauss` and `dgamma` (their residuals are the ratios y / fitted), and `df` is defined in [Degrees of freedom and de-biasing](#degrees-of-freedom-and-de-biasing). It is a summary of the residuals for reporting; the intervals use the variance implied by the scale instead (see below).

#### R Usage

```r
model <- adam(AirPassengers, "MMM", lags=12)
sigma(model)
```

#### Python Usage

```python
model = ADAM(model="MMM", lags=12)
model.fit(y)
model.sigma
```

The units of sigma depend on the type of the error: original units for the additive error, relative (close to a percentage) for the multiplicative one.

### extractScale() and extractSigma()

`extractScale()` returns the scale: the scalar of the table above, or, when a [[Scale-Model]] is attached, the scale model's fitted values, which are that same quantity per observation (σ²ₜ for `dnorm`, sₜ for `dlaplace` and so on). A scale model asked for its own scale returns 1, since it *is* the scale.

`extractSigma()` returns the standard deviation the scale implies, `sqrt(v(scale))` from the table. Without a scale model it is `sigma()`.

#### R Usage

```r
model <- adam(AirPassengers, "MMM", lags=12)
extractScale(model)  # a single value

scaleModel <- sm(model, model="MNM", lags=12)
fullModel <- implant(model, scaleModel)
extractScale(fullModel)  # one value per observation
extractSigma(fullModel)
```

#### Python Usage

```python
model = ADAM(model="MMM", lags=12)
model.fit(y)
model.extract_scale()

model.scale_model = model.sm(model="MNM", lags=[12])
model.extract_scale()  # one value per observation
model.extract_sigma()
```

<a id="degrees-of-freedom-and-de-biasing"></a>
## Degrees of freedom and de-biasing

The maximum likelihood scale divides by the sample size T and is therefore biased downwards: the fitted parameters pull the residuals towards zero. Everything that needs the uncertainty of the error term — the prediction intervals, `multicov()`, `simulate()`, `reforecast()`, `rstandard()` — de-biases it the same way, in both languages.

<a id="the-number-of-parameters"></a>
### The number of parameters

`nparam()` counts every estimated parameter:

- the smoothing parameters, the damping parameter, the AR/MA parameters and the constant;
- the initial states, however they are obtained — `"optimal"`, `"two-stage"`, `"backcasting"`, `"complete"` and `"gradient"` all count the identifiable initials (see [[Initialisation]]);
- the regression coefficients and their smoothing parameters with `regressors="adapt"` (see [[Explanatory-Variables]]);
- the shape (`dgnorm`) or other distribution parameters when estimated;
- the parameters of an occurrence model (see [[OM]]);
- the scale, which is always estimated, whatever the loss. When a scale model is attached, its parameters replace that one scale parameter (R: the `scale` column of `model$nParam`).

A single seasonal component of lag m has m − 1 identifiable initials, whether the level is estimated or provided (with several seasonal lags, the initials they share are counted once). Provided parameters are not counted: they are in the "Provided" row of `model$nParam` (R) / `model.n_param` (Python). `nparam()` is the `df` attribute of `logLik()` and so enters the information criteria (see [[Likelihood-and-Information-Criteria]]).

### The degrees of freedom

The degrees of freedom of the scale are

```
df = nobs(model, all=FALSE) − (nparam(model) − k_scale)
```

where `k_scale` is the number of scale parameters (1, or the scale model's parameters) when the model was estimated by likelihood, and 0 otherwise: with likelihood the scale is one of the estimated parameters, and it must not de-bias itself. The observations are the non-zero ones, which is where an occurrence model's scale is estimated. When `df ≤ 0`, `df = nobs(model, all=FALSE)` (no de-biasing). `sigma()` uses the same `df`.

| | R | Python |
|---|---|---|
| df | `adam_dfScale(model)` (internal) | `model._df_scale` (internal) |

### The de-biasing rule

The bias is removed in the variance space: the variance of the error is multiplied by T/df. Since the variance is proportional to scale^p, the scale is multiplied by (T/df)^(1/p):

```
scale_debiased = scale · (T / df)^(1/p)
```

| Distribution | p | Correction of the scale |
|---|---|---|
| `dnorm`, `dlnorm`, `dinvgauss`, `dgamma` | 1 | T/df |
| `dlaplace`, `dgnorm` | 2 | √(T/df) |
| `ds` | 4 | (T/df)^(1/4) |

T is `nobs(model)` — all the observations, the denominator of the maximum likelihood estimate. For `dnorm` this gives `scale · T/df = Σe²/df = sigma()²`.

| | R (internal) | Python (internal) |
|---|---|---|
| Power p | `adam_scalePower()` | `scale_power()` |
| De-biased scale | `adam_scaleDebias()` | `scale_debias()` |
| Variance v(scale) | `adam_scaleVariance()` | `scale_variance()` |
| De-biased variance | `adam_varianceDebiased()` | (in `generate_prediction_interval`) |
| Random errors at a scale | `adam_errorsSimulate()` | `generate_errors()` |

### Where it is used

- **Analytical intervals** (`interval="approximate"`, `"prediction"` for additive models, `"semiparametric"` at h=1, R's `predict()`) and `multicov()` use the de-biased variance `v(scale) · T/df`, not `sigma()²`. So they come from the same estimated distribution as the likelihood and the simulations; for `dnorm` and `dgamma` the two coincide.
- **Simulated intervals**, `simulate()` and `reforecast()` draw the errors at the de-biased scale.
- **`rstandard()`** divides the residuals by the de-biased scale (its square root for `dnorm`/`dlnorm`, its square for `ds`) — see [[Residuals-and-Errors]].
- **With a scale model**, the same rule is applied to the scale model's forecasts (or fitted values in `simulate()`), with the `df` above.

### Why this rule

For a regression estimated by least squares the result is exact: E[Σe²] = σ²(T − k), so Σe²/(T − k) is unbiased for σ². For a location estimated by minimising Σ|e|^q — the maximum likelihood estimator for the Normal (q = 2), Laplace (q = 1), Generalised Normal (q = β) and S (q = ½) distributions — a second-order expansion gives

```
E[scale^q] ≈ s^q (T − q·k/2) / T
```

so `scale^q · T/(T − q·k/2)` is unbiased to that order. Expanded in k/T, this and the variance-space rule above coincide to first order for all of them (both multiply s by 1 + k/(2T), or 1 + k/(4T) for S); they differ at second order only.

A simulation (500 replications of regressions and of ETS(A,N,N) and ETS(A,N,A) models with T between 30 and 120, Normal, Laplace, S and Generalised Normal errors) found the two rules equally close to unbiased — within 0.015 of each other everywhere — so the simpler variance-space rule is used. Two biases remain that no choice of the rule removes:

- in seasonal state-space models σ² stays a few percent low after the correction (0.93–0.94 of the true value with 14 parameters): a dynamic model fits more than its parameter count suggests;
- the S scale is barely shrunk by the estimation (its maximum likelihood estimate is robust to the large residuals), so in seasonal models the correction overshoots by 8–13%.

Neither the de-biased scale nor `sigma()` accounts for the uncertainty of the parameters; `interval="complete"` does (see [[Refitting-and-Reforecasting]]).

## References

- Svetunkov, I. (2023). *Forecasting and Analytics with the Augmented Dynamic Adaptive Model (ADAM)*. Chapman and Hall/CRC. Online: https://openforecast.org/adam/.
    - Scale parameters: [Section 11.1](https://openforecast.org/adam/ADAMETSEstimationLikelihood.html).
    - Scale model: [Chapter 17](https://openforecast.org/adam/ADAMscaleModel.html).

## See Also

- [[ADAM]] - Main ADAM function
- [[Model-Specification]] - Model type methods (modelType, modelName, errorType)
- [[Orders-and-Lags]] - orders() and lags() methods
- [[Explanatory-Variables]] - formula() method
- [[Coefficients-and-Parameters]] - Extracting parameters
- [[Likelihood-and-Information-Criteria]] - logLik() and the information criteria
- [[Residuals-and-Errors]] - rstandard() and rstudent()
- [[Fitted-Values-and-Forecasts]] - Prediction intervals
- [[Visualisation-and-Output]] - Model output methods
- [[Scale-Model]] - Time-varying scale
