<!--
---
title: R vs Python differences
slug: R-Python-differences
summary: Current numerical and behavioural differences between R smooth and the Python port, with runnable scripts that reproduce every number on this page.
status: stable
applies_to: [all]
related: [Home, Roadmap, ADAM, OM, Scale-Model, Simulation-Functions]
---
-->
# R vs Python differences

The Python port is a *numerical* port: the two implementations share the same
C++ kernel, the same optimiser and the same initialisation, so on the same data
they are expected to return the same bits, not merely the same answer to a few
decimal places.

This page records where that holds and where it does not, **as measured on the
versions in the table below**. Every figure here comes from a script in this
page; nothing is quoted from memory. Re-run them after upgrading either side.

## Versions measured

| R side | Version | Python side | Version |
|---|---|---|---|
| R | 4.6.1 | CPython | 3.14.4 |
| `smooth` | 4.5.1 | `smooth` | 1.0.8 |
| `greybox` | 2.0.9 | `greybox` | 1.0.7 |
| `nloptr` | 2.2.1 | `nlopt` | 2.11.0 |
| `statmod` | 1.5.2 | `numpy` | 2.3.5 |
| `RcppArmadillo` | 15.4.2.1 | `scipy` | 1.17.1 |

Platform: Linux x86-64, glibc 2.43.

## The data every example uses

Run this once. It writes the file the Python snippets read, so both languages
see byte-identical inputs.

```r
library(smooth)
y <- as.numeric(AirPassengers)
write.csv(data.frame(y = y), "airpassengers.csv", row.names = FALSE)
```

```python
import numpy as np
import pandas as pd

y = pd.read_csv("airpassengers.csv")["y"].to_numpy(float)
```

The occurrence rows below use an intermittent series instead, spelled out
identically on both sides:

```r
yi <- c(rep(c(0, 0, 1, 0, 3, 0, 0, 2, 0, 0), 3), rep(c(0, 4, 2, 0, 5, 3, 0, 6, 1, 2), 3))
```

```python
yi = np.array(([0, 0, 1, 0, 3, 0, 0, 2, 0, 0] * 3) + ([0, 4, 2, 0, 5, 3, 0, 6, 1, 2] * 3), float)
```

## 1. Model fits agree bit for bit

### Example

```r
library(smooth)
y <- as.numeric(AirPassengers)
m <- adam(y, "MAM", lags = c(1, 12), initial = "backcasting")
cat(sprintf("%.17g\n", c(logLik(m), coef(m), forecast(m, h = 12)$mean)))
```

```python
import numpy as np
import pandas as pd
from smooth import ADAM

y = pd.read_csv("airpassengers.csv")["y"].to_numpy(float)
m = ADAM(model="MAM", lags=[1, 12], initial="backcasting").fit(y)
values = [m.loglik, *np.ravel(m.coef), *np.ravel(m.predict(h=12).mean)]
print("\n".join(f"{v:.17g}" for v in values))
```

Every coefficient and every one of the twelve forecasts matches to all 17
printed digits. The log-likelihood does not — `-523.66762453326851` in R against
`-523.66762453327181` in Python — and §2.1 explains why.

### Measured across the model classes

Same input series, same specification, comparing the whole of each quantity
(not a summary of it). `0` means every element is bit-identical.

| Fit | `logLik` | `coef` | `fitted` | `forecast` | `nparam` / `AICc` |
|---|---|---|---|---|---|
| `adam(y, "MAM", lags=c(1,12), initial="backcasting")` | 3.3e-12 | 0 | 0 | 0 | 0 / 6.6e-12 |
| `adam(y, "MAM", lags=c(1,12), initial="optimal")` | 1.1e-12 | 0 | 0 | 0 | 0 / 2.3e-12 |
| `adam(y, "ZXZ", lags=c(1,12))` — selection | 3.3e-12 | 0 | 0 | 0 | 0 / 6.6e-12 |
| `adam(y, "NNN", orders=list(i=c(1,1), ma=c(1,1)))` | 0 | 0 | 0 | 0 | 0 / 0 |
| `es(y, "AAA", lags=c(1,12))` | 0 | 0 | 0 | 0 | 0 / 0 |
| `ces(y, seasonality="full", lags=c(1,12))` | 0 | 0 | 0 | 0 | 0 / 0 |
| `sma(y, order=12)` | 0 | — | 0 | 0 | 0 / 0 |
| `oes(yi, "MNN", occurrence="odds-ratio")` | 0 | 0 | 0 | 0 | 0 / 0 |
| `msdecompose(y, lags=12, type="multiplicative")` | — | — | 0 (`states`, `fitted`, `initial`) | — | — |
| `sm(m, model="MNN")` and the implanted location model | 0 | 0 | 0 | — | 0 / 0 |
| `sim.es(...)` / `sim_es(...)` with a supplied error vector | — | — | 0 (`data`, `states`) | — | — |

