<!--
---
title: Roadmap
slug: Roadmap
summary: Items that exist in R smooth but are not yet available in the Python port, plus the few that are planned for both languages. Tracked here so the reference pages stay focused on what is implemented.
status: stable
applies_to: [python]
related: [Home, R-Python-differences]
---
-->

# Roadmap

This page tracks functionality that exists in the R `smooth` package but is **not yet implemented in the Python port**, methods that are partially implemented, and the handful of items still to be built in **both** languages. It exists so the per-function reference pages can stay focused on what currently works rather than carrying `TBA` markers throughout.

Status legend:

| Marker | Meaning |
|---|---|
| Planned | On the implementation roadmap. |
| Partial | Exists in Python but missing features compared to R. |
| Not planned | No plan to port. |
| Not needed | Python covers the use case another way. |
| Undecided | R-only; no decision on a port is recorded. |

For the runtime-numerical comparison between R and Python on already-implemented functionality, see [[R-Python-differences]].

## Functions not yet in Python

| Function | R name | Python | Status | Notes |
|---|---|---|---|---|
| Generalised Univariate Model | `gum()`, `auto.gum()` | — | Planned | Whole function. See [[GUM]]. Python already has the `sim_gum()` data generator. |
| State Space ARIMA | `ssarima()`, `auto.ssarima()` | — | Planned | Whole function. See [[SSARIMA]]. The Python port focuses on `MSARIMA` first because it is faster and more general; pure SSARIMA may follow. |
| Sparse ARMA | `sparma()` | — | Undecided | Whole function. |
| Combination of smooth models | `smoothCombine()` | — | Undecided | Whole function. |
| Centred moving average | `cma()` | — | Undecided | Whole function. |
| ETS-only occurrence wrappers | `oes()`, `oesg()` | — | Not needed | `OM` / `OMG` with an ETS `model` do the same job. See [[OES]]. |

## Not implemented in either language

Planned work that is missing on both sides, so it does not belong in the
per-function tables.

| Item | R | Python | Status | Notes |
|---|---|---|---|---|
| Analytical multi-step estimators — `aMSEh`, `aTMSE`, `aGTMSE`, `aMSCE`, `aGPL` | Accepted, not computed | Rejected | Planned (both) | Closed-form counterparts of the simulated multi-step losses `MSEh` / `TMSE` / `GTMSE` / `MSCE` / `GPL`: the multi-step error covariance would come from the state-space matrices instead of the `ferrors()` error matrix, which removes the `T − h` sample loss and the simulation cost. R currently accepts the five names and its cost function returns a constant `0` for them, so a fit under one of them is meaningless; Python raises. See [[Loss-Functions]]. |

## Methods missing in Python

Extractor methods that exist on R model objects and have no Python counterpart.

| Method | R | Status | Notes |
|---|---|---|---|
| `pAIC()` / `pBIC()` | Yes (greybox, via `pointLik`) | Planned | Point information criteria. `point_lik()` itself exists on every Python model. |
| `accuracy()` | Yes | Partial | Python has no method. `ADAM`, `ES`, `MSARIMA`, `SMA`, `OM` and `OMG` store the holdout measures in the `.accuracy` attribute when `holdout=True`; `CES` and `TBATS` leave it unset, where R's `ces()` and `tbats()` compute it. |
| `pls()` | Yes | Planned | Prediction-likelihood score. |
| `sm()` on a CES model | Yes | Partial | `.sm()` exists on `ADAM` and its wrappers, and on `TBATS`, but not on `CES`. See [[Scale-Model]]. |
| `implant()` | Yes | Not needed | Python assigns instead: `location.scale_model = scale`. See [[Scale-Model]]. |
| `xtable()` | Yes | Not planned | LaTeX table output; R-only. |

## Parameter coverage

These accept fewer options in Python than in R.

| Surface | R | Python | Status |
|---|---|---|---|
| Reusing a previously fitted model as `model=` | Yes | Not supported: a non-string `model` is replaced by `"ZZZ"` | Not planned |
| `regressors="integrate"` (GUM-only option) | Yes | — | Implemented only once `GUM` is ported. |
| `orders` for `SSARIMA`, `GUM` | Yes | — | Implemented only once those functions are ported. |
| ETS formulation per sub-model of the general occurrence model (`etsA`, `etsB` in `omg()`) | Yes | One `ets` for both sub-models of `OMG` | Partial |
| `formula` and `parallel` in automatic occurrence selection (`auto.om()`) | Yes | `AutoOM` has neither | Partial |
| `formula` of `om()` / `omg()` | Yes | `OM(formula=...)` and `OMG(formula_a=..., formula_b=...)` are accepted but do not choose the columns: every column of `X` is a regressor | Partial |
| `xreg` in `oes()` / `oesg()` | Yes | — | Not needed: `OM.fit(y, X=...)` |

## How to read this list

A page in this wiki should describe what **is** implemented. If you find a `TBA` row in a function or parameter table, treat it as a documentation bug and move it here. The intent is that LLMs (and humans) reading a reference page never have to filter out empty cells to learn what a function actually does.

## See also

- [[Home]]
- [[R-Python-differences]] — numerical-parity status between the two implementations
- [[Glossary]] — terminology used across the wiki
