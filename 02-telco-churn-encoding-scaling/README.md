# 02 - Telco Customer Churn: Encoding and Scaling

Which **encoding** and **scaling** choices work best for predicting customer churn?

- **Data:** IBM Telco Customer Churn, loaded in the notebook from a public URL (no download needed).
- **Checks:** data types, blank `TotalCharges` values, missing values, duplicates, class balance of `Churn`.
- **Experiment:** encoding (A: one-hot, B: ordinal) x scaling (none, standard, min-max, robust) x models (Logistic Regression, KNN, Random Forest), compared by accuracy, F1 and recall.
- **Result:** Logistic Regression is the strongest of the three, around **0.80 accuracy, 0.58 F1, 0.52 recall**. KNN is around 0.76 accuracy. Scaling matters for KNN (no scaling is the worst case) and the encoding choice changes the scores very little.
- **Churn is the minority class**, so recall is low. With `class_weight="balanced"` Logistic Regression (one-hot, standard scaling) reaches **recall 0.78 and F1 0.61**.

Notebook: [encoding_scaling.ipynb](encoding_scaling.ipynb)
