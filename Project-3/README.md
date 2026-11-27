::: {align="center"}
🚨 RISK ALERT CLASSIFICATION
Predicting Customer Risk with Machine Learning
```{=html}
<p>
```
`<b>`{=html}From customer data to smarter risk insights.`</b>`{=html}
```{=html}
</p>
```
`<img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" />`{=html}
`<img src="https://img.shields.io/badge/Machine_Learning-Classification-8A2BE2?style=for-the-badge" />`{=html}
`<img src="https://img.shields.io/badge/Status-Completed-2E8B57?style=for-the-badge" />`{=html}
:::
---
🌟 Project Snapshot
🔎 Project Detail           📌 Information
---
Project Name            Risk Alert Classification
Domain                  Customer / Financial Risk Analytics
Machine Learning Task   Binary Classification
Target Column           `risk_status`
Classes                 Low Risk · High Risk
Main Notebook           `Risk_Alwrt_Classifer(1).ipynb`
📖 About the Project
The Risk Alert Classification System is a machine learning project
designed to classify customers into Low Risk and High Risk
categories using customer, financial, transaction, and account-related
data.
The project builds and compares multiple classification models, applies
techniques to handle imbalanced data, and evaluates performance using
more than accuracy alone. Special attention is given to Recall and
False Negatives, since failing to identify an actually high-risk
customer can have an important business impact.
🎯 Project Objectives
🔍 Explore and understand the customer risk dataset.
🧹 Identify and handle missing values.
🧩 Prepare numerical and categorical features.
🤖 Build a Logistic Regression baseline model.
⚖️ Apply techniques to handle class imbalance.
🌳 Train Decision Tree and Random Forest models.
🛠️ Tune model hyperparameters using cross-validation.
📊 Compare models using multiple evaluation metrics.
🏆 Select a suitable final model based on evaluation results.
🗃️ Dataset Overview
Dataset file: `Risk_Alert_Classifier_Dataset.csv`
---
Dataset Item                        Description
---
Prediction target                   `risk_status`
Identifier                          `customer_id`
Problem type                        Binary Classification
Data categories                     Customer, financial, transaction,
and account information
Target classes: `Low Risk` and `High Risk`.
> 📌 Keep the CSV file in the same folder as the notebook, or update the
> dataset path in the data-loading cell.
🧰 Tools & Technologies
Tool                   Purpose
---
🐍 Python              Programming language
Pandas & NumPy         Data cleaning and numerical operations
Matplotlib & Seaborn   Data visualization
Scikit-learn           Preprocessing, model training, and evaluation
Imbalanced-learn       Class imbalance techniques
Jupyter Notebook       Project development environment
🔄 Machine Learning Workflow
``` text
             📂 Customer Risk Dataset
                       │
                       ▼
             🔍 Data Exploration
                       │
                       ▼
             🧹 Data Cleaning
                       │
                       ▼
          🧩 Feature & Target Preparation
                       │
                       ▼
             ✂️ Train-Test Split
                       │
                       ▼
          ⚙️ Scaling & Categorical Encoding
                       │
                       ▼
          🤖 Baseline Logistic Regression
                       │
                       ▼
             ⚖️ Imbalance Handling
          ┌────────────┼────────────┐
          ▼            ▼            ▼
       Under-        Over-        SMOTE /
      Sampling      Sampling      ADASYN
          └────────────┼────────────┘
                       ▼
          🌳 Decision Tree & Random Forest
                       │
                       ▼
             🛠️ Hyperparameter Tuning
                       │
                       ▼
              📊 Model Evaluation
                       │
                       ▼
                🏆 Final Model
```
🤖 Models & Techniques
Classification Models
Logistic Regression
Decision Tree Classifier
Random Forest Classifier
Class Imbalance Techniques
Random Under-Sampling
Random Over-Sampling
SMOTE
ADASYN
Hyperparameter Tuning
RandomizedSearchCV
GridSearchCV
Cross-validation with Recall as the scoring metric
📊 Model Evaluation Metrics
---
Metric                              What it measures
---
Accuracy                        Overall proportion of correct
predictions
Precision                       How many predicted high-risk cases
are actually high-risk
Recall (TPR)                    How many actual high-risk cases are
correctly identified
F1-Score                        Balance between Precision and
Recall
AUC-ROC                         How well the model separates the
two classes
False Positive (FP)             Low-risk customer predicted as
high-risk
False Negative (FN)             High-risk customer predicted as
low-risk
🚩 Why Recall and False Negatives Matter
In customer risk prediction, missing a genuinely high-risk customer can
be costly. Therefore, this project compares models by prioritizing
fewer False Negatives first, followed by higher Recall. Other
metrics and the business context should also be considered before final
deployment.
📁 Repository Structure
``` text
Risk-Alert-Classification/
│
├── 📓 Risk_Alwrt_Classifer(1).ipynb
├── 📄 Risk_Alert_Classifier_Dataset.csv
├── 💾 Risk_Alert_Classifier.pkl
├── 📊 Risk_Alert_Final_Report.csv
└── 📝 README.md
```
The saved model and evaluation report are generated after successfully
running the notebook's final save section.
🚀 How to Run This Project
Step 1 --- Install the required libraries
``` bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn joblib jupyter
```
Step 2 --- Start Jupyter Notebook
``` bash
jupyter notebook
```
Step 3 --- Open the notebook
Open `Risk_Alwrt_Classifer(1).ipynb`.
Step 4 --- Run the project
Run all notebook cells in order, from the first cell to the last. Ensure
the dataset path is correct before execution.
📦 Generated Outputs
---
Output File                         Description
---
`Risk_Alert_Classifier.pkl`         Saved classification model object
`Risk_Alert_Final_Report.csv`       Final model evaluation comparison
report
💡 Key Learning Outcomes
Practical data cleaning and preprocessing.
Handling missing numerical and categorical values.
Understanding class imbalance in classification.
Comparing machine learning models and sampling methods.
Evaluating models with Recall, Precision, F1-Score, and AUC-ROC.
Applying hyperparameter tuning and cross-validation.
Understanding the business importance of False Negatives.
👨‍💻 About the Author
::: {align="center"}
Keval Rampariya
Aspiring Data Analyst | Machine Learning Enthusiast
Turning data into insights, one project at a time.
:::
---
::: {align="center"}
🙌 Thank You for Visiting!
⭐ If you find this project interesting, consider giving the repository
a star.
:::
