# OLSModel Class Documentation

## Class: `OLSModel`

The `OLSModel` class implements **Ordinary Least Squares (OLS) regression**. It provides methods to fit the model, predict new values, compute diagnostics, and calculate key metrics such as residuals, leverage values, and confidence intervals.

### Constructor: `__init__(X, y, intercept=True)`

#### Input:
- `X` (ndarray): The design matrix of shape `(n, p)`, where `n` is the number of observations and `p` is the number of predictors (excluding the intercept).
- `y` (ndarray): The target variable, with shape `(n,)`, representing the dependent variable.
- `intercept` (bool, default=True): If `True`, an intercept column of 1s is added to `X`.

#### Output:
- Initializes the OLS model with the data and coefficients set to `None`.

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
- Fits the OLS model to the data by computing the coefficients (`beta_hat`) using the formula:
  $\hat{\beta} = (\mathbf{X}^T \mathbf{X})^{-1} \mathbf{X}^T \mathbf{y}$
- Computes residuals $\mathbf{e} = \mathbf{y} - \hat{\mathbf{y}}$ and the residual sum of squares ( $\hat{\sigma}^2$).
- The model is then marked as fitted (`fitted = True`).

---

### Method: `predict(X_new)`

#### Input:
- `X_new` (ndarray): New data points for which predictions are made, with shape `(n_new, p)`.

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
- None.

#### Description:
- Prints a summary of the OLS model, including the estimated coefficients and associated t-statistics, p-values, confidence intervals, and significance for each predictor.
- The summary uses a significance level of 0.05 for the T-tests, with the hypothesized value $b_j$ = 0.
- The outputted confidence intervals have a coverage level of 95%.

---

# OLS_Inference Class Documentation

## Class: `OLS_Inference`

The `OLS_Inference` class provides statistical inference methods for an OLS regression model, including confidence intervals for coefficients, t-tests, F-tests, and prediction intervals.

### Constructor: `__init__(ols)`

#### Input:
- `ols` (OLSModel): An instance of the `OLSModel` class that has been fitted.

#### Output:
- Initializes the inference object, which can perform statistical tests and generate intervals based on the fitted `OLSModel`.

---

### Method: `confidence_intervals_beta(alpha=0.05)`

#### Input:
- `alpha` (float, default=0.05): The significance level for the confidence intervals.

#### Output:
- `intervals` (list): A list of `ConfidenceInterval` objects, one for each coefficient in the model.

#### Description:
- Computes the confidence intervals for each coefficient $\hat{\beta}$ based on the t-distribution:
  
  $\hat{\beta_j} \pm t_{\alpha/2, n-p} \cdot \text{SE}(\hat{\beta_j})$
  where $\text{SE}(\hat{\beta_j})$ is the standard error of $\hat{\beta_j}$.

---

### Method: `confidence_intervals_bonferroni(alpha=0.05)`

#### Input:
- `alpha` (float, default=0.05): The significance level for the confidence intervals.

#### Output:
- `intervals` (list):  A p-dimensional confidence interval, represented as a list of `ConfidenceInterval` objects, one for each coefficient in the model, with Bonferroni correction applied.

#### Description:
- Applies the **Bonferroni correction** to the significance level by dividing $\alpha$ by the number of coefficients $p$ in the model.
- Computes the corrected confidence intervals for each coefficient.

---

### Method: `t_statistics(hypothesized_values=None)`

#### Input:
- `hypothesized_values` (ndarray, optional): The hypothesized values for each coefficient. Default is a vector of zeros.

#### Output:
- `t_stats` (ndarray): The t-statistics for each coefficient.

#### Description:
- Computes the t-statistics for each coefficient:
  $t_j = \frac{\hat{\beta}_j - b_j}{\text{SE}(\hat{\beta}_j)}$
  where $b_j$ is the hypothesized value (default is 0).

---

### Method: `t_test(hypothesized_values=None, alpha=0.05)`

#### Input:
- `hypothesized_values` (ndarray, optional): The hypothesized values for each coefficient.
- `alpha` (float, default=0.05): The significance level.

#### Output:
- `t_stats` (ndarray): The t-statistics for each coefficient.
- `p_values` (ndarray): The p-values for the t-tests.
- `significant` (ndarray): Boolean array indicating if each coefficient is significant.

#### Description:
- Performs a t-test for each coefficient to test if it is significantly different from the hypothesized value. Returns the t-statistics, p-values, and significance results.

---

### Method: `f_test(R, r)`

#### Input:
- `R` (ndarray): The constraint matrix for testing linear hypotheses.
- `r` (ndarray): The right-hand side of the constraint, typically a vector of zeros.

#### Output:
- `F_stat` (float): The computed F-statistic.
- `p_value` (float): The p-value associated with the F-statistic.

#### Description:
- Performs a general F-test to test the null hypothesis $R \hat{\beta} = r$.
- Used to test multiple linear restrictions on the coefficients.

---

### Method: `f_test_intercept_only()`

#### Input:
- None.

#### Output:
- `F_stat` (float): The F-statistic for testing if the intercept-only model is correct.
- `p_value` (float): The p-value associated with the F-statistic.

#### Description:
- Performs an F-test for the null hypothesis that all coefficients except the intercept are zero (i.e., $H_0: \beta_1 = \beta_2 = ... = \beta_p = 0$).
- This function requires the model to include an intercept.

---

### Method: `confidence_intervals_mx(X_new, alpha=0.05)`

#### Input:
- `X_new` (ndarray): The new data points for which the regression function $m(x)$ is calculated.
- `alpha` (float, default=0.05): The significance level for the confidence intervals.

#### Output:
- `predictions` (ndarray): The predicted values for the regression function $m(x)$.
- `intervals` (list): A list of `ConfidenceInterval` objects for the regression function.

#### Description:
- Computes the confidence intervals for the regression function $m(x_{\text{new}}) = X_{\text{new}}\beta$.
- The confidence intervals are computed considering only the variability in the regression function itself, not the residual error.

---