The three non-zero log-likelihoods above are all fits whose default
distribution is `dgamma`; the ARIMA, `es`, `ces` and `sma` rows default to
`dnorm` and are exact. `msdecompose` — the seed for `initial="optimal"` and for
CES — is bit-identical in its level, trend, seasonal indices, states and fitted
values.

`multicov()` is bit-identical too, for both `type="analytical"` and
`type="empirical"` and for every error type. A multiplicative-error ETS on a
log or positive distribution has no usable closed form for the off-diagonal, so
both languages return the per-horizon variances on the diagonal there — the
same thing their prediction intervals use — and the full matrix otherwise.

The analytical, semiparametric, nonparametric and empirical prediction
intervals agree to about 1e-13 (relative) as well: `test_ces.py` compares them
with R for every CES case, and on 34 CES fits over M1, M3 and Tourism the
largest relative difference was 7.5e-14. Both languages de-bias the scale by the
same rule (see [[Model-Information#degrees-of-freedom-and-de-biasing]]) and fit
the nonparametric quantiles with the same NLopt profile search. The simulated
intervals agree in distribution only, since the random draws differ (see below).

### Across 5315 competition series

`python/tests/notebooks/run_parity_sweep.R` and `run_parity_sweep.py` fit every
M1 + M3 + Tourism series in both languages and `compare_parity_sweep.py` diffs
the results.

```bash
Rscript "python/tests/notebooks/run_parity_sweep.R" parity-r.csv
python  "python/tests/notebooks/run_parity_sweep.py"          # writes parity-python.csv
python  "python/tests/notebooks/compare_parity_sweep.py" parity-r.csv parity-python.csv
```

| Method | Same model selected | Identical `logLik` | Identical `nparam` / `AICc` | Worst \|ΔlogLik\| |
|---|---|---|---|---|
| `auto.msarima` / `AutoMSARIMA` | 5315 / 5315 | 5315 / 5315 | 5315 / 5315 | 0 |
| `adam("ZXZ")` / `ADAM("ZXZ")` | 5315 / 5315 | 5253 / 5315 | 5315 / 5315 | 2.0e-10 |

All 62 series with a non-zero difference are multiplicative-error fits —
`ETS(MAN)` ×36, `ETS(MNN)` ×9, `ETS(MAM)` ×8, `ETS(MAdN)` ×4, `ETS(MAdM)` ×3,
`ETS(MAA)` ×2 — that is, 62 of the 3315 multiplicative fits (1.9 %) and none of
the 2000 additive ones. The cause is §2.1.

## 2. Where the two genuinely differ

### 2.1 `dgamma` and `dinvgauss` densities

Refitting the same model under each distribution isolates it:

```r
for (d in c("dnorm", "dlaplace", "ds", "dgnorm", "dlnorm", "dinvgauss", "dgamma")) {
    m <- adam(y, "MAM", lags = c(1, 12), initial = "backcasting", distribution = d)
    cat(sprintf("%-10s %.17g\n", d, as.numeric(logLik(m))))
}
```

```python
for d in ("dnorm", "dlaplace", "ds", "dgnorm", "dlnorm", "dinvgauss", "dgamma"):
    m = ADAM(model="MAM", lags=[1, 12], initial="backcasting", distribution=d).fit(y)
    print(f"{d:<10} {m.loglik:.17g}")
```

| distribution | R | Python | |
|---|---|---|---|
| `dnorm` | −523.27560517888162 | −523.27560517888162 | identical |
| `dlaplace` | −525.57130222823321 | −525.57130222823321 | identical |
| `ds` | −606.77090242151178 | −606.77090242151178 | identical |
| `dgnorm` | −523.95341510487071 | −523.95341510487071 | identical |
| `dlnorm` | −524.11616384759134 | −524.11616384759134 | identical |
| `dinvgauss` | −524.11768869155276 | −524.11768869155264 | 1.2e-13 |
| `dgamma` | −523.66762453326851 | −523.66762453327181 | 3.3e-12 |

The residuals and the estimated scale entering those densities are
bit-identical; only the density evaluation differs.

**`dgamma`.** R calls `stats::dgamma`, which since R 4.2.0 evaluates the
saddle-point deviance term with `ebd0` (an extended-precision split of `x/M`)
in place of Loader's classic `bd0`. Python's `greybox.dgamma` implements the
classic form. At ADAM's shapes — `shape = 1/scale ≈ 1e3…1e5` with `x/mean`
close to 1 — the two round differently:

```r
sc <- 1e-4
x  <- seq(0.90, 1.10, length.out = 201)
d  <- dgamma(x, shape = 1 / sc, scale = sc, log = TRUE)
```

```python
import greybox as gb

sc = 1e-4
x = np.linspace(0.90, 1.10, 201)
d = gb.dgamma(x, shape=1 / sc, scale=sc, log=True)
```

Against 60-digit `mpmath` arithmetic over those 201 points:

| `scale` | `shape` | points that differ | max \|R − Python\| / \|d\| | max rel. error, R | max rel. error, Python |
|---|---|---|---|---|---|
| 1e-5 | 100 000 | 186 / 201 | 1.2e-12 | 9.3e-13 | 5.2e-13 |
| 1e-4 | 10 000 | 85 / 201 | 1.1e-12 | 7.3e-12 | 6.2e-12 |
| 1e-3 | 1 000 | 87 / 201 | 2.7e-13 | 2.6e-13 | 2.6e-13 |
| 1e-2 | 100 | 153 / 201 | 7.1e-15 | 7.7e-15 | 1.2e-15 |

Python is at least as accurate at every shape tested and strictly more accurate
at three of the four, so the difference is left in place rather than reproduced.
Matching R here would mean porting `ebd0` and making Python the worse of the
two.

**`dinvgauss`.** R imports it from `statmod`; Python uses `greybox`'s own. Two
independent implementations of the same density, agreeing to ~1e-13.

### 2.2 Random draws never cross languages

R uses the Mersenne Twister; Python uses NumPy's PCG64. The same seed produces
unrelated numbers, so no `sim.*` call, `simulate()` method, `type="simulated"`
interval or bootstrap is reproducible across the boundary by seed:

```r
set.seed(42); rnorm(5)
#>  1.370958 -0.564698  0.363128  0.632863  0.404268
```

```python
np.random.default_rng(42).standard_normal(5)
#>  0.304717 -1.039984  0.750451  0.940565 -1.951035
```

What *is* shared is the machinery consuming those draws. Both sides accept a
callable in place of a distribution name, so feeding identical errors gives
identical output:

```r
library(smooth)
errors <- seq(-1.5, 1.5, length.out = 60)
feed <- function(n, ...) errors[1:n]      # must live in the global environment
s <- sim.es("ANN", obs = 60, persistence = 0.3, initial = 100,
            randomizer = "feed", dummy = 1)
cat(sprintf("%.17g\n", head(as.numeric(s$data), 4)))
```

```python
from smooth import sim_es

errors = np.linspace(-1.5, 1.5, 60)
s = sim_es(model="ANN", obs=60, persistence=0.3, initial=100,
           randomizer=lambda n, **kwargs: errors[:n])
print("\n".join(f"{v:.17g}" for v in np.ravel(s.data)[:4]))
```

Both print `98.5`, `98.100847457627111`, `97.716949152542369`,
`97.34830508474576`. R takes the randomiser **by name** and looks it up in the
global environment, so `feed` cannot be defined inside `local()` or a function
body; Python takes the callable itself.

See [[Simulation-Functions]] for the full family.

### 2.3 Finite-difference covariance

`vcov()` defaults to `type="opg"` on both sides. On the `MAM` /
`initial="optimal"` fit above:

| Quantity | Worst relative difference |
|---|---|
| `coef` | 0 |
| `vcov(type="opg")` | 1.2e-6 |
| `vcov(type="hessian")` | 9.3e-5 |
| `sqrt(abs(diag(vcov())))` — the reported S.E. | 2.9e-10 |
| `confint()` — S.E. and both bounds | 4.4e-10 |
| `pointLik()` / `point_lik()` | 9.1e-14 |

`confint()` agrees on every row, seasonal states included, across `MAM`,
`MAdM`, `MMM` and `AAA`. It reaches the same finite-difference floor as the
standard errors it is built from, because both languages truncate the
multiplicative initial-state bounds the same way — elementwise, one floor per
state.

Both covariance types are computed by the shared `src/headers/hessianCore.h`
with the same relative step `hᵢ = ε^(1/4)·max(|xᵢ|, 1)`, so what is left is the
central-difference discretisation floor, not a difference of method. Evaluating
the Fisher information at *R's* coefficients rather than each side's own
reproduces `solve(vcov(m, type = "hessian"))` to 2.7e-11.

`type="opg"` and `type="hessian"` are different estimators and agree only
asymptotically; comparing one against the other across languages will show
differences of tens of percent that mean nothing.

### 2.4 The general occurrence model with additive sides

The occurrence models with regressors agree with R on the likelihood, the
fitted values, the coefficients and the forecasts for the odds ratio, the
inverse odds ratio, the direct and the general occurrence
(`tests/test_om_r_comparison.py`). The general model with two additive sides
is the one case where the parameters may differ. Its sides enter the
probability only through the difference of their fitted values (A − B), so
their levels and regressor terms matter only as differences, and that
difference is updated by the sum αA + αB times the error. The fit is the same
along that ridge of parameters. Both languages start from the coefficients of
greybox's `alm()` / `ALM`, which can differ in the last bits (about 4e-15),
and that is enough for them to settle on different points of the ridge: with
ETS(A,N,N) on both sides they can end with the two smoothing parameters
swapped, depending on the greybox build.
The fit, the fitted values of the sides and the forecasts, all computed from
the joint recursion of the two sides, are the same. The parity test checks
the sum of the smoothing parameters for this model and every other quantity
as for the rest.

On the series of `test_the_regressors_of_the_probability_agree` (300
observations, the probability depending on one of three regressors, 280 in
sample), with R `smooth` 4.6.0.41001 (greybox 2.0.10, R 4.6.1) and Python
`smooth` 1.2.0 (CPython 3.14.4) with greybox 1.0.9 and with greybox 1.0.10,
all built from the same commit:

| Quantity | R | Python, greybox 1.0.9 | Python, greybox 1.0.10 |
|---|---|---|---|
| `logLik` | -123.509210 | -123.509210 | -123.509210 |
| `fitted`, largest absolute difference | — | 1.2e-14 | 2.2e-14 |
| α of sides A / B | 0.0012 / 0.0002 | 0.0012 / 0.0002 | 0.0002 / 0.0012 |
| Coefficients of the regressors | — | equal to 8 decimals | equal to 5 decimals |
| 20-step forecast, largest absolute difference | — | 5.9e-15 | 1.7e-14 |

```python
import numpy as np
from tests._r_bridge import r_dict
from tests.test_om_r_comparison import _XREG_DATA
from smooth import OM

r = r_dict(f"{{ {_XREG_DATA} m <- om(d[1:280,], 'ANN', occurrence='general');"
           " list(d=as.list(d), logLik=as.numeric(logLik(m)),"
           " coef=as.numeric(coef(m)), fitted=as.numeric(fitted(m)),"
           " forecast=as.numeric(forecast(m, h=20, newdata=d[281:300,])$mean)) }")
d = r["d"]
y = np.asarray(d["o"], dtype=float)
X = np.column_stack([d[n] for n in ("a", "n1", "n2")])
fit = OM(model="ANN", occurrence="general").fit(y[:280], X[:280])
forecast = np.asarray(fit.predict(h=20, X=X[280:]).mean, dtype=float)
print(r["logLik"], fit.loglik)
print(fit.coef_names)
print(np.asarray(r["coef"]), np.asarray(fit.coef))
print(np.max(np.abs(np.asarray(fit.fitted) - r["fitted"])))
print(np.max(np.abs(forecast - r["forecast"])))
```

Run it from `python/` with the `r_parity` prerequisites installed. Without
regressors, and on six other simulated series with three regressors (120
observations), the two languages reach the same coefficients as well.

### 2.5 The build: BLAS, Armadillo, the compiler and the platform

The bits are the same only when the two languages compute with the same
libraries and the same floating-point operations. Three things decide that,
outside the code of either package:

- **BLAS and LAPACK.** A matrix product sums in the order its BLAS chooses.
  R uses its reference BLAS/LAPACK by default; OpenBLAS sums in other orders,
  which depend on its version and on the CPU, and reference BLAS 3.10 rewrote
  `dnrm2` and others. The Linux and Windows wheels therefore link netlib's
  BLAS/LAPACK 3.12.1, the version R bundles, rather than OpenBLAS or the 3.8
  of the manylinux image. With OpenBLAS (or BLAS 3.9) in either language, CES
  on AirPassengers stops at another point (log-likelihood -566.816 instead of
  -566.750), and R gives exactly what Python gives when R itself is linked to
  the same library.
- **Armadillo.** R compiles the shared C++ against the Armadillo of
  RcppArmadillo, Python against the copy its build fetches; the Python build
  is pinned to the same version (15.6.2).
- **Fused multiply-adds.** A compiler that targets FMA (gcc on x86-64-v3, as
  the default of Ubuntu 26.04; clang on Apple Silicon) turns `a*b+c` into one
  rounding wherever its optimiser sees it, so R's `-O2` build and Python's
  `-O3` build of the same C++ round differently. Both packages turn this off
  with the pragmas of `src/headers/fpContract.h`, included first in every
  translation unit. Built for x86-64-v3, 22 of the 37 parity tests of CES and
  TBATS differed without them and none with them.

With the three aligned, Linux is where parity is checked: the CI runs the
parity suite (section 3) against R on the same machine, on Ubuntu 24.04 (gcc 13,
glibc 2.39). On Ubuntu 26.04 (gcc 15), with the same BLAS, Armadillo and
packages, 38 CES cases still differ in their last bits (e.g. a log-likelihood
-167.1941 against -167.1910 where the fit stops on its budget); the cause is in
that toolchain and is not chased. The other platforms are not chased bit for
bit either, and these differences remain there:

- **Windows.** R's `sum()` and `mean()` accumulate in an 80-bit `long double`;
  NumPy on Windows has none, so Python's R-style accumulators (`_sum_r`,
  `_mean_r`) round to double at each step. Simulating that on Linux fails 117
  of the 941 parity tests, on master as on the current branch, nearly all of
  them CES (a BIC moves by 0.006 where a fit stops on its budget). R is also
  built with gcc and mingw, the Python extensions with MSVC.
- **macOS.** The wheels link OpenBLAS, as a reference BLAS built for the
  runner's macOS cannot ship in a wheel for older versions, while R uses its
  own `libRblas`. Neither language has a long double on Apple Silicon.
- **Any platform.** An R linked to OpenBLAS, MKL or Accelerate, or built with
  other flags, gives other last bits than CRAN's R, as it does against itself.

The differences are in the last bits; they become visible only where a fit
stops on its evaluation budget rather than at a converged optimum (CES with
the default settings is the usual case), and there a last bit can move the
stopping point.

## 3. The parity test suite

The cross-language tests live beside the ordinary ones and carry the `r_parity`
/ `r_comparison` markers, which `pyproject.toml` deselects by default. They call
R through `pkgload::load_all()` on the checkout, so they always compare against
the working tree rather than an installed copy.

```bash
cd python
pytest tests/ -m "r_parity or r_comparison"
```

The Python CI runs them on Linux in its `r-parity` job, against R on the same
runner, with both languages on the reference BLAS/LAPACK (section 2.5). The
wheel builds have no R and skip them.

On the working trees of R `smooth` 4.6.0.41001 (greybox 2.0.10, R 4.6.1) and
Python `smooth` 1.0.9 (greybox 1.0.9, CPython 3.14.4): **782 passed, no
expected failures**, in about 27 minutes single-threaded
(`OMP_NUM_THREADS=1`).

Tolerances the suite enforces:

| Quantity | rtol | atol |
|---|---|---|
| Coefficients, `logLik`, loss, `fitted`, `residuals` | machine precision | — |
| OM / OMG / backcasting-ADAM `vcov`, S.E., confidence bounds | 1e-4 | 1e-6 |
| ADAM `optimal` / `two-stage` `vcov` and S.E. at the same `B` | 1e-3 | 1e-6 |
| ADAM `optimal` / `two-stage` confidence bounds, each side fitting | 2e-2 | 1e-2 |
| `multicov(type="analytical")` and `multicov(type="empirical")` | 1e-10 | 1e-12 |
| `sim_*` and `OMG.simulate` via a supplied error vector | — | 1e-9 … 1e-10 |
| `coefbootstrap` | structural only (stochastic) | — |

## 4. Reading a difference

Both languages run the same optimiser on the same loss from the same
initialisation, so a materially different optimum cannot be an optimiser
artefact. When a gap appears, either the initialisation differs (seed, `B0`,
bounds, profile tables) or the two are not fitting the same model (state
structure, lags, matrices).

Evaluating the likelihood in both languages at *identical* parameter values
settles which: equal there means the seed differs, unequal means the models
differ, and the next step is to print `lagsModelAll`, the persistence vector and
the component counts side by side.

## References

- Svetunkov, I. (2023). *Forecasting and Analytics with the Augmented Dynamic Adaptive Model (ADAM)*. Chapman and Hall/CRC. https://openforecast.org/adam/
- Loader, C. (2000). *Fast and Accurate Computation of Binomial Probabilities*. The saddle-point algorithm behind R's `dbinom`, `dpois` and `dgamma`.
- R Core Team. *R News* for 4.2.0 — the release that replaced `bd0` with `ebd0` in `nmath`.
