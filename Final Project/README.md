<div align="center">



\# 📊 Telco Customer Churn Prediction



\### Supervised Machine Learning | Customer Analytics | Business Intelligence



Predicting customer churn using machine learning to help telecom businesses improve customer retention and reduce customer loss.



!\[Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)

!\[Machine Learning](https://img.shields.io/badge/Machine%20Learning-Supervised-orange)

!\[Scikit Learn](https://img.shields.io/badge/Scikit--Learn-Models-F7931E?logo=scikitlearn)

!\[Project Status](https://img.shields.io/badge/Project-Completed-success)

!\[Dataset](https://img.shields.io/badge/Dataset-7%2C043%20Records-informational)



</div>



\---



\## 📌 Table of Contents



1\. Project Overview

2\. Business Problem

3\. Dataset Information

4\. Project Workflow

5\. Data Preprocessing

6\. Feature Engineering

7\. Handling Class Imbalance

8\. Machine Learning Models

9\. Model Performance

10\. Feature Importance

11\. Business Insights

12\. False Negative Analysis

13\. Business Recommendations

14\. Model Saving

15\. Installation \& Usage

16\. Project Structure

17\. Technologies Used

18\. Limitations \& Future Improvements

19\. Conclusion

20\. Author



\---



\## 🎯 1. Project Overview



Customer churn is one of the major challenges faced by telecom companies. When customers discontinue their services, businesses lose revenue and may need to spend additional money acquiring new customers.



This project uses supervised machine learning techniques to predict whether a customer is likely to leave a telecom service.



\### Project Objectives



\- Understand customer behaviour through Exploratory Data Analysis.

\- Clean and preprocess customer data.

\- Perform feature engineering and encoding.

\- Handle class imbalance using appropriate techniques.

\- Train and evaluate multiple classification algorithms.

\- Identify important features influencing customer churn.

\- Convert machine learning results into actionable business recommendations.



\*\*Final Model Selection:\*\* Gaussian Naive Bayes, selected because it achieved the highest churn recall of \*\*83.96%\*\*.



\---



\## 💼 2. Business Problem



The main business objective is to identify customers who are likely to discontinue their telecom services.



By identifying potential churners early, telecom companies can:



\- Improve customer retention.

\- Create targeted promotional offers.

\- Understand customer dissatisfaction.

\- Reduce customer acquisition costs.

\- Make data-driven retention decisions.



\*\*Target Variable:\*\* `Churn`



\- `Yes` = Customer left the company.

\- `No` = Customer stayed with the company.



\---



\## 📂 3. Dataset Information



\*\*Dataset:\*\* IBM Telco Customer Churn Sample



| Dataset Information | Details |

|---|---|

| Total Records | 7,043 |

| Original Columns | 21 |

| Target Variable | Churn |

| Stayed Customers | 5,174 (73.46%) |

| Churned Customers | 1,869 (26.54%) |

| Problem Type | Binary Classification |



The dataset contains customer demographics, account information, subscribed services, contract details and payment information.



\### Target Distribution



| Customer Status | Records | Percentage |

|---|---:|---:|

| Stayed | 5,174 | 73.46% |

| Churned | 1,869 | 26.54% |



\---



\## 🔄 4. Project Workflow



```mermaid

flowchart TD

&#x20;   A\[Customer Churn Dataset] --> B\[Data Understanding]

&#x20;   B --> C\[Exploratory Data Analysis]

&#x20;   C --> D\[Data Cleaning]

&#x20;   D --> E\[Feature Engineering]

&#x20;   E --> F\[Encoding and Scaling]

&#x20;   F --> G\[Train Test Split]

&#x20;   G --> H\[Class Imbalance Handling]

&#x20;   H --> I\[Model Training]

&#x20;   I --> J\[Hyperparameter Tuning]

&#x20;   J --> K\[Model Evaluation]

&#x20;   K --> L\[Feature Importance]

&#x20;   L --> M\[Error Analysis]

&#x20;   M --> N\[Final Model Selection]

&#x20;   N --> O\[Model Saving]

&#x20;   O --> P\[Business Recommendations]

```



\---



\## 🧹 5. Data Preprocessing



The following preprocessing steps were performed:



1\. Checked dataset shape, column names and data types.

2\. Identified missing values.

3\. Converted `TotalCharges` into numeric format.

4\. Handled 11 blank values in `TotalCharges` using median imputation.

5\. Removed the unnecessary `customerID` column.

6\. Checked categorical and numerical features.

7\. Applied appropriate encoding techniques.

8\. Standardized selected numerical features.



\### Encoding Techniques



| Technique | Applied To |

|---|---|

| Binary Encoding | Yes/No columns |

| One-Hot Encoding | InternetService, Contract, PaymentMethod |

| Ordinal Encoding | tenure\_group |



\---



\## ⚙️ 6. Feature Engineering



New features were created to improve customer behaviour analysis.



| Feature | Description |

|---|---|

| `tenure\_group` | Groups customers based on tenure |

| `num\_services` | Counts selected additional services |

| `AutoPay` | Identifies automatic payment users |



\### Tenure Groups



Customers were grouped into four categories:



\- New

\- Mid

\- Senior

\- Loyal



Ordinal values were assigned from 0 to 3.



After feature engineering and preprocessing, the final dataset contained \*\*33 features\*\*.



\---



\## ⚖️ 7. Handling Class Imbalance



The dataset contains more non-churn customers than churn customers.



To address this issue, SMOTE was applied only to the training data inside an imbalanced-learn pipeline.



Class weighting was also compared with SMOTE for the Decision Tree model.



| Technique | Purpose |

|---|---|

| SMOTE | Generates synthetic minority-class samples |

| Class Weight | Gives higher importance to the minority class |



Both approaches achieved a Decision Tree churn recall of \*\*0.7834\*\* in the comparison.



\---



\## 🤖 8. Machine Learning Models



Four classification algorithms were trained and evaluated.



| Model | Purpose |

|---|---|

| K-Nearest Neighbors (KNN) | Classifies customers based on nearby data points |

| Gaussian Naive Bayes | Uses probability-based classification |

| Support Vector Machine (SVM) | Finds an optimal decision boundary |

| Decision Tree | Uses rule-based decision making |



\### Hyperparameter Tuning



\- \*\*KNN:\*\* Tested different K values. K=15 achieved the best validation F1-score of 0.586.

\- \*\*SVM:\*\* Tested C values `\[0.1, 1, 10, 100]`. Best C=0.1.

\- \*\*Decision Tree:\*\* Best maximum depth was 3.



The best SVM cross-validation F1-score was \*\*0.6256\*\*.



\---



\## 📈 9. Model Performance



Models were evaluated on the test dataset containing 1,409 customers, including 374 actual churners.



\### Evaluation Metrics



| Model | Accuracy | Precision | Recall | F1-Score | AUC-ROC |

|---|---:|---:|---:|---:|---:|

| Gaussian Naive Bayes | 0.7182 | 0.4823 | \*\*0.8396\*\* | 0.6127 | 0.8229 |

| Decision Tree | 0.7459 | 0.5140 | 0.7834 | 0.6208 | 0.8162 |

| SVM | \*\*0.7523\*\* | \*\*0.5224\*\* | 0.7807 | \*\*0.6259\*\* | \*\*0.8268\*\* |

| KNN | 0.7126 | 0.4737 | 0.7460 | 0.5794 | 0.7732 |



\### 🏆 Final Model Selection



\*\*Gaussian Naive Bayes was selected as the final model.\*\*



Reasons:



\- Achieved the highest Recall: \*\*83.96%\*\*.

\- Identified approximately 84% of actual churn customers.

\- Suitable for a business strategy where missing potential churners is costly.



\*\*Important Comparison:\*\* SVM achieved the highest Accuracy, Precision, F1-score and AUC-ROC. Therefore, SVM provided the strongest overall balance across those metrics, while Naive Bayes was preferred for the recall-focused objective.



\---



\## 🔍 10. Feature Importance



Feature importance was examined using Decision Tree feature importance and SVM permutation importance.



\### Decision Tree — Top 5 Features



| Feature | Importance |

|---|---:|

| Contract\_Month-to-month | 0.6999 |

| InternetService\_Fiber optic | 0.1242 |

| tenure | 0.1038 |

| MonthlyCharges | 0.0423 |

| Contract\_Two year | 0.0298 |



The most important Decision Tree feature was `Contract\_Month-to-month`.



\### SVM — Top 5 Permutation Features



| Feature | Importance |

|---|---:|

| tenure | 0.1385 |

| MonthlyCharges | 0.0556 |

| TotalCharges | 0.0476 |

| num\_services | 0.0278 |

| Contract\_Month-to-month | 0.0176 |



These results suggest that contract type, customer tenure and monthly charges are important factors in churn prediction.



\---



\## 📊 11. Business Insights



The exploratory analysis revealed several useful patterns.



\### 1. Contract Type



| Contract Type | Churn Rate |

|---|---:|

| Month-to-month | 42.71% |

| One year | 11.27% |

| Two year | 2.83% |



Month-to-month customers had a considerably higher churn rate.



\### 2. Customer Tenure



| Tenure Group | Churn Rate |

|---|---:|

| 0–12 Months | 47.44% |

| 13–24 Months | 28.71% |

| 25–48 Months | 20.39% |

| 49–72 Months | 9.51% |



Customers with shorter tenure showed higher churn rates.



\### 3. Monthly Charges



Customers who churned generally had higher monthly charges.



\*\*Business Interpretation:\*\* Contract flexibility, customer tenure and monthly pricing should be considered when developing customer retention strategies.



\---



\## 🚨 12. False Negative Analysis



False Negatives are customers who actually churned but were incorrectly predicted as non-churners.



The Gaussian Naive Bayes model produced \*\*60 False Negatives\*\*.



\### False Negative Comparison



| Metric | False Negatives | All Churners |

|---|---:|---:|

| Average Tenure | 42.37 months | 17.98 months |

| Average Monthly Charges | 76.35 | 74.44 |



\### Contract Distribution



| Contract Type | False Negatives | All Churners |

|---|---:|---:|

| Month-to-month | 30.0% | 88.6% |

| One year | 55.0% | 8.9% |

| Two year | 15.0% | 2.6% |



\*\*Key Finding:\*\* The model missed several customers who had longer tenure and one-year contracts. These customers may appear more loyal based on their historical behaviour, but they can still churn.



\---



\## 💡 13. Business Recommendations



Based on the analysis, the following actions are recommended:



1\. \*\*Target Month-to-Month Customers:\*\* Offer discounts and attractive long-term contract options.

2\. \*\*Focus on New Customers:\*\* Improve onboarding and customer support during the first year.

3\. \*\*Review Fiber Optic Customers:\*\* Investigate service quality, pricing and customer satisfaction.

4\. \*\*Encourage Automatic Payments:\*\* Promote convenient payment options.

5\. \*\*Monitor Customer Behaviour:\*\* Use churn predictions to create a priority watchlist for retention teams.

6\. \*\*Review Long-Tenure Customers:\*\* Do not assume that long-term customers are completely safe from churn.



\---



\## 💾 14. Model Saving



The selected machine learning pipeline was saved using Joblib.



\### Save Model



```python

import joblib



joblib.dump(best\_model, "churn\_model.pkl")

```



\### Load Saved Model



```python

loaded\_model = joblib.load("churn\_model.pkl")



predictions = loaded\_model.predict(X\_test)

```



\*\*Important Deployment Note:\*\* The saved pipeline currently expects the same preprocessed 33-feature input structure and column order used during training. It does not independently transform raw customer CSV data into the complete model input. A production-ready version should include the full preprocessing workflow inside the saved pipeline.



\---



\## 🚀 15. Installation \& Usage



\### Step 1: Clone Repository



```bash

git clone https://github.com/YOUR-USERNAME/telco-churn-supervised-learning.git

```



\### Step 2: Open Project Folder



```bash

cd telco-churn-supervised-learning

```



\### Step 3: Install Dependencies



```bash

pip install -r requirements.txt

```



\### Step 4: Open Jupyter Notebook



```bash

jupyter notebook

```



Open:



`CustomerChurn\_SupervisedLearning.ipynb`



Run the notebook cells to explore preprocessing, model training, evaluation and analysis.



\---



\## 📁 16. Project Structure



```text

telco-churn-supervised-learning/

│

├── CustomerChurn\_SupervisedLearning.ipynb

├── Telco-Customer-Churn-Dataset.csv

├── churn\_model.pkl

├── summary\_report.md

├── requirements.txt

└── README.md

```



\---



\## 🛠️ 17. Technologies Used



| Technology | Purpose |

|---|---|

| Python | Programming Language |

| Pandas | Data Manipulation |

| NumPy | Numerical Operations |

| Matplotlib | Data Visualization |

| Seaborn | Statistical Visualization |

| Scikit-learn | Machine Learning |

| Imbalanced-learn | Class Imbalance Handling |

| Joblib | Model Saving |

| Jupyter Notebook | Development Environment |

| Git \& GitHub | Version Control and Project Submission |



\---



\## ⚠️ 18. Limitations \& Future Improvements



\### Current Limitations



\- Model precision is approximately 0.48–0.52, meaning many flagged customers may not actually churn.

\- Some long-tenure customers with one-year contracts were missed.

\- The dataset represents a static customer snapshot.

\- Scaling was performed before the train-test split, which creates a potential data leakage issue.



\### Future Improvements



\- Move all preprocessing into a single end-to-end pipeline.

\- Fit scalers and transformations using training data only.

\- Experiment with Random Forest, Gradient Boosting and XGBoost.

\- Perform additional cross-validation.

\- Tune the prediction threshold based on business retention costs.

\- Evaluate models using cost-sensitive metrics.

\- Develop a web application or API for customer churn prediction.



\---



\## 🏁 19. Conclusion



This project demonstrates how supervised machine learning can support customer churn prediction and business decision-making.



Four classification algorithms were evaluated, and their performance was compared using Accuracy, Precision, Recall, F1-score and AUC-ROC.



Gaussian Naive Bayes was selected as the final model because it achieved the highest recall of \*\*83.96%\*\*, making it suitable for a recall-focused customer retention strategy. SVM achieved the strongest results in accuracy, precision, F1-score and AUC-ROC.



The analysis also highlighted important churn-related factors, including contract type, customer tenure and monthly charges.



Overall, this project demonstrates practical skills in data preprocessing, feature engineering, exploratory data analysis, supervised machine learning, model evaluation, error analysis and business interpretation.



\---



\## 👨‍💻 20. Author



\*\*Author:\*\* Keval Rampariya



\*\*GitHub:\*\* https://github.com/kevalrampariyakeval-web

\*\*LinkedIn:\*\* https://www.linkedin.com/in/keval-rampariya-147607315/



\---



<div align="center">



\### ⭐ Thank You for Visiting!



If you find this project useful, consider giving it a star!



\*\*Made with ❤️ using Python and Machine Learning.\*\*



</div>

