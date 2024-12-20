## Class: `VariableSelector`

The `VariableSelector` class implements forward and backward variable selection using the AIC, BIC, of K-fold cross-validation. The class is designed to work with regression models defined in the `regression` module.

### Constructor: `__init__(model_obj)`

#### Input:
- `model_object`: An instance of one of the `RegressionModel` subclasses in the `regression` module.

#### Output:
- Initializes the `VariableSelector` instance with no selected variables.

---

### Method: `forward_selection(criterion='AIC', K=10, threshold=0)`

#### Input:
- `criterion`: Selection criterion (`'AIC'`, `'BIC'`, or `'CV'`).
- `K`: Number of folds for cross-validation (default is 10).
- `threshold`: Minimum improvement required to continue selection (default is 0).

#### Output:
- A model instance (of the same type as the input model) fitted with the selected covariates.

#### Description:
- Performs forward variable selection based on a specified criterion. 
- Assigns a list of indices of the selected variables to the attribute `selected_covariates`.
- Retrieves the AIC and BIC from `aic`\`bic` attributes of the provided `RegressionModel` instance.
- Computes K-fold cross-validation by first obtaining the hold-out loss estimate $\hat{\mathcal{L}}_{\mathrm{ho}}$ for each of the $K$ randomly selected folds, and then averaging out.

---

### Method: `backward_selection(criterion='AIC', K=10, threshold=0)`

#### Input:
- `criterion`: Selection criterion (`'AIC'`, `'BIC'`, or `'CV'`).
- `K`: Number of folds for cross-validation (default is 10).
- `threshold`: Minimum improvement required to continue selection (default is 0).

#### Output:
- A model instance (of the same type as the input model) fitted with the selected covariates.

#### Description:
- Performs backward variable selection based on a specified criterion. 
- Assigns a list of indices of the selected variables to the attribute `selected_covariates`.
- Retrieves the AIC and BIC from `aic`\`bic` attributes of the provided `RegressionModel` instance.
- Computes K-fold cross-validation by first obtaining the hold-out loss estimate $\hat{\mathcal{L}}_{\mathrm{ho}}$ for each of the $K$ randomly selected folds, and then averaging out.