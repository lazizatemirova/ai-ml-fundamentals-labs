# 03 - House Price Prediction (Ames, Iowa)

An end-to-end regression workflow: predict the sale price (`SalePrice`) of a house from its features.

- **Metric:** log RMSE (RMSE on `log(price)`). **Validation:** 5-fold cross-validation on `train.csv`, `random_state=42`.
- **Steps:** EDA (skewed target, top correlated features, outliers, missing values), cleaning, 6 new features, `Pipeline` + `ColumnTransformer` (encode and scale), 8 models, error analysis.
- **Models:** Baseline, Linear Regression, Polynomial (degree 1-3), Ridge, Lasso, Decision Tree, Random Forest, Gradient Boosting.

| Model | Validation log RMSE |
|---|---|
| Baseline (mean) | 0.41 |
| Polynomial, degree 3 | 0.171 |
| Random Forest | 0.125 |
| Ridge | 0.109 |
| Gradient Boosting | 0.109 |
| **Blend: Ridge + Gradient Boosting** | **0.106** (R2 0.944, MAE about $12,400) |

- **Overfitting:** Random Forest (train 0.047, validation 0.125) and polynomial degree 3 show the biggest gaps between training and validation error.
- **Error analysis:** the hardest houses are non-normal sales (foreclosures, family sales, linked allocations), where the price depends on the situation, not on the house.

Files: [house_prices_lab.ipynb](house_prices_lab.ipynb), [problem_documentation.docx](problem_documentation.docx) (written before coding).
Data (`train.csv`, `test.csv`) is not in this repo.
