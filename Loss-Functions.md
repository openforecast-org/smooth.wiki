<!--
---
title: Loss Functions
slug: Loss-Functions
summary: The `loss` parameter — likelihood, MSE/MAE/HAM, the twelve multi-step estimators, GPL, LASSO/RIDGE and custom callables, in R and Python.
status: stable
applies_to: [r, python, adam, es, ces, msarima, om]
related: [ADAM, Model-Estimation, Likelihood-and-Information-Criteria, Explanatory-Variables]
---
-->
# Loss Functions

`loss` selects the cost function the optimiser minimises. This page lists every
value both implementations accept, what each one computes, and where the two
languages part company.

## At a glance

| Field | R | Python |
|---|---|---|
| Argument | `loss` | `loss` |
| Type | character, or a function `(actual, fitted, B)` | `str`, or a callable `(actual, fitted, B)` |
| Default | `"likelihood"` | `"likelihood"` |
| Regularisation weight | `lambda` | `lambda_param`, or `**{"lambda": …}` |
| Multi-step horizon | `h` | `h` |
| Unknown value | error from `match.arg()` | `ValueError` |

## Which losses each function accepts

| Loss | `adam` / `es` / `msarima` and their `auto.*` | `ces` / `auto.ces` | `om` / `omg` |
|---|---|---|---|
| `likelihood`, `MSE`, `MAE`, `HAM` | R ✓ · Python ✓ | R ✓ · Python ✓ | R ✓ · Python ✓ |
| `LASSO`, `RIDGE` | R ✓ · Python ✓ | R ✗ · Python ✗ | R ✓ · Python ✓ |
| `MSEh`, `TMSE`, `GTMSE`, `MSCE`, `GPL` | R ✓ · Python ✓ | R ✓ · Python ✓ | ✗ |
| `MAEh`, `TMAE`, `GTMAE`, `MACE` | R ✓ · Python ✓ | ✗ | ✗ |
| `HAMh`, `THAM`, `GTHAM`, `CHAM` | R ✓ · Python ✓ | ✗ | ✗ |
| custom callable | R ✓ · Python ✓ | R ✓ · Python ✓ | R ✓ · Python ✓ |

`sma()` / `SMA` have no `loss` argument. `ssarima()` and `gum()` take the same
losses as `ces()`, a custom one included, and are R-only — see [[Roadmap]].

R's *formals* advertise fewer values than R accepts. `adam()` lists eleven and
`es()` / `msarima()` list nine, but all of them resolve `loss` through the same
`match.arg()` over the full set, so `es(y, loss="CHAM")` and
`msarima(y, loss="LASSO")` both work.

The analytical multi-step estimators (`aMSEh`, `aTMSE`, `aGTMSE`, `aMSCE`,
`aGPL`) are not implemented in either language — see [[Roadmap]].

## Single-step losses

With `e_t` the one-step error, `T` the number of in-sample observations, `B` the
estimated parameter vector and `d` the mean of the explanatory variables:

| Loss | Formula | Notes |
|---|---|---|
| `"likelihood"` | depends on `distribution` | Default. The only loss under which model selection, combination and Fisher information are valid. |
| `"MSE"` | `Σ e² / T` | Minimised by the mean. |
| `"MAE"` | `Σ \|e\| / T` | Minimised by the median; robust to outliers. |
| `"HAM"` | `Σ √\|e\| / T` | Half Absolute Moment. Minimised by the mode; very robust. |
| `"LASSO"` | `(1−λ)·√(Σ(e/d)²/T) + λ·Σ\|B\|` | L1 shrinkage of the parameter vector. |
| `"RIDGE"` | `(1−λ)·√(Σ(e/d)²/T) + λ·√(Σ B²)` | L2 shrinkage. |

For a multiplicative error the first term becomes `(1−λ)·√(Σ log(1+e)²/T)` in
both languages.

### R

```r
library(smooth)
y <- as.numeric(AirPassengers)

adam(y, "AAN", lags = 1, loss = "likelihood")
adam(y, "AAN", lags = 1, loss = "MAE")
```

### Python

```python
import numpy as np
from smooth import ADAM

ADAM(model="AAN", lags=[1], loss="likelihood").fit(y)
ADAM(model="AAN", lags=[1], loss="MAE").fit(y)
```

## Multi-step losses

These optimise against forecast errors over a horizon rather than one-step
errors. `E` is the `(T−h) × h` matrix of multi-step errors, `e_{t,j}` its
entries; every denominator is `T−h`.

| Squared | Absolute | Half | Reduction | Formula (squared column) |
|---|---|---|---|---|
| `"MSEh"` | `"MAEh"` | `"HAMh"` | horizon `h` only | `Σ_t e²_{t,h} / (T−h)` |
| `"TMSE"` | `"TMAE"` | `"THAM"` | trace: sum over horizons | `Σ_j Σ_t e²_{t,j} / (T−h)` |
| `"GTMSE"` | `"GTMAE"` | `"GTHAM"` | geometric trace | `Σ_j log(Σ_t e²_{t,j} / (T−h))` |
| `"MSCE"` | `"MACE"` | `"CHAM"` | cumulative over horizons | `Σ_t (Σ_j e_{t,j})² / (T−h)` |

