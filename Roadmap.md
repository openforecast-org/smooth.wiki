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

For the runtime-numerical comparison between R and Python on already-implemented functionality, see [[R-Python-differences]].

## Functions not yet in Python

| Function | R name | Python | Status | Notes |
|---|---|---|---|---|
| Generalised Univariate Model | `gum()`, `auto.gum()` | — | Planned | Whole function. See [[GUM]]. |
| State Space ARIMA | `ssarima()`, `auto.ssarima()` | — | Planned | Whole function. See [[SSARIMA]]. The Python port focuses on `MSARIMA` first because it is faster and more general; pure SSARIMA may follow. |

## Not implemented in either language

Planned work that is missing on both sides, so it does not belong in the
per-function tables.

| Item | R | Python | Status | Notes |
|---|---|---|---|---|
| Analytical multi-step estimators — `aMSEh`, `aTMSE`, `aGTMSE`, `aMSCE`, `aGPL` | Accepted, not computed | Rejected | Planned (both) | Closed-form counterparts of the simulated multi-step losses `MSEh` / `TMSE` / `GTMSE` / `MSCE` / `GPL`: the multi-step error covariance would come from the state-space matrices instead of the `ferrors()` error matrix, which removes the `T − h` sample loss and the simulation cost. R currently accepts the five names and its cost function returns a constant `0` for them, so a fit under one of them is meaningless; Python raises. See [[Loss-Functions]]. |

## Simulation functions

The standalone `sim_*` family **is implemented in Python** (`sim_es`, `sim_ssarima`, `sim_ces`, `sim_sma`, `sim_oes`, plus `SimulateResult`). The `.simulate()` method on fitted models is implemented for `ADAM`, `OM`, and `OMG`. The remaining gap is `sim_gum` — present in Python but only useful once `GUM` itself is ported.

| Function | R name | Python name | Status | Notes |
|---|---|---|---|---|
| ETS simulation | `sim.es()` | `sim_es()` | Implemented | — |
| ARIMA simulation | `sim.ssarima()` | `sim_ssarima()` | Implemented | Works without an `SSARIMA` class — direct data generator. |
| CES simulation | `sim.ces()` | `sim_ces()` | Implemented | — |
| SMA simulation | `sim.sma()` | `sim_sma()` | Implemented | — |
| Occurrence simulation | `sim.oes()` | `sim_oes()` | Implemented | — |
| GUM simulation | `sim.gum()` | `sim_gum()` | Implemented (standalone) | The data generator works; full `GUM` model not ported. |
| `.simulate()` method on fitted model | `simulate(model)` | `model.simulate(...)` | Implemented | Available on `ADAM`, `OM`, `OMG`. |

See [[Simulation-Functions]] for the R-side documentation and notes on how the Python `sim_*` functions mirror it.

## Methods missing in Python

Extractor methods that exist on R model objects, and where the Python `ADAM` / `ES` / `CES` / etc. equivalents stand.

| Method | R | Status | Notes |
|---|---|---|---|
| `pointLik()` | Yes | Yes | `model.point_lik()`, on `ADAM`, `ES`, `MSARIMA`, `SMA`, `OM`, `OMG`. Not on `CES`. See [[Likelihood-and-Information-Criteria]]. |
| `pAIC()` / `pBIC()` | Yes | Planned | Point information criteria. |
| `accuracy()` | Yes | Planned | Forecast accuracy measures. |
| `pls()` | Yes | Planned | Prediction-likelihood score. |
| `extractScale()` | Yes | Yes | `model.extract_scale()`. See [[Scale-Model]] and [[Model-Information]]. |
| `extractSigma()` | Yes | Yes | `model.extract_sigma()`. See [[Model-Information]]. |
| `implant()` | Yes | Not needed | Python assigns instead: `location.scale_model = scale`. See [[Scale-Model]]. |
| `xtable()` | Yes | Not planned | LaTeX table output; R-only. |

## Parameter coverage

These accept fewer options in Python than in R.

| Surface | R | Python | Status |
|---|---|---|---|
| Reusing a previously fitted model as `model=` | Yes | Not supported | Not planned |
| `regressors="integrate"` (GUM-only option) | Yes | — | Implemented only once `GUM` is ported. |
| `orders` for `SSARIMA`, `GUM` | Yes | — | Implemented only once those functions are ported. |

External regressors (`X=`, `regressors=`) **are** supported in Python on `ADAM`, `ES`, `CES`, `MSARIMA`, and `OM` / `OMG`. Earlier revisions of this page mistakenly listed them as Roadmap items.

## How to read this list

A page in this wiki should describe what **is** implemented. If you find a `TBA` row in a function or parameter table, treat it as a documentation bug and move it here. The intent is that LLMs (and humans) reading a reference page never have to filter out empty cells to learn what a function actually does.

## See also

- [[Home]]
- [[R-Python-differences]] — numerical-parity status between the two implementations
- [[Glossary]] — terminology used across the wiki
