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
