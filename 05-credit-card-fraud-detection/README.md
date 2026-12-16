# 05 - Credit Card Fraud Detection (Unsupervised)

Give every card transaction an **anomaly score** (higher = more suspicious) so analysts can check the top **1%** first. Detectors are trained on `train.csv` **without labels**. `val.csv` (49 frauds) is used for comparing and tuning, and `test.csv` (30,001 rows) is only scored at the end.

- **Pipeline:** EDA, duplicate removal, features, RobustScaler, PCA, 8 detectors, comparison with precision-recall curves, feature selection, threshold, submission, error analysis.
- **Detectors:** random and amount baselines, robust z-score, PCA reconstruction error, Isolation Forest, Local Outlier Factor, One-Class SVM, Autoencoder (`MLPRegressor`), rank-averaged ensemble.
- **Final detector:** Isolation Forest on the 10 most useful `V` features. PR-AUC on `val` is about **0.735**. The notebook checks selection bias: columns chosen on one half and scored on the other half still give 0.72 against 0.42 for all features, winning in 10 of 10 splits.
- **At the 1% alert budget on `val`:** **41 of 49 frauds caught (83.7%)**, 59 false alarms, precision 0.41.
- **Missed frauds:** several look like normal transactions on every feature, so an unsupervised detector cannot see them.

Files: [fraud_detection_lab.ipynb](fraud_detection_lab.ipynb), [problem_documentation.docx](problem_documentation.docx).
Data is not in this repo. One large chart in the notebook was colour-compressed to fit the upload limit.
