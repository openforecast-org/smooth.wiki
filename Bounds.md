<!--
---
title: Bounds
slug: Bounds
summary: The `bounds` parameter: "usual", "admissible", "none"; the admissible bounds keep the whole model forecastable.
status: stable
applies_to: [adam, es]
related: [Persistence, ADAM]
---
-->
# Bounds

This page documents the `bounds` parameter used across smooth functions to control parameter restrictions during estimation.

## At a glance

| Field | Value |
|---|---|
| Argument name | `bounds` |
| Type | string |
| Valid values | `"usual"`, `"admissible"`, `"none"` |
| Default (most functions) | `"usual"`; switched to `"admissible"` when the model has no ETS component (pure ARIMA, e.g. `msarima()`) |
| Default ([[CES]], [[SSARIMA]]) | `"admissible"` |
| Valid values for [[CES]] | `"admissible"`, `"none"` only |
| Applies to | R: all forecasting functions except `sma()`. Python: `ADAM`, `AutoADAM`, `ES`, `CES`, `AutoCES`, `MSARIMA`, `AutoMSARIMA`, `OM`, `OMG`. |

## The bounds Parameter

The `bounds` parameter specifies what restrictions to place on smoothing parameters and other model parameters during optimization.

### Basic Usage

```r
# R: Usual bounds (default for ETS)
model <- adam(y, model="AAA", lags=12, bounds="usual")

# R: Admissible bounds (the model is forecastable)
model <- adam(y, model="AAA", lags=12, bounds="admissible")
```

```python
# Python: Usual bounds
model = ADAM(model="AAA", lags=12, bounds="usual")
```

## Available Bounds Types

| Bounds | Description | Guarantees | Speed |
|--------|-------------|------------|-------|
| `"usual"` | Traditional ETS restrictions | Averaging behavior | Fast |
| `"admissible"` | The whole model is forecastable | Forecastability | Medium |
| `"none"` | No restrictions | None (potentially unstable) | Fast |

### Usual Bounds (`"usual"`)

The default for most functions. Restricts parameters to ensure the model behaves as an averaging/smoothing method:

**For ETS (Error, Trend, Seasonal):**

| Parameter | Restriction | Interpretation |
|-----------|-------------|----------------|
| α (alpha) | 0 ≤ α ≤ 1 | Level smoothing |
| β (beta) | 0 ≤ β ≤ α | Trend smoothing (cannot exceed level) |
| γ (gamma) | 0 ≤ γ ≤ 1-α | Seasonal smoothing |
| φ (phi) | 0 ≤ φ ≤ 1 | Damping parameter |

```r
# R: Usual bounds
model <- adam(y, model="AAA", lags=12, bounds="usual")
```

### Admissible Bounds (`"admissible"`)

Guarantees that the model is **forecastable**: the weights of the past observations in its forecasts decay, and the effect of its initial states converges (it may stay constant, but it does not grow). The parameters may leave the (0, 1) region, as long as the whole model stays forecastable.

**How it is checked.** A pure additive ADAM in the Single Source of Error form,

$$y_t = w' v_{t-l} + \epsilon_t, \qquad v_t = F v_{t-l} + g \epsilon_t,$$

has the ARIMA form $\phi(B) y_t = \theta(B) \epsilon_t$, with the AR polynomial $\phi(B) = \det(I - F L(B))$, the MA polynomial $\theta(B) = \det(I - D L(B))$, the discount matrix $D = F - g w'$ and $L(B) = \text{diag}(B^{l_1}, \dots, B^{l_k})$ (the lags of the components). The model is forecastable when the roots of $\theta(B)$ lie outside the unit circle, once the unit-root factors it shares with $\phi(B)$ are divided out. Those shared factors are modes of the model that the errors never reach: a smoothing parameter equal to zero, a constant, the redundant unit root of a level with a seasonal component. The check runs on the **whole model**: ETS, ARIMA and the regressors together, because the parts interact through $g w'$. For the multiplicative models the same check is applied to their matrices.

**Forecastability and stability.** Stability (Hyndman et al., 2008) requires every eigenvalue of $D$ inside the unit circle, so that the effect of *every* state decays. Forecastability is weaker. For example, ETS(A,N,N) is stable for $\alpha \in (0, 2)$ and forecastable for $\alpha \in [0, 2)$: with $\alpha = 0$ the level never updates, its initial value stays in every forecast, and yet the forecasts do not depend on the distant past. `"admissible"` allows such models; they are useful in practice (a constant level, a fixed seasonal pattern).

**ETS + ARIMA.** Each part can be fine while the model as a whole is not. ETS(A,N,N) with $\alpha = 1.9$ is forecastable on its own, and so is MA(1) with $\theta_1 = 0.1$, but together their MA polynomial is $1 + B - 0.1 B^2$, with a root inside the unit circle: the forecasts of that model depend more and more on the distant past. The admissible bounds reject it.

**ARIMA.** The AR polynomial must also be stationary. The MA polynomial is checked with the rest of the model, and an MA root on the unit circle that cancels with a difference is allowed: ARIMA(0,1,1) with $\theta_1 = -1$ is an over-differenced constant level plus noise, which is forecastable.

**Key features:**
- The forecasts do not depend on the distant past; the effect of the initial states converges
- More flexible than usual bounds: smoothing parameters above one, or negative, in some cases
- Smoothing parameters equal to zero and a constant are allowed
- Default for SSARIMA and CES, and used for any model without ETS components (pure ARIMA in ADAM / MSARIMA)

