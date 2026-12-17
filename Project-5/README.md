<div align="center">

# 🎓 Smart Outcome Predictor

**Predicting course completion and final score of online course students**

**Submitted by:** [Your Name]  
**Submitted to:** [Sir’s Name]

</div>

---

## Project Summary

| Task | Best Model | Result |
|---|---|---|
| Course completion (classification) | XGBoost | Accuracy 74.2%, F1 0.737 |
| Final score (regression) | Stacking | R² 0.447, RMSE 10.04 |

## Contents

1. [Introduction](#1-introduction)
2. [Objectives](#2-objectives)
3. [Dataset](#3-dataset)
4. [Methodology](#4-methodology)
5. [Algorithms Used](#5-algorithms-used)
6. [Results](#6-results)
7. [Conclusion](#7-conclusion)
8. [How to Run](#8-how-to-run)
9. [Future Scope](#9-future-scope)

---

## 1. Introduction

Online courses collect data about each student’s background and activity. This project uses that data to estimate how a student is likely to perform, which could help identify students who need support.

## 2. Objectives

- Predict `completion_status` (classification).
- Predict `final_score` (regression).
- Compare a single decision tree with ensemble methods and find the best model for each task.

## 3. Dataset

The notebook reads `Smart_Outcome_Predictor_Dataset.csv`, which has 5,200 rows and 19 columns.

| Group | Columns |
|---|---|
| Profile | `age`, `country_region`, `device_type`, `education_background` |
| Course | `course_level`, `course_category`, `course_start_date`, `week_of_year` |
| Engagement | `sessions`, `time_spent_hours`, `videos_watched`, `quiz_attempts`, `assignments_submitted`, `forum_posts`, `avg_quiz_score`, `attendance_rate` |
| Identifier | `student_id` |
| Targets | `completion_status`, `final_score` |

Missing values occur in `time_spent_hours` (112), `avg_quiz_score` (81) and `attendance_rate` (80).

## 4. Methodology

```mermaid
flowchart LR
    A[Load CSV] --> B[Select 15 features]
    B --> C[80/20 stratified split]
    C --> D[Preprocessing pipeline]
    D --> E[Train models]
    E --> F[Evaluate and compare]
```

1. Drop `student_id`, `course_start_date` and both targets from the features, leaving 15.
2. Split the data 80/20 (4,160 train, 1,040 test), stratified on `completion_status`, with `random_state=42`.
3. Preprocess, fitting on the training data only:
   - Numerical: median imputation, then standard scaling
   - Categorical: most-frequent imputation, then one-hot encoding
4. Train and evaluate the models.

## 5. Algorithms Used

| Family | Models | Key settings |
|---|---|---|
| Baseline | Decision Tree | default parameters |
| Bagging | Bagging | regressor: 50 trees |
| Boosting | AdaBoost | 50 estimators |
| Boosting | Gradient Boosting, LightGBM | 100 estimators, learning rate 0.1 |
| Boosting | XGBoost | 100 estimators, learning rate 0.1, max depth 3 |
| Voting | Hard and Soft Voting (classification) | Logistic Regression, Decision Tree, Naive Bayes |
| Stacking | Classifier | same three models, Logistic Regression on top, 5-fold CV |
| Stacking | Regressor | Linear Regression and Decision Tree, Linear Regression on top, 5-fold CV |

### Tools and Libraries

| Tool | Purpose |
|---|---|
| Python, Jupyter Notebook | Development environment |
| Pandas, NumPy | Data handling |
| scikit-learn | Preprocessing, models and evaluation |
| XGBoost, LightGBM | Gradient boosting models |

### Evaluation Metrics

- **Classification:** Accuracy, Precision, Recall, F1 score and ROC-AUC
- **Regression:** MAE, RMSE and R²

## 6. Results

Results come from the notebook’s saved outputs on the test set.

### Classification

Precision, recall and F1 are weighted averages.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Decision Tree | 0.630 | 0.633 | 0.630 | 0.631 | 0.609 |
| Bagging | 0.705 | 0.698 | 0.705 | 0.699 | 0.753 |
| AdaBoost | 0.729 | 0.723 | 0.729 | 0.723 | 0.784 |
| Gradient Boosting | 0.738 | 0.734 | 0.738 | 0.734 | 0.788 |
| LightGBM | 0.719 | 0.714 | 0.719 | 0.714 | 0.762 |
| **XGBoost** | **0.742** | **0.737** | **0.742** | **0.737** | 0.788 |
| Hard Voting | 0.731 | 0.725 | 0.731 | 0.725 | n/a |
| Soft Voting | 0.699 | 0.695 | 0.699 | 0.696 | 0.749 |
| Stacking | 0.739 | 0.734 | 0.739 | 0.734 | **0.794** |

For reference, always predicting “not completed” would give an accuracy of 0.625.

### Regression

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Decision Tree | 10.956 | 13.981 | -0.074 |
| Bagging | 8.315 | 10.353 | 0.411 |
| AdaBoost | 8.650 | 10.623 | 0.380 |
| Gradient Boosting | 8.207 | 10.200 | 0.429 |
| LightGBM | 8.333 | 10.437 | 0.402 |
| XGBoost | 8.182 | 10.172 | 0.432 |
| **Stacking** | **8.076** | **10.035** | **0.447** |

### Visual Comparison

**Classification: F1 score (higher is better)**

```mermaid
xychart-beta
    x-axis ["DT", "Bag", "Ada", "GB", "LGBM", "XGB", "Hard", "Soft", "Stack"]
    y-axis "F1 score" 0 --> 1
    bar [0.631, 0.699, 0.723, 0.734, 0.714, 0.737, 0.725, 0.696, 0.734]
```

**Regression: RMSE (lower is better)**

```mermaid
xychart-beta
    x-axis ["DT", "Bag", "Ada", "GB", "LGBM", "XGB", "Stack"]
    y-axis "RMSE" 0 --> 15
    bar [13.981, 10.353, 10.623, 10.200, 10.437, 10.172, 10.035]
```

<sub>DT = Decision Tree, Bag = Bagging, Ada = AdaBoost, GB = Gradient Boosting, LGBM = LightGBM, XGB = XGBoost</sub>

## 7. Conclusion

- For classification, **XGBoost** achieved the highest accuracy (0.742) and F1 score (0.737). Stacking had the highest ROC-AUC (0.794).
- For regression, **Stacking** performed best, with an R² of 0.447 and an RMSE of 10.035.
- Ensemble methods performed clearly better than a single decision tree.
- There is room for improvement: the best regression model explains only about 45% of the variation in final score.

## 8. How to Run

### Requirements

- Python 3
- Jupyter

```bash
pip install pandas numpy scikit-learn lightgbm xgboost notebook
```

### Run

1. Place `Smart_Outcome_Predictor_Dataset.csv` in the same folder as the notebook.
2. Start Jupyter and open the notebook:

```bash
jupyter notebook Smart_Outcome_Predictor.ipynb
```

## 9. Future Scope

- Tune hyperparameters to improve performance.
- Use cross-validation for a more reliable comparison.
- Study feature importance to find what affects student outcomes most.
- Deploy the best model as a simple web application.
