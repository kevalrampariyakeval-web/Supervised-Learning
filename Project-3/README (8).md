<div align="center">

# 🚨 Risk Alert Classification

### Customer Risk Prediction Using Machine Learning

**Identifying potentially high-risk customers through data-driven classification**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Classification-8A2BE2?style=for-the-badge)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Modeling-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Project](https://img.shields.io/badge/Project-Academic%20%7C%20Practical-198754?style=for-the-badge)

</div>

---

## 📌 Project Overview

The **Risk Alert Classification** project uses machine learning to classify customers into **Low Risk** and **High Risk** categories.

The model uses customer, financial, transaction, and account-related information. The project covers data preparation, classification, class-imbalance handling, model comparison, and hyperparameter tuning.

A key focus is identifying high-risk customers correctly. Therefore, **Recall and False Negatives** are important when evaluating the models.

## 🎯 Objectives

- Understand and explore the customer risk dataset.
- Handle missing values and prepare features.
- Build a Logistic Regression classification model.
- Address class imbalance using sampling techniques.
- Train Decision Tree and Random Forest models.
- Tune model hyperparameters.
- Evaluate and compare classification performance.
- Select a final model by considering False Negatives and Recall.

## 🗂️ Dataset Details

| Item | Description |
|---|---|
| Dataset | `Risk_Alert_Classifier_Dataset.csv` |
| Target column | `risk_status` |
| Problem type | Binary Classification |
| Identifier | `customer_id` |
| Target classes | `0 = Low Risk`, `1 = High Risk` |

### Features in the Dataset

The dataset contains information such as:

- **Customer details:** age, gender, region, employment type
- **Financial details:** annual income, credit score, credit utilization, debt balance
- **Payment behaviour:** missed payments, average late-payment days
- **Transaction activity:** monthly transaction count, monthly spend, cash advances
- **Account activity:** complaints, failed login attempts, account tenure, last transaction date

> Keep the CSV dataset in the same folder as the notebook, or update the file path in the data-loading cell.

## 🧰 Tools & Libraries

| Tool / Library | Purpose |
|---|---|
| Python | Programming |
| Pandas, NumPy | Data handling and numerical operations |
| Matplotlib, Seaborn | Data visualization |
| Scikit-learn | Preprocessing, classification and evaluation |
| Imbalanced-learn | Sampling techniques for imbalanced data |
| Joblib | Saving the trained model |
| Jupyter Notebook | Project development |

## 🔄 Project Workflow

```text
             Customer Risk Dataset
                      |
                      v
              Data Exploration
                      |
                      v
             Data Preprocessing
          (Missing Values, Encoding,
                and Scaling)
                      |
                      v
                Train-Test Split
                      |
                      v
             Logistic Regression
                      |
                      v
             Class Imbalance Handling
        +-------------+-------------+
        |             |             |
        v             v             v
   Under-Sampling  Over-Sampling   SMOTE
                                  ADASYN
        +-------------+-------------+
                      |
                      v
          Decision Tree & Random Forest
                      |
                      v
             Hyperparameter Tuning
       (RandomizedSearchCV / GridSearchCV)
                      |
                      v
             Model Evaluation
                      |
                      v
              Final Model Selection
```

## 🤖 Models & Techniques

### Classification Models
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

### Class-Imbalance Techniques
- Random Under-Sampling
- Random Over-Sampling
- SMOTE
- ADASYN

### Hyperparameter Tuning
- RandomizedSearchCV
- GridSearchCV
- Cross-validation with Recall as the scoring metric

## 📊 Evaluation Metrics

| Metric | Meaning |
|---|---|
| Accuracy | Overall percentage of correct predictions |
| Precision | How many predicted high-risk customers are actually high-risk |
| Recall | How many actual high-risk customers are correctly identified |
| F1-Score | Balance between Precision and Recall |
| AUC-ROC | Measures how well the model separates the classes |
| False Positive | A low-risk customer predicted as high-risk |
| False Negative | A high-risk customer predicted as low-risk |

### Why Recall and False Negatives Matter

A **False Negative** means that an actually high-risk customer is classified as low-risk. This type of mistake may cause the business to miss a customer who needs attention.

For this reason, the project gives special attention to **reducing False Negatives and improving Recall** while comparing models. The final choice should also consider the complete evaluation results.

## 📁 Suggested Repository Structure

```text
Risk-Alert-Classification/
│
├── Risk_Alert_Classifier_Better_Intuition.ipynb
├── Risk_Alert_Classifier_Dataset.csv
├── Risk_Alert_Classifier.pkl
├── Risk_Alert_Final_Report.csv
└── README.md
```

**Note:** The `.pkl` model and final report CSV are created when the notebook's save section runs successfully. Include these generated files in the repository only if you want to share them.

## ▶️ How to Run the Project

**1. Clone or download the repository.**

**2. Install the required libraries:**

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn joblib jupyter
```

**3. Start Jupyter Notebook:**

```bash
jupyter notebook
```

**4. Open the notebook:**

`Risk_Alert_Classifier_Better_Intuition.ipynb`

**5. Add the dataset** to the project folder and check the CSV path in the notebook.

**6. Run all cells** in order, from top to bottom.

## 📦 Project Outputs

| File | Description |
|---|---|
| `Risk_Alert_Classifier.pkl` | Saved tuned classification model |
| `Risk_Alert_Final_Report.csv` | Model evaluation report |

## 💡 Key Learnings

- Data exploration and preprocessing
- Handling missing numerical and categorical values
- Binary classification using machine learning
- Working with imbalanced datasets
- Comparing classification models
- Evaluating models using Precision, Recall, F1-Score and AUC-ROC
- Hyperparameter tuning and cross-validation
- Understanding the business impact of False Negatives

<div align="center">
## 👨‍💻 Author


### **Keval Rampariya**
**Aspiring Data Analyst | Machine Learning Enthusiast**

*Learning, building, and turning data into meaningful insights.*

</div>

---

<div align="center">

**Thank you for visiting this project!** ⭐

</div>
