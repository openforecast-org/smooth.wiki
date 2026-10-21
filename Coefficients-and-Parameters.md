<!--
---
title: Coefficients and Parameters
slug: Coefficients-and-Parameters
summary: `coef()`, `confint()`, `vcov()`, `coefbootstrap()` and their Python equivalents.
status: stable
applies_to: [all]
related: [ADAM, Model-Estimation, Refitting-and-Reforecasting]
---
-->
# Coefficients and Parameters

This page documents methods for extracting and analysing model parameters from smooth models.

## coef() / coefficients()

Extracts the estimated parameters from the model.

### R Usage

```r
model <- adam(AirPassengers, "MMM", lags=12, h=12, holdout=TRUE)

# Extract all coefficients
coef(model)

# Same as
coefficients(model)
```

### Python Usage

```python
from smooth import ADAM

model = ADAM(model="MMM", lags=12)
model.fit(y)

# Extract all coefficients
coefficients = model.coef

# Matching parameter names (coef is a bare NDArray)
model.coef_names    # e.g. ['alpha', 'beta', 'gamma', 'level', 'trend', 'seasonal_1', ...]
```

### Output

**R**: Returns a named vector containing:
- Smoothing parameters (alpha, beta, gammas, deltas)
- Damping parameter (phi) if applicable
- ARIMA parameters (AR, MA coefficients) if applicable
- Initial states (level, trend, seasonal, ARIMA states)
- Regression coefficients if applicable

**Python**: Returns an NDArray containing the estimated parameter vector (B). The
matching labels (in the same order) are available via `model.coef_names`, which
mirror R's naming (`alpha`, `beta`, `gamma`/`gamma1`, `phi`, `level`, `trend`,
`seasonal_1`…, ARIMA `phi1[1]`/`theta1[1]`, regressor names, `constant`).

### Example

```r
model <- adam(AirPassengers, "MAM", lags=12)
coef(model)
# Output:
#       alpha        beta       gamma       level      trend  seasonal_1 ...
#   0.3521234   0.0012345   0.0001234 126.3456789   0.9987654   0.8765432 ...
```

## confint()

Computes confidence intervals for the estimated parameters.

### R Usage

```r
model <- adam(AirPassengers, "MMM", lags=12, h=12, holdout=TRUE)

# 95% confidence intervals (default)
confint(model)

# 99% confidence intervals
confint(model, level=0.99)

# Standard errors from the observed Fisher Information instead of the default OPG
confint(model, type="hessian")

# Bootstrap-based confidence intervals
confint(model, type="bootstrap", nsim=1000)
```

### Python Usage

```python
from smooth import ADAM

model = ADAM(model="MMM", lags=12)
model.fit(y)

# 95% confidence intervals (default) — returns a pandas DataFrame
model.confint()

# 99% confidence intervals
model.confint(level=0.99)

# Standard errors from the observed Fisher Information instead of OPG
model.confint(type="hessian")

# Only selected parameters
model.confint(parm=["alpha", "beta"])
```

> **Note**: The Python `confint()` reproduces R's interval construction, including
> the clamping of bounds to the admissible region for ETS smoothing parameters
> (`alpha`, `beta`, `gamma`, `phi`) and ARIMA AR/MA coefficients. The `type`
> argument (`"opg"` default / `"hessian"` / `"bootstrap"`) selects the covariance
> for the standard errors, same as `vcov()`.

### Parameters

| Parameter | Type (R) | Type (Python) | Default | Description |
|-----------|----------|---------------|---------|-------------|
| `object` / model | adam | `ADAM` (`self`) | - | Fitted model |
| `parm` | character | `list` / `str` / `None` | NULL / `None` | Which parameters (NULL/None = all) |
| `level` | numeric | `float` | 0.95 | Confidence level |
| `type` | character | `str` / `None` | `"opg"` | Covariance estimator for the SEs: `"opg"` (default), `"hessian"`, `"bootstrap"` |
| `bootstrap` | logical | `bool` | FALSE | **Deprecated** alias for `type="bootstrap"` (warns) |
| `step_size` | - | `float` / `None` | - / `None` | Finite-difference step for the OPG / Fisher Information |
| `...` | - | - | - | Additional parameters passed to `vcov()` / `coefbootstrap()` |

### Output

