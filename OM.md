<!--
---
title: OM — Occurrence Model
slug: OM
summary: Models the probability of demand occurrence for intermittent time series (iETS framework).
status: stable
applies_to: [r, python]
related: [OES, ADAM, Loss-Functions]
---
-->
# OM - Occurrence Model

OM models the probability of demand occurrence for intermittent time series. It implements the occurrence part of the iETS framework as a state-space model with a Bernoulli likelihood and one of several link functions. Available in both R (`om()`, `omg()`, `auto.om()`) and Python (`OM`, `OMG`, `AutoOM`).

> **Note**: iETS refers to the full model for demand sizes and demand occurrence. OM (oETS) refers to the occurrence part only. See [[ADAM]] for the full iETS model.

## Function signatures

### R

```r
om(data, model = "ZXZ", lags = c(frequency(data)),
   orders = list(ar = c(0), i = c(0), ma = c(0), select = FALSE),
   constant = FALSE, formula = NULL,
   regressors = c("use", "select", "adapt"),
   occurrence = c("auto", "fixed", "odds-ratio", "inverse-odds-ratio",
                  "direct", "general"),
   loss = c("likelihood", "MSE", "MAE", "HAM", "LASSO", "RIDGE"),
   h = 0, holdout = FALSE,
   persistence = NULL, phi = NULL,
   initial = c("backcasting", "optimal", "two-stage", "complete", "gradient"),
   arma = NULL,
   ic = c("AICc", "AIC", "BIC", "BICc"),
   bounds = c("usual", "admissible", "none"),
   ets = c("conventional", "adam"),
   smoother = c("default", "ma", "lowess", "supsmu", "global"),
   silent = TRUE, ...)

omg(data,
    modelA = "MNN", modelB = modelA,
    ordersA = list(ar = c(0), i = c(0), ma = c(0), select = FALSE),
    ordersB = ordersA,
    constantA = FALSE, constantB = constantA,
    formulaA = NULL, formulaB = formulaA,
    regressorsA = c("use", "select", "adapt"),
    regressorsB = regressorsA,
    persistenceA = NULL, persistenceB = persistenceA,
    phiA = NULL, phiB = phiA,
    armaA = NULL, armaB = armaA,
    etsA = c("conventional", "adam"),
    etsB = etsA,
    lags = c(frequency(data)),
    h = 0, holdout = FALSE,
    initial = c("backcasting", "optimal", "two-stage", "complete", "gradient"),
    loss = c("likelihood", "MSE", "MAE", "HAM", "LASSO", "RIDGE"),
    ic = c("AICc", "AIC", "BIC", "BICc"),
    bounds = c("usual", "admissible", "none"),
    model = NULL,
    smoother = c("default", "ma", "lowess", "supsmu", "global"),
    silent = TRUE, ...)

auto.om(data,
        model      = "ZXZ",
        lags       = c(frequency(data)),
        orders     = list(ar=c(3,3), i=c(2,1), ma=c(3,3), select=TRUE),
        formula    = NULL,
        regressors = c("use","select","adapt"),
        occurrence = c("fixed","odds-ratio","inverse-odds-ratio","direct","general"),
        h = 0, holdout = FALSE,
        persistence = NULL, phi = NULL,
        initial = c("backcasting","optimal","two-stage","complete","gradient"),
        arma = NULL,
        ic      = c("AICc","AIC","BIC","BICc"),
        bounds  = c("usual","admissible","none"),
        silent  = TRUE,
        parallel = FALSE,
        ets     = c("conventional","adam"),
        ...)
```

