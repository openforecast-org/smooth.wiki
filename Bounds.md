<!--
---
title: Bounds
slug: Bounds
summary: The `bounds` parameter: "usual", "admissible", "none", and stability conditions on smoothing parameters.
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

# R: Admissible bounds (stability-focused)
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
| `"admissible"` | Stability-focused restrictions | Model stability | Medium |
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

Guarantees model stability by ensuring the eigenvalues of the discount matrix are within the unit circle. The exact bounds depend on the model structure.

**Key features:**
- Ensures that the impact of initial observations diminishes with the increase of the sample size
- More flexible than usual bounds
- Allows negative smoothing parameters in some cases
- Default for SSARIMA, and used for any model without ETS components (pure ARIMA in ADAM / MSARIMA)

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
| MA coefficients | Invertibility region |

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
| CES | `"admissible"` | Complex parameter stability |
| GUM | `"usual"` | `"admissible"` checks the stability of the transition matrix |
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
2. **ARIMA models**: Use `bounds="admissible"` for stability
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

## See Also

- [[ADAM]] - Main ADAM function
- [[Persistence]] - Smoothing parameters
- [[Orders-and-Lags]] - ARIMA order specification
- [[Loss-Functions]] - Loss function options