The absolute column replaces `e²` with `|e|`, the half column with `√|e|`.

`"GPL"` — **Generalised Predictive Likelihood** — is the thirteenth, and the only
one that uses the covariance between horizons rather than a per-horizon
reduction:

```
GPL = log det( Eᵀ E / (T − h) )
```

`h` must be set, and must be positive. R raises *"The horizon "h" needs to be
specified and be positive in order for the multistep loss to work"*; Python
currently surfaces a `TypeError` from the C++ `ferrors()` call instead.

### R

```r
adam(y, "AAN", lags = 1, loss = "GPL", h = 3)
adam(y, "AAN", lags = 1, loss = "GTMSE", h = 12)
```

### Python

```python
ADAM(model="AAN", lags=[1], loss="GPL", h=3).fit(y)
ADAM(model="AAN", lags=[1], loss="GTMSE", h=12).fit(y)
```

## Regularisation

`lambda` lies in `[0, 1]` and splits the objective between fit and shrinkage —
`0` is unregularised, `1` is pure penalty. Variables are not normalised before
estimation; the parameters are divided by the mean values of the explanatory
variables instead.

The argument is `lambda` in R and `lambda_param` (or `**{"lambda": …}`) in
Python, in `ADAM`, its wrappers, `OM` and `OMG` alike. Python does not reject an
unknown keyword such as `reg_lambda`: it is swallowed by `**kwargs` and the
penalty weight stays at zero.

### R

```r
adam(y, "AAN", lags = 1, loss = "LASSO", lambda = 0.3)
om(y, model = "MNN", occurrence = "odds-ratio", loss = "RIDGE", lambda = 0.3)
```

### Python

```python
ADAM(model="AAN", lags=[1], loss="LASSO", lambda_param=0.3).fit(y)
OM(model="MNN", occurrence="odds-ratio", loss="RIDGE", lambda_param=0.3).fit(y)
```

## Custom losses

A callable taking `actual`, `fitted` and `B` — the full estimated parameter
vector — and returning a scalar.

### R

```r
customLoss <- function(actual, fitted, B) {
    return(mean(abs((actual - fitted) / actual)))
}

adam(y, "AAN", lags = 1, loss = customLoss)
```

### Python

```python
def custom_loss(actual, fitted, B):
    return np.mean(np.abs((actual - fitted) / actual))

ADAM(model="AAN", lags=[1], loss=custom_loss).fit(y)
```

The same signature is accepted by `ces()` / `CES`, `ssarima()` and `gum()`, whose
`logLik` stays the Normal likelihood at the estimates, as for their other losses,
and by `om()` / `omg()` and `OM` / `OMG`, where `actual` is the binary 0/1
indicator and `fitted` the predicted probability `p_t ∈ (0, 1)`.

## Losses for OM and OMG

Occurrence models take the single-step menu only — multi-step losses are
meaningless for a binary target.

| Loss | Meaning on the probability scale |
|---|---|
| `"likelihood"` | Bernoulli log-likelihood of the predicted probability (default) |
| `"MSE"` / `"MAE"` / `"HAM"` | The corresponding reduction of `o_t − p_t` |
| `"LASSO"` / `"RIDGE"` | Same penalty as `adam()`, acting on the full parameter vector |
| custom callable | `(actual, fitted, B) → scalar` |

For **OMG** the penalty acts on the joint vector `concat(B_A, B_B)`, so it is
shared across both sub-models. The C++ `omfitGeneral` state-space step always
runs first, producing the combined probability `p = p_A / (p_A + p_B)`; the loss
then decides what scalar reaches the optimiser. `"likelihood"` is the joint
Bernoulli, the others use the residual `o_t − p_combined`.

```r
om(y, model = "MNN", occurrence = "odds-ratio", loss = "LASSO", lambda = 0.3)
omg(y, modelA = "ANN", modelB = "ANN",
    loss = function(actual, fitted, B) sum(abs(actual - fitted)^3))
```

```python
OM(model="MNN", occurrence="odds-ratio", loss="LASSO", lambda_param=0.3).fit(y)
OMG(model_a="ANN", model_b="ANN",
    loss=lambda actual, fitted, B: np.sum(np.abs(actual - fitted) ** 3)).fit(y)
```

## What the loss implies for the likelihood

When `loss != "likelihood"` the log-likelihood and the information criteria are
still reported, computed from the distribution each loss corresponds to. R's
mapping, applied when `distribution="default"`:

| Loss | Assumed distribution |
|---|---|
| `"likelihood"` | `dnorm` (additive error) / `dgamma` (multiplicative) |
| `"MAE"`, `"MAEh"`, `"TMAE"`, `"GTMAE"`, `"MACE"` | `dlaplace` |
| `"HAM"`, `"HAMh"`, `"THAM"`, `"GTHAM"`, `"CHAM"` | `ds` |
| everything else | `dnorm` |