`om()` with `occurrence="general"` returns an `omg` object; with `occurrence="auto"` (the default) it selects the type as `auto.om()` does. See the [OMG](#omg-general-occurrence-model) and [AutoOM](#autoom) sections below.

### Python

```python
class OM(ADAM):
    def __init__(
        self,
        model: Union[str, List[str]] = "ZXZ",
        lags: Optional[Union[List[int], NDArray]] = None,
        ar_order: Union[int, List[int]] = 0,
        i_order: Union[int, List[int]] = 0,
        ma_order: Union[int, List[int]] = 0,
        orders: Optional[Dict[str, Any]] = None,
        constant: bool = False,
        regressors: Literal["use", "select", "adapt"] = "use",
        occurrence: str = "auto",
        loss: Union[
            Literal["likelihood", "MSE", "MAE", "HAM", "LASSO", "RIDGE", "custom"],
            Callable,
        ] = "likelihood",
        lambda_param: Optional[float] = None,
        h: int = 0,
        holdout: bool = False,
        persistence: Optional[Union[Dict[str, float], float]] = None,
        phi: Optional[float] = None,
        initial: Union[Dict[str, Any], str] = "backcasting",
        n_iterations: Optional[int] = None,
        arma: Optional[Dict[str, Any]] = None,
        ic: Literal["AIC", "AICc", "BIC", "BICc"] = "AICc",
        bounds: Literal["usual", "admissible", "none"] = "usual",
        verbose: int = 0,
        nlopt_kwargs: Optional[Dict[str, Any]] = None,
        ets: Literal["conventional", "adam"] = "conventional",
        smoother: SmootherType = SMOOTHER_DEFAULT,
        **kwargs,
    ) -> None: ...

    def fit(self, y: NDArray, X: Optional[NDArray] = None): ...  # returns self
    def predict(self, h: int, X: Optional[NDArray] = None, interval: str = "none",
                level=0.95, side="both", cumulative=False, nsim=10000,
                occurrence=None, scenarios=False, seed=None,
                point="skeleton"): ...  # returns ForecastResult

class OMG:
    def __init__(
        self,
        model_a: str = "MNN",
        model_b: Optional[str] = None,
        lags: Optional[List[int]] = None,
        orders_a: Optional[Dict[str, Any]] = None,
        orders_b: Optional[Dict[str, Any]] = None,
        constant_a: bool = False,
        constant_b: Optional[bool] = None,
        regressors_a: Literal["use", "select", "adapt"] = "use",
        regressors_b: Optional[str] = None,
        persistence_a: Optional[Dict[str, float]] = None,
        persistence_b: Optional[Dict[str, float]] = None,
        phi_a: Optional[float] = None,
        phi_b: Optional[float] = None,
        arma_a: Optional[Dict[str, Any]] = None,
        arma_b: Optional[Dict[str, Any]] = None,
        h: int = 0,
        holdout: bool = False,
        initial: Union[str, Dict[str, Any]] = "backcasting",
        n_iterations: Optional[int] = None,
        loss: Union[
            Literal["likelihood", "MSE", "MAE", "HAM", "LASSO", "RIDGE"],
            Callable,
        ] = "likelihood",
        lambda_param: Optional[float] = None,
        ic: Literal["AIC", "AICc", "BIC", "BICc"] = "AICc",
        bounds: Literal["usual", "admissible", "none"] = "usual",
        verbose: int = 0,
        nlopt_kwargs: Optional[Dict[str, Any]] = None,
        ets: Literal["conventional", "adam"] = "conventional",
        smoother: SmootherType = SMOOTHER_DEFAULT,
    ) -> None: ...

    def fit(self, y: NDArray, X: Optional[NDArray] = None) -> "OMG": ...
    def predict(self, h: int, X: Optional[NDArray] = None,
                interval: Literal["none"] = "none", level: Optional[float] = 0.95,
                side: str = "both"): ...  # returns ForecastResult

class AutoOM:
    def __init__(
        self,
        model: str = "ZXZ",
        lags: Optional[List[int]] = None,
        orders: Optional[Dict[str, Any]] = None,
        occurrence: Union[List[str], str] = list(_VALID_OCCURRENCE),
        h: int = 0,
        holdout: bool = False,
        persistence: Optional[Dict[str, float]] = None,
        phi: Optional[float] = None,
        initial: Union[str, Dict[str, Any]] = "backcasting",
        n_iterations: Optional[int] = None,
        constant: bool = False,
        arma: Optional[Dict[str, Any]] = None,
        regressors: Literal["use", "select", "adapt"] = "use",
        ic: Literal["AIC", "AICc", "BIC", "BICc"] = "AICc",
        bounds: Literal["usual", "admissible", "none"] = "usual",
        verbose: int = 0,
        nlopt_kwargs: Optional[Dict[str, Any]] = None,
        ets: Literal["conventional", "adam"] = "conventional",
        arima_select: bool = False,
        ar_order: Union[int, List[int], None] = None,
        i_order: Union[int, List[int], None] = None,
        ma_order: Union[int, List[int], None] = None,
        loss: Any = "likelihood",
        lambda_param: Optional[float] = None,
        smoother: SmootherType = SMOOTHER_DEFAULT,
    ) -> None: ...

    def fit(self, y: NDArray, X: Optional[NDArray] = None) -> Union[OM, OMG]: ...
```

`_VALID_OCCURRENCE` is `("fixed", "odds-ratio", "inverse-odds-ratio", "direct", "general")`. `OM(...)` with `occurrence="general"` returns an `OMG` instance and with `occurrence="auto"` (the default) an `AutoOM` instance, both through a `__new__` redirect; any other type returns an `OM`. `AutoOM(...).fit(...)` returns the best `OM` or `OMG` by the information criterion, as R's `auto.om()` does.

## Mathematical Framework

The iETS framework decomposes intermittent demand as:

```
y_t = o_t × z_t
```

Where `o_t ∈ {0, 1}` is the binary occurrence indicator and `z_t` is the demand size (modelled separately - see [[ADAM]]). OM focuses on the occurrence part:

```
o_t ~ Bernoulli(p_t)
p_t = link(μ_{a,t}, μ_{b,t})
```

Where `p_t ∈ (0, 1)` is the probability of non-zero demand, and `μ_{a,t}`, `μ_{b,t}` are conditional expectations of unobservable latent variables `a_t` and `b_t`. Each follows its own ADAM model - which may be pure ETS, pure ARIMA, or their combination, optionally extended with external regressors. For example, for OM with ETS(M,N,N) sub-model:

```
a_t = l_{a,t-1}(1 + ε_{a,t})
l_{a,t} = l_{a,t-1}(1 + α_a ε_{a,t})
μ_{a,t} = l_{a,t-1}
```

And similarly for `b_t`. The link function and the restrictions on `μ_{a,t}` and `μ_{b,t}` determine the occurrence subtype.

### Model Variants

Because each sub-model can be ETS, ARIMA, or their ETSX/ARIMAX variants (with regressors), the full class is called **OM** regardless of internal model type. The notation of specific variants follows the underlying sub-model:

| Underlying sub-model | Name | Example model name |
|----------------------|------|--------------------|
| ETS only | oETS | `oETS(MNN)[O]` |
| ARIMA only | oARIMA | `oARIMA(1,0,0)[O]` |
| ETS + regressors | oETSX | `oETSX(MNN)[O]` |
| ARIMA + regressors | oARIMAX | `oARIMAX(1,0,0)[O]` |
| ETS + ARIMA | oETS+ARIMA | `oETS(MNN)[O]+ARIMA(1,0,0)` |
| ETS + ARIMA + regressors | oETS+ARIMAX | `oETSX(MNN)[O]+ARIMA(1,0,0)` |
| None of them (`model="NNN"`) | oConstant level | `oConstant level[O]` |

All variants are fitted through the same `OM` / `om()` interface by combining the `model`, `orders` and regressor parameters. In R the regressors are columns of `data` (with `formula` selecting them); `om()` has no `xreg` argument, and one passed through `...` is ignored (`oes()` takes `xreg` and binds it to `y`, see [[OES]]). In Python the regressors are the columns of `X`. Both languages name the models as in the table, with the `X` of the regressors.

With regressors, the coefficients of the probability start from the logistic regression (`alm(distribution="plogis")`) of the occurrence indicator on all the observations, zeros and ones, with the opposite sign for the inverse odds ratio; `omg()` / `OMG` split them in halves between its two sides, whose probability depends on their difference. `om()` then takes at least 1000 iterations of the optimiser, as `adam()`. The forecast takes the future regressors from `newdata` (R) / `X` of `predict()` (Python).

## Link Functions (Occurrence Types)

| Type | Code | Link formula | Description |
|------|------|-------------|-------------|
| OM_F | `"fixed"` | p = T₁/T | Constant probability; no optimisation |
| OM_O | `"odds-ratio"` | p = μₐ/(μₐ+1) | Logistic-style; μ_b fixed at 1 |
| OM_I | `"inverse-odds-ratio"` | p = 1/(1+μ_b) | Inverse logistic; Croston-related; μ_a fixed at 1 |
| OM_D | `"direct"` | p = μₐ | Direct probability;  TSB-like; μₐ ∈ [0,1] |
| OM_G | `"general"` | p = μₐ/(μₐ+μ_b) | Both sub-models evolve - calls `OMG` |
| OM_A | `"auto"` | - | Automatic selection between the five above via `AutoOM` |

Where T₁ is the count of non-zero observations and T is the total number of observations.

### OM_F (Fixed)

Constant probability - no optimisation, no state equation:

```
o_t ~ Bernoulli(p)
p̂ = T₁/T
```

For an ETS-based OM_F the sub-model is forced to `"ANN"` with α = 0. A constant probability has no ARIMA and no regressors: they are dropped (`oETS(ANN)[F]`).

### OM_O (Odds-Ratio)

Sets μ_b = 1:

```
p_t = μ_{a,t} / (μ_{a,t} + 1)
```

Equivalent to a logistic transform of the latent state `a_t`. The `a_t` sub-model can be ETS, ARIMA, or ETSX/ARIMAX.

### OM_I (Inverse Odds-Ratio)

Sets μ_a = 1:

```
p_t = 1 / (1 + μ_{b,t})
```

Related to Croston's method when `1 + b_t` represents demand inter-arrival intervals.

### OM_D (Direct)

Imposes μ_a + μ_b = 1 with μ_a ∈ [0, 1]:

```
p_t = μ_{a,t} = min(l_{a,t-1}, 1)
```

Analogous to the TSB (Teunter–Syntetos–Babai) method, modelling the probability directly as a bounded state.

### OM_G (General)

No restrictions - both `a_t` and `b_t` evolve with their own independent ADAM models:

```
p_t = μ_{a,t} / (μ_{a,t} + μ_{b,t})
```

Most flexible but requires the most parameters. Implemented via `OMG` / `omg()`.

## iADAM Full Model Notation

iADAM is the model that joins the demand occurrence with the demand sizes parts. Here is an example with the iETS, i.e. model that has ETS components only:

**iETS(E,T,S)_X(E,T,S)(E,T,S)**

- First brackets: ETS model for demand sizes (`z_t` component)
- Subscript letter: Occurrence subtype (F, O, I, D, G)
- Second brackets: ETS model for `a_t`
- Third brackets: ETS model for `b_t` (only for OM_G)

Examples:
- `iETS(M,N,N)_F`: Fixed probability, MNN for sizes
- `iETS(M,M,N)_O(M,N,N)`: Odds-ratio, MMN for sizes, MNN for occurrence
- `iETS(M,N,N)_G(M,N,N)(A,A,N)`: General, different sub-models for `a_t` and `b_t`

When discussing the occurrence part alone, the bracket shows the sub-model type, e.g. `oETS(MNN)[O]`, `oARIMA(1,0,0)[O]`, `oETS(MNN)[O]+ARIMA(1,0,0)`.

## Class Routing (Python)

`OM` is the single entry point. It transparently dispatches to specialised classes:

| Call | Returns |
|------|---------|
| `OM(occurrence="fixed")` | `OM` instance |
| `OM(occurrence="odds-ratio")` | `OM` instance |
| `OM(occurrence="inverse-odds-ratio")` | `OM` instance |
| `OM(occurrence="direct")` | `OM` instance |
| `OM(occurrence="general")` | `OMG` instance |
| `OM(occurrence="auto")`, or `OM()` | `AutoOM` instance (before `.fit()`); calling `.fit()` returns the best `OM` or `OMG` |

Users only need to import `OM`; the other classes (`OMG`, `AutoOM`) are available for explicit use.

The redirect passes all the arguments given to `OM` on, as R's `om()` passes them to `omg()` and `auto.om()`. For `"general"`, `model`, `constant`, `regressors`, `persistence`, `phi` and `arma` become those of sub-model A (and so of B), and the orders (`orders` or `ar_order` / `i_order` / `ma_order`) become `orders_a`. For `"auto"`, the orders of `OM` go to `AutoOM` without selection, as R's `om()` passes its default `orders` with `select=FALSE`: `OM()` selects no ARIMA, while `AutoOM()` does. An argument the target does not take raises a `TypeError`.

## ETS Model Specification

OM uses the same three-letter ETS codes as ADAM (Error–Trend–Seasonal). The same wildcards apply:
- `"Z"` - auto-select from {A, M}
- `"X"` - auto-select from {N, A, Ad, M, Md}
- `"N"` - force None

Default: `model="ZXZ"`. Check [[ADAM]] for mode details.

For `occurrence="fixed"` the model is forced to `"ANN"` (constant probability, α = 0).

OM also supports ARIMA components (via `orders`, `ar_order`, `i_order`, `ma_order`) and external regressors (via `formula` and `data` in R, `X` in Python, and `regressors`). The `oes()` R function is an ETS-only wrapper of `om()` that disables ARIMA and `formula`, and takes the regressors in `xreg` - see [[OES]].

## Usage

### om() / OM — Basic Models

#### R

```r
library(smooth)
y <- rbinom(120, 1, 0.6)

# Fixed probability (no smoothing)
m_fixed <- om(y, occurrence="fixed")

# Odds-ratio (logistic link)
m <- om(y, model="MNN", occurrence="odds-ratio")
forecast(m, h=12)

# Inverse odds-ratio (Croston-related)
m <- om(y, model="MNN", occurrence="inverse-odds-ratio")

# Direct (TSB-like)
m <- om(y, model="MNN", occurrence="direct")

# With holdout validation
m <- om(y, model="MNN", occurrence="odds-ratio", h=12, holdout=TRUE)

# With seasonal lags
m <- om(y, model="MNA", lags=c(1, 7), occurrence="odds-ratio")
```

#### Python

```python
from smooth import OM
import numpy as np
y = np.array([0,1,0,0,1,1,0,1,0,0,1]*10, dtype=float)

# Fixed probability (no smoothing)
m_fixed = OM(occurrence="fixed")
m_fixed.fit(y)

# Odds-ratio (logistic link)
m = OM(model="MNN", occurrence="odds-ratio")
m.fit(y)
fc = m.predict(h=12)
fc.mean   # pd.Series of probability forecasts ∈ [0,1]

# Inverse odds-ratio (Croston-related)
m = OM(model="MNN", occurrence="inverse-odds-ratio")
m.fit(y)

# Direct (TSB-like)
m = OM(model="MNN", occurrence="direct")
m.fit(y)

# With holdout validation
m = OM(model="MNN", occurrence="odds-ratio", h=12, holdout=True)
m.fit(y)

# With seasonal lags
m = OM(model="MNA", lags=[1, 7], occurrence="odds-ratio")
m.fit(y)
```

### om() / OM — ARIMA Components

#### R

```r
# Pure ARIMA(1,0,0) — oARIMA(1,0,0)[O]
m <- om(y, model="NNN", orders=list(ar=1, i=0, ma=0), occurrence="odds-ratio")

# ETS + ARIMA — oETS(MNN)[O]+ARIMA(1,0,0)
m <- om(y, model="MNN", orders=list(ar=1, i=0, ma=0), occurrence="odds-ratio")
```

#### Python

```python
# Pure ARIMA(1,0,0) — oARIMA(1,0,0)[O]
m = OM(model="NNN", ar_order=1, occurrence="odds-ratio")
m.fit(y)

# ETS + ARIMA — oETS(MNN)[O]+ARIMA(1,0,0)
m = OM(model="MNN", ar_order=1, occurrence="odds-ratio")
m.fit(y)
```

### om() / OM — External Regressors

#### R

```r
X <- cbind(y=y, x1=runif(120))

# oETSX — ETS with fixed regressor; the regressors are columns of data
m <- om(X, model="MNN", occurrence="odds-ratio", formula=y~x1)

# Automatic regressor selection
m <- om(X, model="MNN", occurrence="odds-ratio", formula=y~x1,
        regressors="select")
```

`regressors="select"` selects the regressors (never the response) with `stepwise(distribution="plogis")` on the occurrence indicator of all the in-sample observations, zeros and ones, and refits the model with the selected ones and `regressors="use"`. `omg()` / `OMG` select those of each side the same way (`regressorsA` / `regressors_a`, `regressorsB` / `regressors_b`), through a preliminary `om()` / `OM` fit of that side, which also resolves a model with `Z`/`X`/`Y` components. That preliminary fit sees the in-sample data only: with `holdout=TRUE` the holdout enters neither the selection of the regressors nor that of the model.

In R, a `formula` is applied to the data before the selection: its transformations, interactions and factors are expanded, the selection runs over the resulting columns, and the model is refitted with the formula terms of the selected ones (a selected dummy brings back its whole factor). When none is selected, as can happen on this random `x1`, the model is refitted on the response only, with the formula `y~1`. Python has no `formula` and selects among the columns of `X`; see [[Explanatory-Variables]].

#### Python

```python
X = np.random.rand(len(y), 1)

# oETSX — ETS with fixed regressor
m = OM(model="MNN", occurrence="odds-ratio", regressors="use")
m.fit(y, X=X)

# Automatic regressor selection
m = OM(model="MNN", occurrence="odds-ratio", regressors="select")
m.fit(y, X=X)
```

<a id="omg-general-occurrence-model"></a>
### omg() / OMG — General Model

#### R

```r
# Same ETS model for both sub-models
m <- omg(y, modelA="MNN", modelB="MNN", h=12)

# Different ETS models for a_t and b_t
m <- omg(y, modelA="MNN", modelB="AAN", h=12)

# Access individual sub-model states
m$modelA$states   # sub-model A states
m$modelB$states   # sub-model B states

# Seasonal data
m <- omg(y, modelA="MNA", modelB="MNA", lags=c(1, 7))
```

#### Python

```python
from smooth import OMG

# Same model for both sub-models
m = OMG(model_a="MNN", model_b="MNN")
m.fit(y)
print(m.model_name)  # "oETS[G](MNN)(MNN)"

# Different models for a_t and b_t
m = OMG(model_a="MNN", model_b="AAN")
m.fit(y)

# Access individual sub-model fitted values
m.model_a.fitted   # sub-model A probabilities (odds-ratio side)
m.model_b.fitted   # sub-model B probabilities (inverse-odds-ratio side)

# Seasonal data
m = OMG(model_a="MNA", model_b="MNA", lags=[1, 7])
m.fit(y)
```

#### `actuals()` on `omg`

`actuals(omg_obj)` (R) and `OMG.actuals` (Python) return the binary occurrence indicator (0/1) built from the original input series. In R it has the **same class** (`ts` / `zoo` / numeric) as `actuals(om(y))` on the same series, because the `omg` object stores the input series under `$data`.

<a id="autoom"></a>
### auto.om() / AutoOM — Automatic Selection

#### R

```r
# Try all types, select best by AICc (ARIMA orders are selected too, by default)
m <- auto.om(y, model="ZXZ", ic="AICc")
m$occurrence          # winning type, e.g. "odds-ratio"
forecast(m, h=12)

# Restrict candidates to a subset
m <- auto.om(y, model="MNN",
             occurrence=c("odds-ratio", "inverse-odds-ratio", "general"),
             ic="AICc")
```

#### Python

```python
from smooth import AutoOM

# Try all types, select best by AICc — returns OM or OMG directly
m = AutoOM(model="ZXZ", ic="AICc").fit(y)
print(m.model_name)    # e.g. "oETS(MNN)[O]"
print(m.time_elapsed_) # total selection time in seconds
fc = m.predict(h=12)

# Restrict candidates to a subset
m = AutoOM(model="MNN",
           occurrence=["odds-ratio", "inverse-odds-ratio", "general"]).fit(y)

# No ARIMA part
m = AutoOM(model="MNN", orders={"ar": 0, "i": 0, "ma": 0}).fit(y)
```

Both select the ARIMA orders by default, up to `ar=c(3,3), i=c(2,1), ma=c(3,3)`: for every occurrence type but the general one, ADAM's ARIMA selector runs on the residuals of the model without ARIMA, with `om()` / `OM` as the fitter. Pass `orders=list(ar=0, i=0, ma=0)` / `orders={"ar": 0, "i": 0, "ma": 0}` to switch it off. `om(occurrence="auto")` / `OM(occurrence="auto")` select no ARIMA unless their `orders` ask for it.

## Inference and Output

Support for the inference/output methods differs between the R and Python implementations:

| Method | R `om` | R `omg` | Python `OM` | Python `OMG` |
|--------|:------:|:-------:|:-----------:|:------------:|
| `print()` / `str()` | ✓ | ✓ | ✓ | ✓ |
| `coef()` / `.coef` (+ `.coef_names`) | ✓ | ✓ (`coef.omg`: A's, then B's, named `A:` / `B:`) | ✓ | ✓ |
| `vcov()` | ✓ (`vcov.om`) | ✓ (`vcov.omg`) | ✓ (Bernoulli / coupled score; FI path overridden for the `plogis` link) | ✓ |
| `confint()` | ✓ (via `confint.adam`) | ✓ (`confint.omg`) | ✓ | ✓ |
| `summary()` | ✓ (`summary.om`) | ✓ (`summary.omg`) | ✓ | ✓ |

### R

```r
y <- rbinom(120, 1, 0.6)

# Single occurrence model
m <- om(y, model="MNN", occurrence="odds-ratio")
summary(m)          # estimates, standard errors, confidence intervals
vcov(m)             # covariance matrix (OPG / BHHH by default; type="hessian" for the observed FI)
confint(m)          # 95% confidence intervals

# General model: joint covariance / intervals over both sub-models
g <- omg(y, modelA="MNN", modelB="MNN")
summary(g)          # A: / B: prefixed parameter blocks
confint(g, level=0.9)
```

### Python

```python
from smooth import OM, OMG

m = OM(model="MNN", occurrence="odds-ratio")
m.fit(y)
print(m)            # concise model report
m.coef              # estimated parameter vector (NDArray)
m.coef_names        # matching parameter labels

g = OMG(model_a="MNN", model_b="MNN")
g.fit(y)
print(g.model_name) # "oETS[G](MNN)(MNN)"
g.model_a.fitted    # sub-model A probabilities
g.model_b.fitted    # sub-model B probabilities

# Covariance: OPG (default), the observed FI, or bootstrap
g.vcov(type="opg")      # coupled-Bernoulli OPG (PSD by construction)
g.vcov(type="hessian")  # observed Fisher Information
```

> **Inference notes**: `vcov()` / `confint()` / `summary()` for `om` and `omg`
> default to the **OPG / BHHH** covariance (`type="opg"`) — the outer product of
> the per-observation Bernoulli scores (`pointLik.om`), positive semi-definite by
> construction, so it gives finite standard errors even when a smoothing
> parameter sits at a bound. Pass `type="hessian"` for the observed Fisher
> Information or `type="bootstrap"` for the bootstrap. See
> [[Coefficients-and-Parameters]].
>
> `initial="gradient"` is also supported for `om`/`omg`: it profiles the
> occurrence loss over the initials (coupled over the shared probability for
> `omg`), reaching optimal-quality initials at near-backcasting cost. See
> [[Initialisation]].

## Parameters

### OM Core Parameters

| Parameter | Type (R) | Type (Python) | Default (R / Python) | Description |
|-----------|----------|---------------|----------------------|-------------|
| `data` / `y` | vector/ts | NDArray | - | Binary or non-binary series; binarised automatically (non-zero → 1) |
| `model` | character | str | `"ZXZ"` | ETS specification or wildcard |
| `lags` | vector | int/List[int]/None | `frequency(y)` / `[1]` | Seasonal period(s) |
| `orders` | list | Dict/None | zeros | ARIMA orders as `list(ar=, i=, ma=)` / `{"ar":, "i":, "ma":}` |
| `ar_order` | - | int/List[int] | 0 | AR order(s) (Python alternative to `orders`) |
| `i_order` | - | int/List[int] | 0 | Integration order(s) |
| `ma_order` | - | int/List[int] | 0 | MA order(s) |
| `occurrence` | character | str | `"auto"` | Link function type; see link table above. `"general"` returns an `omg` / `OMG`, `"auto"` selects the type (in Python, an `AutoOM`) |
| `constant` | logical | bool | FALSE / False | Include constant/drift term |
| `formula` | formula | - | NULL | External regressors formula (R only; Python takes the regressors through `X`) |
| `regressors` | character | str | `"use"` | Regressor handling: `"use"`, `"select"` (stepwise on the occurrence indicator), or `"adapt"` |
| `persistence` | vector | Dict[str,float]/None | NULL / None | Fixed smoothing parameters; keys `"alpha"`, `"beta"`, `"gamma"` |
| `phi` | numeric | float/None | NULL / None | Damping parameter |
| `initial` | character | str/Dict | `"backcasting"` | Initialisation: `"backcasting"`, `"optimal"`, `"two-stage"`, `"complete"`, `"gradient"` |
| `arma` | list | Dict/None | NULL / None | Fixed ARMA coefficients |
| `loss` | character / function | str / Callable | `"likelihood"` | Optimisation objective. Single-step strings: `"likelihood"` (Bernoulli on the predicted probability), `"MSE"`, `"MAE"`, `"HAM"` (on the probability-scale residual `ot - p_t`), `"LASSO"` / `"RIDGE"` (regularised — pair with `lambda` / `lambda_param`). A callable `(actual, fitted, B) → scalar` is also accepted for a custom loss. See [[Loss-Functions]] for the full menu and formulas. |
| `lambda` (R) / `lambda_param` (Python) | numeric | float / None | 0 / None | Penalty weight for `"LASSO"` / `"RIDGE"` — `0` is unregularised, `1` is pure penalty. Acts on the parameter vector `B` (for [[OM]]) or the joint `concat(B_A, B_B)` (for [[OM#omg-general-occurrence-model]]). |
| `ic` | character | str | `"AICc"` | Information criterion: `"AIC"`, `"AICc"`, `"BIC"`, `"BICc"` |
| `bounds` | character | str | `"usual"` | Parameter bounds: `"usual"`, `"admissible"`, `"none"` |
| `h` | integer | int | 0 | Forecast horizon |
| `holdout` | logical | bool | FALSE / False | Hold out last `h` observations for validation |
| `verbose` | - | int | 0 | Verbosity level (Python only; R uses `silent`) |
| `nlopt_kwargs` | `...` | Dict/None | NULL / None | Advanced NLopt options (Python) / extra `...` args (R) |
| `ets` | character | str | `"conventional"` | ETS formulation: `"conventional"` (Hyndman et al. 2008) or `"adam"` (ADAM reformulation). Experimental. |
| `smoother` | character | str | `"default"` | Smoother used by [[msdecompose]] for the initial states: `"default"`, `"ma"`, `"lowess"`, `"supsmu"`, `"global"` |

### omg() / OMG — Additional Parameters

`lags`, `h`, `holdout`, `initial`, `loss`, `lambda` / `lambda_param`, `ic`, `bounds`, `smoother` and (Python) `n_iterations` / `verbose` / `nlopt_kwargs` are shared by both sub-models, as in `om()` / `OM`. The following are unique to `omg()` / `OMG`, exposing per-sub-model control via `_a` / `_b` suffixes:

| Parameter (R) | Parameter (Python) | Default (R / Python) | Description |
|---|---|---|---|
| `modelA` | `model_a` | `"MNN"` | ETS spec for sub-model A (odds-ratio side) |
| `modelB` | `model_b` | same as `modelA` / `model_a` | ETS spec for sub-model B (inverse-odds-ratio side) |
| `ordersA` | `orders_a` | zeros / None | ARIMA orders for sub-model A |
| `ordersB` | `orders_b` | same as `ordersA` / `orders_a` | ARIMA orders for sub-model B |
| `constantA` | `constant_a` | FALSE / False | Constant/drift for sub-model A |
| `constantB` | `constant_b` | FALSE / False | Constant/drift for sub-model B |
| `persistenceA` | `persistence_a` | NULL / None | Fixed smoothing for sub-model A |
| `persistenceB` | `persistence_b` | NULL / None | Fixed smoothing for sub-model B |
| `phiA` | `phi_a` | NULL / None | Damping for sub-model A |
| `phiB` | `phi_b` | NULL / None | Damping for sub-model B |
| `armaA` | `arma_a` | NULL / None | Fixed ARMA coefficients for sub-model A |
| `armaB` | `arma_b` | NULL / None | Fixed ARMA coefficients for sub-model B |
| `formulaA` | - | NULL | Regressor formula for sub-model A (R only) |
| `formulaB` | - | `formulaA` | Regressor formula for sub-model B (R only) |
| `regressorsA` | `regressors_a` | `"use"` | Regressor handling for sub-model A |
| `regressorsB` | `regressors_b` | same as `regressorsA` / `regressors_a` | Regressor handling for sub-model B |
| `etsA`, `etsB` | `ets` | `"conventional"` | ETS formulation. R sets it per sub-model (`etsB` defaults to `etsA`); Python has one `ets` for both |
| `model` | — | NULL | R only: an already fitted `omg` object; its sub-model parameters are reused and nothing is estimated |

### auto.om() / AutoOM — Additional Parameters

The arguments in the signatures above are forwarded to every candidate model (including both sub-models of the general/OMG candidate); in R, other `om()` arguments such as `constant`, `loss` or `smoother` pass through `...`. Python's `AutoOM` takes `constant`, `loss`, `lambda_param`, `n_iterations` and `smoother`, and has no `formula`. The following differ from `om()` / `OM`:

| Parameter (R) | Parameter (Python) | Type (R) | Type (Python) | Default (R / Python) | Description |
|---|---|---|---|---|---|
| `occurrence` | `occurrence` | character vector | List[str] | all 5 types | Occurrence types to compare; subset to restrict candidates |
| `parallel` | — | logical/integer | — | FALSE | Fit candidates in parallel using `foreach` (R only) |
| `ets` | `ets` | character | str | `"conventional"` | ETS formulation forwarded to every candidate: `"conventional"` or `"adam"` |
| `orders` | `orders` | list | Dict/None | `list(ar=c(3,3), i=c(2,1), ma=c(3,3), select=TRUE)` / None (the same) | ARIMA orders, the maximum ones with `select=TRUE`. `{"ar": 0, "i": 0, "ma": 0}` for no ARIMA |
| — | `arima_select`, `ar_order`, `i_order`, `ma_order` | — | bool, int/List[int]/None | — / `False`, None | The orders as in [[AutoADAM]], used when `orders` is None |

## Fitted Attributes

<a id="om-fitted-attributes"></a>
### OM Fitted Attributes

| Attribute (R) | Attribute (Python) | Type | Description |
|--------------|-------------------|------|-------------|
| `modelName(m)` | `m.model_name` | str | Full name, e.g. `"oETS(MNN)[O]"` |
| `fitted(m)` | `m.fitted` | NDArray | In-sample probability estimates ∈ (0,1) |
| `residuals(m)` | `m.residuals` | NDArray | `o_t − p̂_t` |
| `m$states` | `m.states` | NDArray | State matrix (components × T+lags) |
| `m$persistence` | `m.persistence_vector` | Dict | Smoothing parameters `{"alpha": ..., ...}` |
| `m$phi` | `m.phi_` | float/None | Damping parameter |
| `m$transition` | `m.transition` | NDArray | Transition matrix F |
| `m$measurement` | `m.measurement` | NDArray | Measurement matrix W |
| `m$initial` | `m.initial_value` | Dict | Initial states |
| `coef(m)` | `m.coef` | NDArray | Estimated parameter vector B |
| `logLik(m)` | `m.loglik` | float | Log-likelihood (Bernoulli) |
| `AIC(m)` | `m.aic` | float | AIC |
| `AICc(m)` | `m.aicc` | float | Corrected AIC |
| `BIC(m)` | `m.bic` | float | BIC |
| `BICc(m)` | `m.bicc` | float | Corrected BIC |
| `m$lossValue` | `m.loss_value` | float | Value of loss function |
| `m$distribution` | `m.distribution_` | str | Always `"plogis"` |
| `m$scale` | `m.scale` / `m.sigma` | float | `NA` / `nan` (no scale for Bernoulli) |
| `m$occurrence` | `m.occurrence` | str | Occurrence type used, e.g. `"odds-ratio"` (Python also has `m.occurrence_char`, the one-letter code, e.g. `"o"`) |
| `nobs(m)` | `m.nobs` | int | Number of in-sample observations |
| `m$accuracy` | `m.accuracy` | list / Dict | Holdout accuracy (when `holdout=TRUE`): the forecast against the occurrences of the holdout, scaled by the binary in-sample series |
| `m$timeElapsed` | `m.time_elapsed` | float | Estimation time (seconds) |

OM inherits all ADAM attributes; see [[ADAM]] for the full list.

<a id="omg-omg-additional-fitted-attributes"></a>
### omg() / OMG — Additional Fitted Attributes

`omg()` / `OMG` returns an object with the overall quantities of an [OM](#om-fitted-attributes) — `fitted`, `residuals`, `coef`, `loss_value` / `lossValue`, `loglik` / `logLik`, the information criteria, `nobs`, `occurrence` (`"general"`), `distribution_` (`"plogis"`) and the elapsed time. The state-space elements (`states`, `persistence`, `phi`, `transition`, `measurement`, `initial`) live on the two sub-models. Their states and fitted values, and the forecasts of both, come from the joint recursion of the two sides that was estimated, not from a separate fit of each side, so the forecasts continue the fitted values; each side runs on its own lags (model B with a longer seasonal lag than model A keeps its own seasonal phase). With `holdout=TRUE`, `accuracy` holds the measures of the forecast against the occurrences of the holdout, scaled by the series itself. In addition:

| Attribute (R) | Attribute (Python) | Description |
|---|---|---|
| `m$modelA` | `m.model_a` | Fitted `om` / `OM` sub-model A (odds-ratio side) |
| `m$modelB` | `m.model_b` | Fitted `om` / `OM` sub-model B (inverse-odds-ratio side) |
| `modelName(m)` | `m.model_name` | `"oETS[G](MNN)(MNN)"` |
| `fitted(m)` | `m.fitted` | Combined probability `a_t/(a_t + b_t)` |
| `coef(m)` | `m.coef` | Joint parameter vector: the parameters of model A followed by those of model B, named `A:...` / `B:...` as in `confint()` (Python: `m.coef_names`) |

### auto.om() / AutoOM — Fitted Attributes

`auto.om()` / `AutoOM.fit()` returns the best-fitting `om` / `OM` or `omg` / `OMG` object directly. All standard [OM](#om-fitted-attributes) or [OMG](#omg-omg-additional-fitted-attributes) fitted attributes are available on the returned model. One additional attribute is set:

| Attribute (R) | Attribute (Python) | Description |
|---|---|---|
| `m$timeElapsed` | `m.time_elapsed_` | Total selection time (seconds). In R it replaces the winner's own `timeElapsed`; in Python the winner keeps `time_elapsed` and gains `time_elapsed_` |

## Accessing Elements

### R

```r
# om()
m <- om(y, model="MNN", occurrence="odds-ratio")
modelName(m)        # "oETS(MNN)[O]"
fitted(m)           # in-sample probabilities
residuals(m)        # o_t - p̂_t
m$states            # state matrix
m$persistence       # smoothing parameters
logLik(m)
AIC(m); AICc(m); BIC(m)
coef(m)
forecast(m, h=12)

# omg()
g <- omg(y, modelA="MNN", modelB="MNN")
g$modelA            # fitted sub-model A
g$modelB            # fitted sub-model B
fitted(g)           # combined probability p_t = a/(a+b)
logLik(g); AIC(g)

# auto.om() — returns the best om or omg directly
a <- auto.om(y, model="ZXZ")
a$occurrence        # selected type, e.g. "odds-ratio"
a$timeElapsed       # selection time in seconds
forecast(a, h=12)
```

### Python

```python
# OM
m = OM(model="MNN", occurrence="odds-ratio")
m.fit(y)
m.model_name          # "oETS(MNN)[O]"
m.fitted              # in-sample probability estimates
m.residuals           # o_t - p̂_t
m.states              # state matrix
m.persistence_vector  # {"alpha": ..., ...}
m.aic; m.aicc; m.bic; m.bicc
fc = m.predict(h=12)
fc.mean               # pd.Series of probability forecasts ∈ [0,1]

# OMG
g = OMG(model_a="MNN", model_b="MNN")
g.fit(y)
g.model_a.fitted      # sub-model A probabilities
g.model_b.fitted      # sub-model B probabilities
g.fitted              # combined probability p_t = a/(a+b)
g.loglik; g.aic

# AutoOM — fit() returns the best OM or OMG directly
a = AutoOM(model="ZXZ").fit(y)
a.model_name        # e.g. "oETS(MNN)[O]"
a.time_elapsed_     # total selection time in seconds
fc = a.predict(h=12)
```

## Forecasts

`OM.predict()` / `OMG.predict()` and R's `forecast()` on `om` / `omg` return probability forecasts (`mean` ∈ [0,1]) in a `ForecastResult` (Python) or `adam.forecast` (R). Intervals on the probability scale are not implemented in either language: Python accepts `interval` and `level` and warns, R computes the forecast with `interval="none"`.

<a id="occurrence-in-adam"></a>
## Occurrence in ADAM

To model full intermittent demand (occurrence × demand sizes), pass `occurrence` to `adam()` / `ADAM`. A type name fits the occurrence model first, with the ETS form, ARIMA orders, lags and regressors of the demand sizes, and its fitted probabilities then scale the sizes. The accepted values are `"none"` (the default), `"auto"` (selected as by `auto.om()` / `AutoOM`), `"fixed"`, `"general"` (an `omg` / `OMG`), `"odds-ratio"`, `"inverse-odds-ratio"` and `"direct"`; R stops on an unknown string, while Python falls back to `"none"` without a warning. An already fitted `om` / `OMG` object (R also takes an `oes()` model or a `greybox::alm()` model) is used as it stands, and its parameters are not counted in the number of estimated parameters of the ADAM model.

```r
yi <- rbinom(120, 1, 0.4) * rpois(120, 5)   # intermittent demand
occ_model <- om(yi, model="MNN", occurrence="odds-ratio")
demand_model <- adam(yi, "MNN", occurrence=occ_model, h=12)
forecast(demand_model, h=12)
demand_model$occurrence   # the occurrence model
```

```python
rng = np.random.default_rng(3)
yi = rng.binomial(1, 0.4, 120) * rng.poisson(5, 120).astype(float)
occ_model = OM(model="MNN", occurrence="odds-ratio").fit(yi)

from smooth import ADAM
demand_model = ADAM(model="MNN", occurrence="odds-ratio").fit(yi)
fc = demand_model.predict(h=12)
demand_model.om_model     # the occurrence model fitted inside ADAM

reused = ADAM(model="MNN", occurrence=occ_model).fit(yi)
reused.nparam             # excludes the parameters of occ_model
```

## References

- Svetunkov, I. (2023). *Forecasting and Analytics with ADAM*. Chapter 13: <https://openforecast.org/adam/ADAMIntermittent.html>
- Svetunkov, I. & Boylan, J.E. (2023). iETS: State space model for intermittent demand forecasting. *International Journal of Production Economics*, 265, 109013. DOI: [10.1016/j.ijpe.2023.109013](https://doi.org/10.1016/j.ijpe.2023.109013)

## See Also

- [[ADAM]] - full iETS model (occurrence + demand sizes in one fit)
- [[OES]] - R-only `oes()` / `oesg()` ETS-only wrapper interface
- [[Fitted-Values-and-Forecasts]] - `predict()` output format
- [[Residuals-and-Errors]] - `residuals()`, `rmultistep()`, `outlierdummy()`
- [[Loss-Functions]] - full `loss` menu, LASSO/RIDGE regularisation, custom callable losses
