<!--
---
title: Likelihood, Information Criteria et al.
slug: Likelihood-and-Information-Criteria
summary: Log-likelihood, point log-likelihoods, AIC, BIC, AICc, BICc, accuracy measures, prediction-likelihood score.
status: stable
applies_to: [all]
related: [ADAM, AutoADAM, Model-Estimation]
---
-->
# Likelihood, Information Criteria et al.

This page documents methods for evaluating model fit, comparing models, and assessing forecast accuracy in smooth models.

> **Note**: In Python, `loglik`, `aic`, `aicc`, `bic`, and `bicc` are available as properties, and `pointLik()` as the `point_lik()` method. The accuracy measures of a model fitted with `holdout=True` are in the `accuracy` property. `pAIC()`, `pAICc()`, `pBIC()`, `pBICc()` and a standalone `accuracy()` function are not yet implemented — see [[Roadmap]].

## Likelihood Functions

### logLik()

Extracts the log-likelihood value from the fitted model.

#### R Usage

```r
model <- adam(AirPassengers, "MMM", lags=12)

# Get log-likelihood
ll <- logLik(model)
print(ll)

# Access the value
as.numeric(ll)

# Degrees of freedom
attr(ll, "df")
```

#### Python Usage

```python
from smooth import ADAM

model = ADAM(model="MMM", lags=12)
model.fit(y)

# Get log-likelihood
ll = model.loglik
```

#### Output

**R**: Returns an object of class "logLik" containing:
- The log-likelihood value
- Degrees of freedom: the number of estimated parameters, `nparam()` — what it counts is in [[Model-Information#the-number-of-parameters]]
- Number of observations

**Python**: Returns a float with the log-likelihood value.

### pointLik()

Returns a vector of point log-likelihoods for each in-sample observation. Useful for identifying observations that contribute most to the likelihood.

Available in both languages: R's `pointLik()` and Python's `point_lik()` method, on `ADAM`, `ES`, `MSARIMA`, `SMA`, `CES`, `OM` and `OMG`.

#### R Usage

```r
library(greybox)  # Required for pointLik functions

model <- adam(AirPassengers, "MMM", lags=12)

# Point log-likelihoods
pll <- pointLik(model)

# Sum equals total log-likelihood
sum(pll)
logLik(model)

# Identify problematic observations
which.min(pll)  # Worst fitting observation

# Plot
plot(pll, type="h", main="Point Log-Likelihoods")
abline(h=0, col="red")
```

#### Python Usage

```python
import numpy as np
from smooth import ADAM

model = ADAM(model="MMM", lags=[1, 12]).fit(y)

# Point log-likelihoods — a NumPy array, one value per in-sample observation
pll = model.point_lik()

# Sum equals total log-likelihood
np.sum(pll)      # -525.92355...
model.loglik     # -525.92355...

# Identify problematic observations
int(np.argmin(pll))   # worst-fitting observation

# Plot
import matplotlib.pyplot as plt
plt.stem(pll)
plt.axhline(0, color="red")
```

#### Use Cases

- Identify outliers (observations with very low likelihood)
- Diagnostic for model specification
- Used in point information criteria (pAIC, pBIC etc)

## Information Criteria

### AIC, AICc, BIC, BICc

Standard information criteria for model selection.

#### R Usage

```r
model <- adam(AirPassengers, "MMM", lags=12)

# Individual criteria
AIC(model)   # Akaike Information Criterion
AICc(model)  # Corrected AIC (for small samples)
BIC(model)   # Bayesian Information Criterion
BICc(model)  # Corrected BIC
```

#### Python Usage

```python
from smooth import ADAM

model = ADAM(model="MMM", lags=12)
model.fit(y)

# Individual criteria
model.aic    # Akaike Information Criterion
model.aicc   # Corrected AIC (for small samples)
model.bic    # Bayesian Information Criterion
model.bicc   # Corrected BIC
```

#### Output

**R**: Returns numeric values for each criterion.

**Python**: Each property returns a float.

#### Formulas

| Criterion | Formula | Best For |
|-----------|---------|----------|
| AIC | -2·logLik + 2·k | General use |
| AICc | AIC + 2k(k+1)/(n-k-1) | Small samples (n/k < 40) |
| BIC | -2·logLik + k·log(n) | Large samples, parsimony |
| BICc | BIC + k·(log(n)+1)·k/(n-k-1) | Small samples, parsimony |

Where k = number of parameters, n = number of observations.

#### Comparing Models

```r
# Fit different models
model1 <- adam(AirPassengers, "ANN", lags=12)
model2 <- adam(AirPassengers, "AAN", lags=12)
model3 <- adam(AirPassengers, "AAA", lags=12)

# Compare using AICc
AICc(model1)
AICc(model2)
AICc(model3)

# Lower is better
models <- list(model1, model2, model3)
sapply(models, AICc)
```

### Point Information Criteria

Point versions of information criteria based on `pointLik()`. These help identify observations that contribute most to model complexity.

> **Python**: Not yet implemented.

#### R Usage

```r
library(greybox)  # Required for point IC functions

model <- adam(AirPassengers, "MMM", lags=12)

# Point information criteria
pAIC(model)
pAICc(model)
pBIC(model)
pBICc(model)
```

These return vectors (one value per observation) rather than single values.

## Accuracy

### accuracy()

Computes various accuracy measures for the model's forecasts.

> **Python**: No `accuracy()` function; a model fitted with `holdout=True` stores the same measures in the `model.accuracy` dict (see [[Fitted-Values-and-Forecasts]]).

#### R Usage

```r
model <- adam(AirPassengers, "MMM", lags=12, h=12, holdout=TRUE)

# Compute accuracy measures
accuracy(model)
```

```python
model = ADAM(model="MMM", lags=[12], h=12, holdout=True).fit(y)
model.accuracy
```

#### Measures Returned

See `greybox::measures()` for the full list.

## References

- Svetunkov, I. et al. (2026). *Statistical and Business Analytics with R*. Online: https://openforecast.org/sba/.
    - Information criteria: [Section 16.4](https://openforecast.org/sba/informationCriteria.html).
- Svetunkov, I. (2023). *Forecasting and Analytics with the Augmented Dynamic Adaptive Model (ADAM)*. Online: https://openforecast.org/adam/.
- *Incorporating risk preferences in forecast selection* (2026). *Journal of the Operational Research Society*. [DOI: 10.1080/01605682.2026.2620516](https://doi.org/10.1080/01605682.2026.2620516). Working paper: [GitHub](https://github.com/trnnick/working_papers/blob/fd1973624e97fc755a9c2401f05c78b056780e34/Kourentzes_2026_Incorporating%20risk%20preferences%20in%20forecast%20selectionk.pdf).
    - Point log-likelihoods in forecast selection.

## See Also

- [[ADAM]] - Main ADAM function
- [[AutoADAM]] - Automatic model selection
- [[Residuals-and-Errors]] - Forecast error analysis
- [[Coefficients-and-Parameters]] - Parameter extraction
