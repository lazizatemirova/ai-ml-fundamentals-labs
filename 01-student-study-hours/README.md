# 01 - Student Study Hours

A beginner machine learning notebook: **can study hours predict a test score?**

- **Data:** [Student Study Hours (Kaggle)](https://www.kaggle.com/datasets/himanshunakrani/student-study-hours), file `score.csv`, 25 rows, columns `Hours` and `Scores`.
- **Method:** load and check the data, histogram and scatter plot, 80/20 train-test split, `LinearRegression`, compared with a `DummyRegressor` baseline using MAE.
- **Result:** the fitted line adds about **9.68 points per extra study hour** (intercept 2.83). For 5 hours the model predicts about **51.2 points**.
- **Limit:** only 25 rows and a 5-row test set, so this is for learning, not for decisions about students.

Notebook: [student_study_hours_guide.ipynb](student_study_hours_guide.ipynb). The code is commented in Uzbek.