Every absolute-error loss maps to the Laplace distribution and every
half-moment loss to the S distribution, whatever the reduction over horizons.
Both languages report the same value in `m$distribution` / `model.distribution_`.

## R / Python parity

Measured on R 4.6.1 / smooth 4.5.1 against CPython 3.14.4 / smooth 1.0.8,
fitting `ETS(AAN)` to `AirPassengers` with `lags = 1`, `h = 3` and
`lambda = 0.3`, once per loss:

| Quantity | Result |
|---|---|
| `coef` | bit-identical for all 19 losses |
| `logLik` | bit-identical for all 19 losses |
| Assumed distribution | identical for all 19 losses |
| Loss value | bit-identical for 17; `LASSO` and `RIDGE` differ by 1 ulp (1.1e-16) |

The `LASSO` / `RIDGE` ulp is a grouping difference in the same formula: R writes
`sqrt(sum(x^2)/T)`, Python `np.linalg.norm(x)/sqrt(T)`.

```r
losses <- c("likelihood","MSE","MAE","HAM","LASSO","RIDGE",
            "MSEh","MAEh","HAMh","TMSE","TMAE","THAM",
            "GTMSE","GTMAE","GTHAM","MSCE","MACE","CHAM","GPL")
for (l in losses) {
    m <- adam(y, "AAN", lags = 1, loss = l, h = 3, lambda = 0.3, silent = TRUE)
    cat(sprintf("%-11s %.17g\n", l, m$lossValue))
}
```

```python
losses = ["likelihood", "MSE", "MAE", "HAM", "LASSO", "RIDGE",
          "MSEh", "MAEh", "HAMh", "TMSE", "TMAE", "THAM",
          "GTMSE", "GTMAE", "GTHAM", "MSCE", "MACE", "CHAM", "GPL"]
for loss in losses:
    kwargs = {"lambda_param": 0.3} if loss in ("LASSO", "RIDGE") else {}
    m = ADAM(model="AAN", lags=[1], loss=loss, h=3, **kwargs).fit(y)
    print(f"{loss:<11} {m.loss_value:.17g}")
```

## Notes and gotchas

1. **Model selection and combination are only valid under `loss="likelihood"`.**
   Other losses give the selector information criteria that are not comparable
   in the way it assumes.
2. **Fisher information requires `loss="likelihood"`.** For anything else, R's
   `summary()`, `vcov()`, `confint()`, `reapply()` and `reforecast()` need
   `bootstrap=TRUE`. Bootstrap inference is R-only; Python's `vcov()` /
   `confint()` / `summary()` are Fisher-Information based and take no
   `bootstrap` argument.
3. **An unrecognised loss name is an error in both languages.** R stops in
   `match.arg()`; Python raises `ValueError` listing the accepted values. The
   accepted set is per function, so `CES(loss="LASSO")` and
   `CES(loss="MAEh")` are rejected on both sides even though `ADAM` takes them.
4. **Multi-step losses need `h`.** See the error messages above.
5. **LASSO/RIDGE do not normalise the data.** Parameters are divided by the mean
   values of the explanatory variables instead.

## When to use each

| Loss | Best for |
|---|---|
| `"likelihood"` | General use, model selection, prediction intervals |
| `"MSE"` | Squared-error accuracy; produces mean forecasts |
| `"MAE"` | Robust estimation; minimised by the median |
| `"HAM"` | Very robust estimation; minimised by the mode |
| `"TMSE"` / `"GTMSE"` | Multi-horizon accuracy across the whole trace |
| `"MSCE"` | Cumulative-total accuracy over the horizon, e.g. inventory |
| `"GPL"` | Multi-horizon accuracy accounting for correlation between horizons |
| `"LASSO"` / `"RIDGE"` | Shrinkage; a better-controlled alternative to multi-step losses |
| custom | Domain-specific objectives |

<a id="references"></a>
## References

- Svetunkov, I. (2023). *Forecasting and Analytics with the Augmented Dynamic Adaptive Model (ADAM)*. Online: https://openforecast.org/adam/
    - Loss functions: [Chapter 11](https://openforecast.org/adam/ADAMETSEstimation.html).
- Svetunkov, I., Kourentzes, N., Killick, R. (2023). *Multi-step Estimators and Shrinkage Effect in Time Series Models*. Computational Statistics. [DOI: 10.1007/s00180-023-01377-x](https://doi.org/10.1007/s00180-023-01377-x).
- Pritularga, K., Svetunkov, I., Kourentzes, N. (2023). *Shrinkage Estimator for Exponential Smoothing Models*. International Journal of Forecasting, 39. [DOI: 10.1016/j.ijforecast.2022.07.005](https://doi.org/10.1016/j.ijforecast.2022.07.005).

## See Also

- [[ADAM]] — main ADAM function
- [[Model-Estimation]] — optimiser, information criterion, Fisher information
- [[Likelihood-and-Information-Criteria]] — how the criteria are computed
- [[Explanatory-Variables]] — regressors, which LASSO and RIDGE shrink