> Before smooth 4.6.0 (Python 1.2.0) the admissible bounds took the eigenvalues of $D$ lag by lag (the condition of Section 5.4 of the ADAM monograph) and checked the ARIMA part apart from the ETS one. Both ignore the terms of $g w'$ that link components of different lags or parts, and accepted seasonal ETS, GUM and ETS + ARIMA models that are not forecastable.

#### R

```r
# R: Admissible bounds (recommended for ARIMA)
model <- ssarima(y, orders=list(ar=1, i=1, ma=1), bounds="admissible")
```

#### Python

```python
model = ADAM(model="AAN", bounds="admissible")
model.fit(y)
```

**For ARIMA:**

| Parameter | Restriction |
|-----------|-------------|
| AR coefficients | Stationarity region |
| MA coefficients | Invertibility of the MA polynomial of the whole model (an MA root on the unit circle that cancels with a difference is allowed) |

### No Bounds (`"none"`)

No restrictions are applied. Use with caution.

**Warning:** Models estimated with `bounds="none"` may be:
- Unstable/Non-invertible (numerical issues)
- Difficult to interpret

#### R

```r
# R: No bounds (use carefully!)
model <- adam(y, model="AAA", lags=12, bounds="none")
```

#### Python

```python
model = ADAM(model="AAA", lags=12, bounds="none")
model.fit(y)
```

**When to use:**
- Research/experimentation
- When you know the optimal parameters lie outside usual bounds
- When other constraints prevent instability

## Bounds by Model Type

### ETS Models

| Model Type | Default Bounds | Recommended |
|------------|---------------|-------------|
| Additive (ANN, AAN, AAA, etc.) | `"usual"` | `"usual"` or `"admissible"` |
| Multiplicative (MNN, MAN, etc.) | `"usual"` | `"usual"` |
| Mixed (MAM, etc.) | `"usual"` | `"usual"` |

### ARIMA Models

| Model | Default Bounds | Recommended |
|-------|---------------|-------------|
| SSARIMA | `"admissible"` | `"admissible"` |
| MSARIMA | `"usual"`, switched to `"admissible"` (no ETS) | `"admissible"` |
| ADAM, pure ARIMA (`model="NNN"`) | `"usual"`, switched to `"admissible"` | `"admissible"` |
| ADAM, ETS + ARIMA | `"usual"` | `"admissible"` |

### Other Models

| Model | Default Bounds | Notes |
|-------|---------------|-------|
| CES | `"admissible"` | Forecastability of the whole model |
| GUM | `"usual"` | `"admissible"` checks the forecastability of the whole model |
| SMA | N/A | No smoothing parameters |

## Support by Function

| Function | `"usual"` | `"admissible"` | `"none"` |
|----------|-----------|----------------|----------|
| ADAM | Yes (default) | Yes | Yes |
| ES | Yes (default) | Yes | Yes |
| SSARIMA | Yes | Yes (default) | Yes |
| MSARIMA | Yes (default; switched to `"admissible"`) | Yes | Yes |
| CES | No | Yes (default) | Yes |
| GUM | Yes (default) | Yes | Yes |


## Custom Bounds

For fine-tuned control, you can pass custom lower and upper bound vectors.

### R

```r
# R: Custom bounds for specific parameters
model <- adam(y, model="AAN", bounds="none",
              initial="optimal",
              B=c(0.3, 0.1, 100, 1),  # Starting values
              lb=c(0.1, 0, 50, 0),     # Lower bounds
              ub=c(0.5, 0.2, 150, 2))  # Upper bounds
```

### Python

```python
# Python: Custom bounds via the nlopt_kwargs dict
model = ADAM(model="AAN", bounds="none",
             initial="optimal",
             nlopt_kwargs={"B": [0.3, 0.1, 100, 1],
                           "lb": [0.1, 0, 50, 0],
                           "ub": [0.5, 0.2, 150, 2]})
model.fit(y)
```

The order of parameters in `B`, `lb` and `ub` follows that of the estimated parameters (R: `names(model$B)`, Python: `model.coef_names`):
1. Smoothing parameters (α, β, γ, δ)
2. Damping parameter (φ)
3. ARMA parameters
4. Initial states
5. Parameters for explanatory variables

## Practical Recommendations

1. **ETS models**: Start with `bounds="usual"` (default)
2. **ARIMA and ETS + ARIMA models**: Use `bounds="admissible"`, which checks the whole model
3. **Multiplicative models**: `bounds="usual"` helps prevent extreme values
4. **Poor fit**: If estimation produces boundary values, try `bounds="admissible"`
5. **Research**: Use `bounds="none"` only when exploring parameter space

## References

- Svetunkov, I. (2023). *Forecasting and Analytics with the Augmented Dynamic Adaptive Model (ADAM)*. Online: https://openforecast.org/adam/
    - ETS bounds: [Section 4.7](https://openforecast.org/adam/ETSParametersBounds.html).
    - Stability — additive error: [Section 5.4](https://openforecast.org/adam/stabilityConditionAdditiveError.html).
    - Stability — multiplicative error: [Section 6.4](https://openforecast.org/adam/stabilityConditionMultiplicativeError.html).
    - ADAM-ARIMA bounds: [Subsection 9.2.2](https://openforecast.org/adam/ADAMARIMARecursive.html#parameters-bounds).
- Hyndman, R.J., et al. (2008). *Forecasting with Exponential Smoothing: The State Space Approach*. Springer. Chapter 10 (Stability and Invertibility).
- The study behind the check of the whole model, with its derivations and tests: `claimset/adam-admissible-bounds/` in the repository (a Claimset with its lab record).

## See Also

- [[ADAM]] - Main ADAM function
- [[Persistence]] - Smoothing parameters
- [[Orders-and-Lags]] - ARIMA order specification
- [[Loss-Functions]] - Loss function options
