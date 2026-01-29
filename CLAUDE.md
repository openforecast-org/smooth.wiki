# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is the **GitHub Wiki repository** for the `smooth` package — a time series forecasting library available for both R (CRAN) and Python (PyPI). The wiki contains documentation pages in Markdown format.

The main source code repository is at: https://github.com/config-i1/smooth

## Wiki Structure

- `Home.md` - Wiki home page with navigation
- `ADAM.md` - Main ADAM function documentation
- `ES.md` - Exponential Smoothing documentation
- `CES.md` - Complex Exponential Smoothing documentation
- `SSARIMA.md` - State Space ARIMA documentation
- `MSARIMA.md` - Multiple Seasonal ARIMA documentation
- `GUM.md` - Generalised Univariate Model documentation
- `SMA.md` - Simple Moving Average documentation
- `OES.md` - Occurrence ETS documentation
- `Resources.md` - Academic references and publications
- `README.md` - Package overview with full function list

## Key Package Information

The `smooth` package implements Single Source of Error (SSOE) state space models. The primary function is **ADAM** (Augmented Dynamic Adaptive Model) which unifies ETS, ARIMA, and regression frameworks. Other functions (`ES`, `CES`, `SSARIMA`, `MSARIMA`, `GUM`, `SMA`, `OES`) are wrappers or specialized implementations.

**Python implementation** (in `~/Python/Libraries/smooth/python/src/smooth/`):
- ADAM and ES classes are fully implemented
- Other functions available via ADAM parameters (e.g., ARIMA via `ar_order`, `i_order`, `ma_order`)

**R implementation** (in `~/Python/Libraries/smooth/R/`):
- Full implementation of all functions

Primary reference: Svetunkov, I. (2023). *Forecasting and Analytics with the Augmented Dynamic Adaptive Model (ADAM)*. Chapman and Hall/CRC. Online: https://openforecast.org/adam/
