## Class: `WLSModel`

The `OLSModel` class implements **Feasible Weighted Least Squares Regression**. It provides methods for model fitting, diagnostics and prediction. Inference tools are not implemented

### Constructor: `__init__(X, y, add_intercept=True)`

#### Input:
- `X` (`numpy.ndarray`): The design matrix of shape `(n, p)`, where `n` is the number of observations and `p` is the number of predictors (excluding the intercept).
- `y` (`numpy.ndarray`): The target variable, with shape `(n,)`, representing the dependent variable.
- `add_intercept` (bool, default=True): If `True`, an intercept column of 1s is added to `X`.

#### Output:
- Initializes the WLS model with the data and coefficients set to `None`.

#### Description:
- The constructor prepares the data for regression by optionally adding an intercept term (a column of 1s to `X`).
- Initializes key attributes such as `beta_hat`, `residuals`, and `y_hat` to `None` until the model is fitted.

---

### Method: `fit()`

#### Input:
- None.

#### Output:
- None (fits the model in place).

#### Description:
- Fits the WLS model to the data by computing the coefficients (`beta_hat`) using the following algorithm:
1. Perform regular OLS regression of \mathbf{y} against \mathbf{X}.
2. Regress squared residuals $\hat{e}_i^2$ on $\mathbf{X}$
3. Compute prediction $\hat{m}_{\sigma^2}(\mathbf{x}_i)$ of $\hat{e}_i^2$ from $\mathbf{X}$ (using model fitted in step 2)
4. Compute WLS estimator with $\hat{\beta}_{wls} = (X^\top WX)^{-1}X^\top Wy$, with weights $w_i = 1/{\hat{m}_{\sigma^2}(\mathbf{x}_i)}$
- Computes residuals $\hat{\mathbf{e}} = \mathbf{y} - \hat{\mathbf{y}}$
- The model is then marked as fitted (`fitted = True`).

#### Example:
```
X = np.random.rand(100, 2)  
y = 3 + 2 * X[:, 0] + 4 * X[:, 1] + np.random.randn(100) * 0.5
wls = WLSModel(X, y)
wls.fit()
```
---

### Method: `predict(X_new, add_intercept=True)`

#### Input:
- `X_new` (ndarray): New data points for which predictions are made, with shape `(n_new, p)`.
- `add_intercept` (bool, default=True): If `True`, an intercept column of 1s is added to `X_new`.

#### Output:
- `predictions` (ndarray): Predicted values for the new data, shape `(n_new,)`.

#### Description:
- Computes the predicted values $\hat{y} = X_{\text{new}} \hat{\beta}$, where $\hat{\beta}$ is the fitted coefficient vector.
- This method requires that the model has been fitted using `fit()`.

#### Example:
```
# Predicting for new data points
X_new = np.array([[0.5, 0.5], [0.2, 0.8]])
predictions = ols.predict(X_new)
```

---

### Method: `standardized_residuals()`

#### Input:
- None.

#### Output:
- `standardized_residuals` (ndarray): The standardized residuals for each observation, shape `(n,)`.

#### Description:
- Computes the standardized residuals:
 
  $e_i^* = \frac{e_i}{\hat{\sigma} \sqrt{1 - h_i}}$
  where $e_i$ is the residual and $h_i$ is the leverage for the $i$-th observation.

#### Example:
```
standardized_residuals = ols.standardized_residuals()
```

---

### Method: `hat_matrix()`

#### Input:
- None.

#### Output:
- `H` (ndarray): The **Hat matrix**, with shape `(n, n)`.

#### Description:
- Computes the Hat matrix $\mathbf{H} = \mathbf{X} (\mathbf{X}^T \mathbf{X})^{-1} \mathbf{X}^T$, which projects the observed values onto the fitted values.
- Used to assess leverage and influence of each data point.

#### Example:
```
H = ols.hat_matrix()
```

---

### Method: `leverages()`

#### Input:
- None.

#### Output:
- `leverages` (ndarray): The leverage values for each observation, shape `(n,)`.

#### Description:
- Returns the diagonal elements of the Hat matrix, which measure the influence of each observation on the fitted model.
- High leverage points have a larger impact on the regression fit.

#### Example:
```
leverages = ols.leverages()
```

---

### Method: `summary()`

#### Input:
- None.

#### Output:
- Summary table of the OLS model.

#### Description:
- Prints a summary of the OLS model, including the estimated coefficients and associated t-statistics, p-values, confidence intervals, and significance for each predictor.
- The summary uses a significance level of 0.05 for the T-tests, with the hypothesized value $b_j$ = 0.
- The outputted confidence intervals have a coverage level of 95%.

#### Example output:
```
COEFFICIENT SUMMARY TABLE (Significance level 0.05)
Variable       Estimated Coefficient    T statistic    P-value   Significant  Lower Bound  Upper Bound  Coverage Level
Intercept      3.12061                  26.96324       0.00000   True         2.89090        3.35031      95.0
x0             1.95073                  13.29152       0.00000   True         1.65944        2.24202      95.0
x1             3.92736                  25.48338       0.00000   True         3.62149        4.23324      95.0
```