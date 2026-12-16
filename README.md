# AI/ML Fundamentals Labs

Hands-on labs from the AI/ML Fundamentals course, by Laziza Temirova. Each folder has its own README with the problem, method and results.

| # | Project | Task | Main result |
|---|---------|------|-------------|
| 01 | [Student study hours](01-student-study-hours) | Linear regression: test score from study hours (25 rows) | About +9.7 points per study hour |
| 02 | [Telco churn: encoding and scaling](02-telco-churn-encoding-scaling) | Compare encodings, scalers and models for churn | Logistic Regression best, recall 0.78 with balanced classes |
| 03 | [House prices (Ames, Iowa)](03-house-prices-ames) | 8 regression models, 5-fold cross-validation | Ridge + Gradient Boosting blend, log RMSE 0.106 |
| 04 | [Hotel bookings](04-hotel-bookings) | Cleaning and EDA of 119,390 bookings | 118,581 clean rows, 4 new features |
| 05 | [Credit card fraud detection](05-credit-card-fraud-detection) | Unsupervised anomaly detection | Isolation Forest catches 41 of 49 frauds in the top 1% |
| 06 | [Computer vision lab](06-computer-vision-lab) | Label images yourself, then compare with YOLO11 (classification, detection, segmentation, pose, tracking) | Lab notebook, results to be added |
| 07 | [CNN interactive lab](07-cnn-interactive-lab) | Build, train and test a CNN in PyTorch, with visual explanations | Lab notebook, results to be added |

## Tools
Python, pandas, NumPy, scikit-learn, SciPy, Matplotlib, Seaborn, Ultralytics YOLO and PyTorch (labs 06 and 07, installed or preinstalled in Colab). For the other labs: `pip install -r requirements.txt`.

## Data
Datasets are not stored in this repository. Each notebook says where to get its data (Kaggle, a public URL, or the course files).
Upload the CSV files to Colab or put them next to the notebook before running.

## Run
Open a notebook in Google Colab or Jupyter and run the cells from top to bottom.
