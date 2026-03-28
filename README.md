# Regression and Regularization Lab



## Purpose of the Lab Work
This lab investigates how different regression strategies perform on the Diabetes dataset from `sklearn.datasets`, where the task is to predict a continuous disease progression target.

The work is intentionally structured from simple to more advanced models:
- Simple Linear Regression (one predictor)
- Multiple Linear Regression (all predictors)
- Polynomial Regression (nonlinear feature expansion)
- Ridge and Lasso Regression (regularized linear models)

The main objective is to compare predictive performance and generalization behavior, then explain why some models perform better than others under the same train/test split and evaluation setup.

## Lab Workflow Summary
1. Load and inspect the Diabetes dataset.
2. Check for missing values and confirm data quality.
3. Train baseline models (simple and multiple linear regression).
4. Increase model flexibility with polynomial features and test multiple degrees.
5. Apply regularization (Ridge and Lasso) and test multiple `alpha` values.
6. Compare all models using consistent metrics and summarize insights.

## Evaluation Metrics Used
- MAE (Mean Absolute Error): average absolute prediction error; easy to interpret in target units.
- MSE (Mean Squared Error): penalizes larger errors more strongly.
- RMSE (Root Mean Squared Error): square-root form of MSE; same units as target and commonly used for ranking.
- R2 (Coefficient of Determination): fraction of variance explained by the model.

Using all four helps avoid relying on a single metric and gives a more complete view of model quality.

## Key Insights from the Regression Analysis
- Simple Linear Regression provided an important baseline, but one feature alone could not capture the full signal in disease progression.
- Multiple Linear Regression generally improved performance by leveraging all available health measurements.
- Polynomial Regression showed that adding flexibility can improve fit up to a point, but higher degrees may overfit: training error keeps dropping while test error can worsen.
- Ridge Regression improved stability by shrinking coefficients smoothly, which can reduce variance and improve generalization.
- Lasso Regression provided both regularization and feature selection by setting some coefficients to exactly zero.
- Regularized models are especially useful when balancing predictive quality with robustness and interpretability.

## Model-by-Model Observations
- Simple Linear Regression:
	- Strength: easy to interpret.
	- Limitation: underfits when the relationship depends on multiple predictors.
- Multiple Linear Regression:
	- Strength: captures broader linear structure in the dataset.
	- Limitation: can still miss nonlinear patterns.
- Polynomial Regression:
	- Strength: captures nonlinear trends.
	- Limitation: sensitive to degree choice and prone to overfitting at higher degrees.
- Ridge Regression:
	- Strength: reduces coefficient magnitude without dropping variables entirely.
	- Typical use: when most features are expected to contribute some signal.
- Lasso Regression:
	- Strength: performs feature selection through sparse coefficients.
	- Typical use: when simpler models are preferred or some features may be less useful.

## Challenges Faced and Decisions Made
- Feature choice decision:
	BMI was selected for the simple linear and polynomial baseline to keep the univariate interpretation clear.
- Comparison fairness decision:
	A consistent train/test split and random state were used across models so metric comparisons are meaningful.
- Polynomial degree challenge:
	Selecting degree required balancing bias and variance; several degrees were tested to explicitly observe underfitting vs overfitting.
- Regularization tuning challenge:
	`alpha` values were evaluated over a range to understand how stronger penalties affect error and coefficient behavior.
- Metric interpretation decision:
	RMSE and R2 were emphasized for ranking, while MAE and MSE were used as supporting diagnostics.

## Final Takeaway
For this dataset, model quality improved when moving from single-feature linear regression to models that use richer information (multiple features, controlled nonlinearity, and regularization). The most reliable practical approach is usually a model that balances accuracy and generalization, rather than simply maximizing flexibility.
