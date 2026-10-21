<!--
---
title: Installation
slug: Installation
summary: How to install smooth from CRAN (R) and PyPI (Python), and how to build from source.
status: stable
applies_to: [r, python]
related: [Home, R-Python-differences]
---
-->
# Installation

## R

### Installing from CRAN (Stable)

```r
install.packages("smooth")
```

### Installing from GitHub (Development)

```r
if (!require("remotes")) install.packages("remotes")
remotes::install_github("openforecast-org/smooth")
```

### Dependencies

**Depends:**
- R >= 3.0.2
- greybox >= 2.0.9

**Imports:**
- Rcpp >= 0.12.3, generics >= 0.1.2, nloptr, zoo, statmod, MASS, xtable, stats, graphics, grDevices, methods, utils

**LinkingTo:**
- Rcpp, RcppArmadillo >= 0.8.100.0.0

**Suggests** (optional): doMC / doParallel (parallel `auto.adam()` and `coefbootstrap()`), legion, numDeriv, testthat, knitr, rmarkdown, among others listed in `DESCRIPTION`.

### System Requirements

**Linux:** No special requirements; BLAS/LAPACK typically pre-installed.

**macOS:** gfortran is required. Install via:

```bash
# Using Homebrew
brew install gcc

# Or download from CRAN
# https://mac.r-project.org/tools/
```

See [thecoatlessprofessor.com](http://www.thecoatlessprofessor.com/programming/rcpp-rcpparmadillo-and-os-x-mavericks-lgfortran-and-lquadmath-error/) for detailed macOS instructions.

**Windows:** Standard R build tools (Rtools) should be sufficient.

### Troubleshooting

#### Functions Stop Working After Upgrade

Sometimes after upgrading smooth, C++ functions are cached incorrectly. Solutions:

1. Restart R session
2. If that doesn't work:
   ```r
   remove.packages("smooth")
   # Delete the "smooth" folder from R packages directory
   # Restart R
   install.packages("smooth")
   ```

#### macOS Compilation Errors

If you see errors about `-lgfortran` or `-lquadmath`:

1. Install gfortran from [CRAN tools](https://mac.r-project.org/tools/) or via Homebrew
2. Ensure gfortran is in your PATH
3. Restart R and retry installation

### Verifying Installation

```r
library(smooth)
packageVersion("smooth")

# Test basic functionality
data <- rnorm(100)
model <- adam(data, model="ANN")
print(model)
```

## Python

### Installing from PyPI (Stable)

```bash
pip install smooth
```

### Installing from Source (Development)

> **Important**: This package includes C++ extensions that require compilation. You must have a C++ compiler, CMake, and Armadillo installed before running pip install. See [System Requirements](#system-requirements-python) below.

```bash
pip install "git+https://github.com/openforecast-org/smooth.git@master#subdirectory=python"
```

### Dependencies

**Python Version:**
- Python >= 3.11

**Runtime Dependencies:**
- numpy >= 1.14
- pandas >= 2.0
- scipy >= 1.11.0, < 1.19.0
- nlopt
- statsmodels
- greybox >= 1.0.8
- matplotlib
- pybind11 >= 2.6.0

**Optional extras:** `pip install "smooth[parallel]"` adds `joblib` (parallel `coefbootstrap()`).

**Build Dependencies:**
- cmake >= 3.25
- scikit-build-core >= 0.3.3
- ninja >= 1.5.0

**C++ Compiler:**
- Linux: g++ (usually pre-installed, or `sudo apt install g++`)
- macOS: Xcode Command Line Tools (`xcode-select --install`)
- Windows: Visual Studio Build Tools with C++ workload

<a id="system-requirements-python"></a>
### System Requirements

**Linux (Debian/Ubuntu):**

```bash
sudo apt update
sudo apt install libblas-dev liblapack-dev libarmadillo-dev cmake ninja-build
```

**Linux (Fedora/RHEL):**

```bash
sudo dnf install blas-devel lapack-devel armadillo-devel cmake ninja-build
```

**macOS:**

```bash
brew install armadillo cmake ninja
```

**Windows:** Install Visual Studio Build Tools with C++ workload.

### Troubleshooting

#### Missing nlopt

If you get import errors about nlopt:

```bash
pip install nlopt
```

On some systems, you may need the system nlopt library:

```bash
# Debian/Ubuntu
sudo apt install libnlopt-dev

# macOS
brew install nlopt
```

#### Armadillo Not Found

If compilation fails with Armadillo errors:

1. Install Armadillo development headers (see System Requirements)
2. Ensure CMake can find Armadillo:
   ```bash
   pkg-config --cflags --libs armadillo
   ```

### Verifying Installation

```python
import smooth
print(smooth.__version__)

# Test basic functionality
import numpy as np
from smooth import ADAM

data = np.random.randn(100)
model = ADAM(model="ANN")
model.fit(data)
print(model.summary())
```
