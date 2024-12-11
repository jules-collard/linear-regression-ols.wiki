## Class: `OLS_Inference`

The `OLS_Inference` class provides statistical inference methods for an OLS regression model, including confidence intervals for coefficients, t-tests, F-tests, and prediction intervals.

### Constructor: `__init__(ols)`

#### Input:
- `ols` (OLSModel): An instance of the `OLSModel` class that has been fitted.

#### Output:
- Initializes the inference object, which can perform statistical tests and generate intervals based on the fitted `OLSModel`.

#### Example:
```
X = np.random.rand(100, 2)  
y = 3 + 2 * X[:, 0] + 4 * X[:, 1] + np.random.randn(100) * 0.5
ols = OLSModel(X, y)
ols.fit()

tester = OlS_Inference(ols)
```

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

#### Example:
```
for interval in tester.confidence_intervals_beta():
    print(interval)
```
---

### Method: `confidence_intervals_bonferroni(alpha=0.05)`

#### Input:
- `alpha` (float, default=0.05): The significance level for the confidence intervals.

#### Output:
- `intervals` (list):  A p-dimensional confidence interval, represented as a list of `ConfidenceInterval` objects, one for each coefficient in the model, with Bonferroni correction applied.

#### Description:
- Applies the **Bonferroni correction** to the significance level by dividing $\alpha$ by the number of coefficients $p$ in the model.
- Computes the corrected confidence intervals for each coefficient.

#### Example:
```
for interval in tester.confidence_intervals_bonferroni():
    print(interval)
```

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

#### Example:
```
t_stats, p_values, significant = tester.t_test()
print("t-statistics:", t_stats)
print("p-values:", p_values)
print("Significant coefficients:", significant)
```

---

### Method: `f_test(R, r)`

#### Input:
- `R` (ndarray): The constraint matrix for testing linear hypotheses.
- `r` (ndarray): The right-hand side of the constraint.

#### Output:
- `F_stat` (float): The computed F-statistic.
- `p_value` (float): The p-value associated with the F-statistic.

#### Description:
- Performs a general F-test to test the null hypothesis $R \hat{\beta} = r$.
- Used to test multiple linear restrictions on the coefficients.

#### Example:
```
R = np.eye(self.ols.p - 1, self.ols.p)
r = np.zeros(self.ols.p - 1)
F_stat, F_p_value =  tester.f_test(R, r)
```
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

#### Example:
```
F_stat, F_p_value = tester.f_test_intercept_only()
print("F-statistic:", F_stat)
print("F-test p-value:", F_p_value)
```
---

### Method: `prediction_intervals(X_new, alpha=0.05)`

#### Input:
- `X_new` (ndarray): The new data points for which prediction intervals are calculated, with shape `(n_new, p)`.
- `alpha` (float, default=0.05): The significance level for the prediction intervals.

#### Output:
- `predictions` (ndarray): The predicted values for the new data points, shape `(n_new,)`.
- `intervals` (list): A list of `ConfidenceInterval` objects, each containing the lower bound, upper bound, and coverage level for the prediction intervals.

#### Description:
- Computes the prediction intervals for new observations $y_{\text{new}}$ based on the formula:
  $y_{\text{new}} \pm t_{\alpha/2, n-p} \cdot \sqrt{\hat{\sigma}^2 (1 + h)}$
  where:
  - $\hat{\sigma}^2$ is the estimated variance of the residuals,
  - $h$ is the leverage for the new data points, computed as:
    $h = X_{\text{new}} (\mathbf{X}^T \mathbf{X})^{-1} X_{\text{new}}^T$

- Constructs a `ConfidenceInterval` object for each predicted value $y_{\text{new}}$, including its lower and upper bounds.

- The intervals account for both the uncertainty in the prediction of the regression function and the variability of new observations around the regression line.

#### Example:
```
X_new = np.array([[0.5, 0.5], [0.2, 0.8]])
predictions, intervals = tester.prediction_intervals(X_new)
print("Predictions:", predictions)
print("Prediction intervals:")
for interval in intervals:
    print(interval)
```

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

#### Example:
```
predictions_mx, intervals_mx = tester.confidence_intervals_mx(X_new)
print("Confidence intervals for m(x):")
for interval in intervals_mx:
    print(interval)
```
---