- **R**: a matrix with columns `S.E.` (if bootstrap=TRUE), lower bound (e.g. `2.5%`) and upper bound (e.g. `97.5%`).
- **Python**: a `pandas.DataFrame` indexed by the parameter names (`model.coef_names`) with columns `["S.E.", "<lo>%", "<hi>%"]` (e.g. `2.5%`, `97.5%`).

> **Python occurrence models**: `confint()` is available for both `OM` and `OMG`. `OM` overrides the Fisher Information path so the cumulative-logistic (`plogis`) occurrence distribution is handled correctly; `OMG` defines its own. See [[OM]].

## vcov()

Returns the variance-covariance matrix of the estimated parameters. The estimator
is selected by the `type` argument (R and Python):

| `type` | Covariance | Notes |
|---|---|---|
| `"opg"` | OPG / BHHH: `J⁻¹` with `J = Σₜ sₜ sₜ'` (outer product of the per-observation scores) | **Default.** Positive semi-definite by construction, so it returns finite standard errors even at boundary estimates |
| `"hessian"` | Observed Fisher Information: inverse negative Hessian of the log-likelihood at the optimum | Can be indefinite at active bounds |
| `"bootstrap"` | Empirical covariance of `coefbootstrap()` replicates | Slow; see [coefbootstrap()](#coefbootstrap) |

> **Deprecated**: the old `bootstrap=TRUE` switch still works but warns — use
> `type="bootstrap"` instead.

### What OPG is, and why it is the default

The OPG (Outer Product of Gradients, a.k.a. BHHH) estimator builds the
information matrix from the **per-observation scores** `sₜ = ∂ℓₜ/∂θ` (the
gradient of each observation's log-likelihood contribution, obtained from
`pointLik()`):

```
J = Σₜ sₜ sₜ'          →          vcov = J⁻¹
```

Because `J` is a sum of outer products, it is **positive semi-definite by
construction**. This matters at the boundary of the parameter space: when a
smoothing parameter is estimated at an active bound (e.g. a trend `beta = 0`),
the observed Hessian is often *indefinite*, so its inverse is not a valid
covariance and `type="hessian"` emits the *"Observed Fisher Information is not
positive semi-definite"* warning. OPG returns finite, non-negative variances
there. A parameter the data does not identify (e.g. an initial that washes out
when its smoothing parameter sits at a bound) receives an **infinite** OPG
variance — an honest "not identified" rather than a spurious number.

Each perturbed re-fit is checked to reproduce the fitted log-likelihood before
its scores are used; if it cannot (e.g. `regressors="select"` re-selects on
refit), the OPG path falls back to `type="hessian"`. It covers every engine —
`adam`, `ssarima`, `ces`, `gum`, `sparma`, and the occurrence models `om` /
`omg` (Bernoulli / coupled-Bernoulli score).

It is obtained by inverting the observed Fisher Information matrix (the negative
Hessian of the log-likelihood at the optimum) when `type="hessian"`.

### R Usage

```r
model <- adam(AirPassengers, "AAN", h=12, holdout=TRUE)

# Get covariance matrix (OPG / BHHH — the default)
V <- vcov(model)

# Observed Fisher Information instead
V <- vcov(model, type="hessian")

# Bootstrap-based covariance matrix
V <- vcov(model, type="bootstrap", nsim=1000)

# Heuristic estimation (fast approximation)
V <- vcov(model, heuristics=0.1)

# Standard errors
sqrt(diag(V))
```

### Python Usage

```python
import numpy as np
from smooth import ADAM

model = ADAM(model="AAN")
model.fit(y)

# Covariance matrix (OPG / BHHH — the default) — pandas DataFrame
V = model.vcov()

# Observed Fisher Information instead
V = model.vcov(type="hessian")

# Heuristic estimation (fast diagonal approximation)
V = model.vcov(heuristics=0.1)

# Standard errors
np.sqrt(np.diag(V))
```

> **Note**: `type="opg"` is the default in both R and Python and matches to
> finite-difference tolerance across `adam`/`om`/`omg`. For `type="hessian"`,
> when the model was fitted with `fi=True` the cached Fisher Information is
> reused; otherwise it is computed on demand. Bootstrap covariance
> (`type="bootstrap"`) is supported in both languages — Python dispatches to
> [`.coefbootstrap()`](#coefbootstrap), `method="cr"` only.

### Parameters

| Parameter | Type (R) | Type (Python) | Default | Description |
|-----------|----------|---------------|---------|-------------|
| `object` / model | adam | `ADAM` (`self`) | - | Fitted model |
| `type` | character | `str` / `None` | `"opg"` | Covariance estimator: `"opg"` (default), `"hessian"`, or `"bootstrap"` |
| `bootstrap` | logical | `bool` | FALSE / False | **Deprecated** alias for `type="bootstrap"` (warns). Python supports `method="cr"` only. |
| `heuristics` | numeric | `float` / `None` | NULL / `None` | If set, variance equals `abs(coef)*heuristics`. Fast approximation |
| `step_size` | - | `float` / `None` | - / `None` | Finite-difference step for the OPG / Fisher Information |
| `...` | - | - | - | Additional parameters passed to `coefbootstrap()` for `type="bootstrap"` |

### Output

Returns a square matrix (R) / `pandas.DataFrame` (Python) with:
- Rows/columns named by parameters (Python: `model.coef_names`)
- Diagonal contains variances
- Off-diagonal contains covariances

### Finite-difference step rule

The analytical FI is computed by central finite differences on the
cost function. R and Python share a single C++ implementation
(`src/headers/hessianCore.h`) that uses **per-parameter relative
steps**:

```
h_i = ε^(1/4) · max(|x_i|, 1)
```

For parameters with `|x_i| ≤ 1` (the smoothing parameters
α, β, γ, the damping φ, ARIMA AR/MA coefficients, OM persistence,
etc.) the step degenerates to the original absolute
`h = ε^(1/4) ≈ 1.22e-4` — so the result is bit-equivalent to a pure
absolute scheme. For parameters with `|x_i| > 1` (most importantly
the initial level / trend / seasonal states that enter `B` when
`initial="optimal"` or `"two-stage"` is used — these have magnitudes
on the data scale, e.g. `level ≈ 280` for AirPassengers) the step
scales up so the relative perturbation `h_i / |x_i|` stays above the
cost-function precision floor and the Hessian entry is recovered
without catastrophic cancellation.

`"two-stage"` is handled identically to `"optimal"` in the FI path:
the two share the same `B` shape (initials are estimated), the
staged path just hands the optimiser a better starting point. R
aliases `initialType="two-stage"` to `"optimal"` inside the FI
refit; Python's FI methods don't branch on initial type so the
relative-step C++ change is sufficient.

A post-hoc retry with `h = ε^(1/6) ≈ 7.4e-3` is kept as a safety
net for genuinely ill-conditioned models (`all(FI==0)` or `any
isnan(FI)` in a row), but fires rarely with the relative-step rule.

When the observed Hessian is undeterminable or non-PSD (the usual case at an
active bound), the default `type="opg"` already returns a valid PSD covariance;
`type="bootstrap"` provides a further alternative — see
[coefbootstrap()](#coefbootstrap) below.

<a id="coefbootstrap"></a>
## coefbootstrap()

Generates bootstrap estimates of model coefficients for inference. R's method is defined in `greybox` and extended for `adam` / `om` / `omg`; the Python port mirrors the same API on the `ADAM`, `ES`, `MSARIMA`, `OM`, `OMG` classes (`method="cr"` only — see *Differences* below).

### R Usage

```r
model <- adam(AirPassengers, "AAN", h=12, holdout=TRUE)

# Bootstrap with default settings
bootCoef <- coefbootstrap(model)

# Bootstrap with custom settings
bootCoef <- coefbootstrap(model, nsim=500, method="dsr", parallel=TRUE)

# Examine distribution
hist(bootCoef$coefficients[,"alpha"])

# Bootstrap confidence intervals
apply(bootCoef$coefficients, 2, quantile, probs=c(0.025, 0.975))

# Extract the covariance matrix
bootCoef$vcov
```

### Python Usage

```python
from smooth import ADAM
model = ADAM(model="AAN").fit(y)

# Bootstrap with default settings (nsim=1000)
boot = model.coefbootstrap()

# Reproducible with seed; smaller nsim for a quick sanity check
boot = model.coefbootstrap(nsim=100, seed=42)

# Bootstrap-based covariance and CIs go through the same dispatch
V = model.vcov(type="bootstrap", nsim=100, seed=42)
ci = model.confint(type="bootstrap", nsim=100, seed=42, level=0.95)

# Replicate matrix and empirical covariance
boot.coefficients   # pandas.DataFrame, nsim_effective × k
boot.vcov           # pandas.DataFrame, k × k
```

### Parameters

| Parameter | Type (R) | Type (Python) | Default | Description |
|-----------|----------|---------------|---------|-------------|
| `object` | adam / om / omg | `self` | - | Fitted model |
| `nsim` | integer | `int` | 1000 | Number of bootstrap samples |
| `size` | integer | `int` / `None` | floor(0.75*nobs(object)) | Size of each bootstrap sample (case resampling) |
| `replace` | logical | `bool` | FALSE | Sample with replacement |
| `prob` | numeric vector | array-like / `None` | NULL | Probability weights for sampling |
| `parallel` | logical/integer | `bool` / `int` | FALSE | Run replicates in parallel. R uses `foreach` + `doParallel`/`doMC`; Python uses `joblib.Parallel` (optional dep — `pip install "smooth[parallel]"`). Pass an integer to set the worker count explicitly. If joblib is missing, Python warns and falls back to serial. |
| `method` | character | `str` | "cr" | Bootstrap method: "cr" (Case Resampling) or "dsr" (Data Shape Replication). Python raises on `"dsr"` until `greybox::dsrboot` is ported |
| `seed` | - | `int` / `None` | - / `None` | Python-only — seeds the NumPy `Generator` for reproducible replicates |
| `verbose` | - | `bool` | - / `False` | Python-only — prints progress every 10% of replicates |

### Bootstrap Methods

| Method | Description | Python support |
|--------|-------------|----------------|
| `"cr"` | Case Resampling — resamples observations with varying sample sizes | ✓ |
| `"dsr"` | Data Shape Replication — model-free, creates data of similar shape to the original series | ✗ (raises `NotImplementedError`) |

### Output

R returns an object of class `"bootstrap"`; Python returns a `BootstrapResult` dataclass with the same fields:

| R `$` element | Python attribute | Description |
|---------------|------------------|-------------|
| `vcov` | `.vcov` | Empirical covariance of replicates (R: matrix; Python: `pd.DataFrame`) |
| `coefficients` | `.coefficients` | Replicate matrix, rows = replicates, columns = parameters |
| `method` | `.method` | `"cr"` or `"dsr"` |
| `nsim` | `.nsim` | Replicates requested |
| `size` | `.size` | Subsample size per replicate |
| `replace` | `.replace` | Sampling with replacement |
| `prob` | `.prob` | Sampling weights |
| `parallel` | `.parallel` | Whether parallel execution actually ran (Python flips this to `False` if `joblib` was missing) |
| `model` | `.model` | Model spec (e.g. `"AAN"`, `"omg"`) |
| `timeElapsed` | `.time_elapsed` | Wall-clock seconds |
| - | `.nsim_effective` | Python-only — replicates that converged (failures dropped) |
| - | `.metadata` | Python-only — additional information about the run |

### Differences from R

- Python supports `method="cr"` only. `method="dsr"` (Data Shape Replication via `greybox::dsrboot`) raises `NotImplementedError` until the underlying `dsrboot` helper is ported.
- Parallel execution uses `joblib.Parallel` instead of R's `foreach`/`doParallel`/`doMC`. `joblib` is an optional dependency (`pip install "smooth[parallel]"`). If it's not importable, `parallel=True` emits a one-line `UserWarning` and runs serially, mirroring R's "if `doParallel` is missing, fall back" pattern.
- Python adds two convenience kwargs: `seed=` (deterministic via `numpy.random.default_rng`) and `verbose=` (progress prints). With a fixed `seed=`, **serial and parallel runs produce bit-identical replicate matrices** — indices are pre-generated upstream and the optimiser is deterministic.
- Replicates that fail (non-convergence or mismatched parameter count) are silently dropped; `nsim_effective` records the surviving count. R does up to 100 retries for an OM replicate before giving up.


## References

- Svetunkov, I. (2023). *Forecasting and Analytics with the Augmented Dynamic Adaptive Model (ADAM)*. Chapman and Hall/CRC. Online: https://openforecast.org/adam/.
- Berndt, E.K., Hall, B.H., Hall, R.E., and Hausman, J.A. (1974). Estimation and Inference in Nonlinear Structural Models. *Annals of Economic and Social Measurement*, 3(4), 653-665.

## See Also

- [[ADAM]] - Main ADAM function
- [[Fitted-Values-and-Forecasts]] - Fitted values, forecasts and simulation
- [[Refitting-and-Reforecasting]] - Parameter uncertainty analysis
- [[Visualisation-and-Output]] - Plotting forecasts
