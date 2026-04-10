# Residuals, Forecast Errors, and Outliers

This page documents methods for extracting residuals, analysing forecast errors, and handling outliers in smooth models.

> **Note**: In Python, only `residuals` is currently available. Other methods (rstandard, rstudent, rmultistep, multicov, outlierdummy) are not yet implemented.


## Residuals

### residuals()

Extracts residuals from the fitted model.

#### R Usage

```r
model <- adam(AirPassengers, "MMM", lags=12, h=12, holdout=TRUE)

# Get residuals
res <- residuals(model)

# Plot residuals
plot(res)
```

#### Python Usage

```python
from smooth import ADAM

model = ADAM(model="MMM", lags=12)
model.fit(y)

# Get residuals
res = model.residuals
```

#### Residual Types

For **additive error** models (E = "A"):
```
e_t = y_t - ŷ_t
```

For **multiplicative error** models (E = "M"):
```
e_t = (y_t - ŷ_t) / ŷ_t
```

This extracts the specific value aligning with the model.

#### Output

**R**: Returns a time series object with residuals for each in-sample observation.

**Python**: Returns an NDArray with residuals for each in-sample observation.

### rstandard()

Returns standardised residuals (residuals divided by their estimated standard deviation).

> **Python**: Not yet implemented.

#### R Usage

```r
model <- adam(AirPassengers, "MMM", lags=12)

# Standardised residuals
stdres <- rstandard(model)

# Check the distribution
hist(stdres, freq=FALSE)
curve(dnorm(x), add=TRUE, col="red")
```

#### Output

Returns residuals scaled so that:
- Mean = 0
- Standard deviation = 1

### rstudent()

Returns studentised (leave-one-out) residuals. Each residual is standardised using the standard deviation estimated without that observation.

> **Python**: Not yet implemented.

#### R Usage

```r
model <- adam(AirPassengers, "AAN")

# Studentised residuals
studres <- rstudent(model)
```

#### Note

Studentised residuals are more appropriate for outlier detection in small samples.


## Multi-step Forecast Errors

> **Python**: The functions in this section (`rmultistep`, `multicov`) are not yet implemented.

### rmultistep()

Extracts 1 to h steps ahead forecast errors from the model. Useful for analysing how forecast uncertainty changes with horizon. Typically, the variance of forecast errors increases with the increase of the horizon.

#### R Usage

```r
model <- adam(AirPassengers, "MMM", lags=12, h=12, holdout=TRUE)

# Get multi-step errors (requires holdout)
mserrors <- rmultistep(model)

# Matrix: rows = time, columns = horizons 1 to h
dim(mserrors)

# Plot errors per horizon
boxplot(mserrors, type="b", xlab="Horizon", ylab="Errors")
```

#### Output

Returns a matrix with:
- Rows: In-sample observations
- Columns: Forecast horizons (1, 2, ..., h)

Each cell contains the h-step ahead forecast error made at that time point.

### multicov()

Computes the covariance matrix of 1 to h steps ahead forecast errors.

#### R Usage

```r
model <- adam(AirPassengers, "MMM", lags=12, h=12, holdout=TRUE)

# Covariance matrix of forecast errors
fcov <- multicov(model, h=12)

# Methods: "analytical", "empirical", "simulated"
fcov_emp <- multicov(model, h=12, type="empirical")
fcov_sim <- multicov(model, h=12, type="simulated", nsim=1000)
```

#### Parameters

| Parameter | Type (R) | Type (Python) | Default | Description |
|-----------|----------|---------------|---------|-------------|
| `object` | adam | TBA | - | Fitted model |
| `h` | integer | TBA | 10 | Maximum forecast horizon |
| `type` | character | TBA | "analytical" | Computation method |
| `nsim` | integer | TBA | 1000 | Simulations (for type="simulated") |

#### Output

Returns an h × h covariance matrix where element (i,j) is the covariance between i-step and j-step ahead forecast errors.

#### Use Cases

```r
# Use for optimal combination of forecasts
fcov <- multicov(model, h=12)

# Diagonal = variances at each horizon
sqrt(diag(fcov))

# Check correlation structure
cov2cor(fcov)
```

## Outliers and Special Handling

> **Python**: `outlierdummy` and outlier-based `auto.adam` functionality are not yet implemented in Python.

### outlierdummy()

Creates a matrix of dummy variables based on detected outliers in the residuals. This method is defined in the `greybox` package.

#### R Usage

```r
model <- adam(AirPassengers, "MMM", lags=12)

# Detect outliers at 99% level
outliers <- outlierdummy(model, level=0.99)

# View detected outliers
outliers$id       # Indices of outliers
outliers$outliers # Dummy matrix
```

#### Parameters

| Parameter | Type (R) | Type (Python) | Default | Description |
|-----------|----------|---------------|---------|-------------|
| `object` | adam | TBA | - | Fitted model |
| `level` | numeric | TBA | 0.99 | Confidence level for detection |

#### Output

Returns a list containing:

| Element | Description |
|---------|-------------|
| `id` | Indices of detected outliers |
| `outliers` | Matrix of dummy variables (one column per outlier) |

### Handling Outliers in auto.adam()

[[auto.adam]] provides automatic outlier handling via the `outliers` parameter that calls for the `outlierdummy()` method. [[ADAM]] also has this parameter, but calls for the `auto.adam()` to handle this.

#### R Usage

```r
# Detect and use all outliers as dummies
model <- auto.adam(AirPassengers, "ZZZ",
                   outliers="use",
                   level=0.99,
                   h=12, holdout=TRUE)

# Detect outliers, create leads/lags, select significant ones
model <- auto.adam(AirPassengers, "ZZZ",
                   outliers="select",
                   level=0.99,
                   h=12, holdout=TRUE)
```

### Manual Outlier Handling

```r
# Step 1: Fit initial model
model1 <- adam(y, "ZZZ", lags=12)

# Step 2: Detect outliers
outliers <- outlierdummy(model1, level=0.99)

# Step 3: If outliers found, refit with dummies
# This is what outliers="use" does in auto.adam().
if(length(outliers$id) > 0) {
  # Create data with outlier dummies
  newdata <- cbind(y, outliers$outliers)

  # Refit model
  model2 <- adam(newdata, "ZZZ", lags=12)
}
```


## See Also

- [[ADAM]] - Main ADAM function
- [[auto.adam]] - Automatic model selection with outlier handling
- [[Visualisation-and-Output]] - Residual plots
- [[Likelihood-and-Information-Criteria]] - Model comparison after outlier treatment
