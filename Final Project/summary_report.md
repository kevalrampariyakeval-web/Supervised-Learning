# Telco Customer Churn Prediction -- Summary Report

## 1. Project Overview

The objective of this project is to predict customer churn using
supervised machine learning techniques. The IBM Telco Customer Churn
dataset contains 7,043 customer records and 21 original features. The
target variable is `Churn`, which indicates whether a customer has left
the company.

The dataset contains 1,869 churn customers (26.54%) and 5,174 non-churn
customers (73.46%). This project uses machine learning models to
identify customers who are likely to leave the company.

## 2. Data Preprocessing and Feature Engineering

The dataset was cleaned and prepared before model training. The
`customerID` column was removed because it does not contribute to
prediction. The `TotalCharges` column was converted into numeric format,
and missing values were handled.

Feature engineering was performed to create useful features such as
`tenure_group`, `num_services`, and `AutoPay`. Binary encoding, one-hot
encoding, and ordinal encoding were applied to categorical variables.
Numerical features were scaled where required.

The dataset was divided into training and testing sets. SMOTE was used
on the training data to address class imbalance and improve the model's
ability to identify churn customers.

## 3. Model Performance Comparison

Four supervised machine learning algorithms were trained and evaluated.

  Model                      Accuracy    Precision   Recall     F1-Score      ROC-AUC
  ---------------------- ------------ ------------ -------- ------------ ------------
  KNN                          69.83%       45.49%   69.23%       54.91%       76.35%
  Gaussian Naive Bayes         71.82%       48.23%   83.96%       61.27%       82.29%
  SVM                      **75.23%**   **52.24%**   78.07%   **62.59%**   **82.68%**
  Decision Tree                74.59%       51.40%   78.34%       62.08%       81.62%

### Model Analysis

-   **KNN:** Achieved the lowest overall performance among the four
    models.
-   **Gaussian Naive Bayes:** Achieved the highest recall of 83.96%,
    making it useful for identifying more potential churn customers.
    However, Naive Bayes relies on a conditional independence assumption
    between features.
-   **SVM:** Achieved the highest accuracy, precision, F1-score, and
    ROC-AUC. It provides the best overall balance among the evaluated
    models.
-   **Decision Tree:** Provided good recall and interpretability but
    performed slightly below SVM overall.

## 4. Top 10 Feature Importance (SVM)

Permutation Importance with Recall scoring was used to identify the
features that influence the SVM model's recall.

    Rank Feature                            Importance
  ------ -------------------------------- ------------
       1 tenure                                 0.1385
       2 MonthlyCharges                         0.0556
       3 TotalCharges                           0.0476
       4 num_services                           0.0278
       5 Contract_Month-to-month                0.0176
       6 PhoneService                           0.0096
       7 MultipleLines_No phone service         0.0096
       8 Contract_Two year                      0.0080
       9 MultipleLines_No                       0.0064
      10 SeniorCitizen                          0.0043

The results show that `tenure` is the most influential feature for the
model's recall. MonthlyCharges, TotalCharges, and num_services are also
important. These findings suggest that customer duration, billing, and
service-related factors are useful for identifying customers at risk of
leaving.

*Note: Permutation importance measures the decrease in model recall when
a feature is shuffled. It does not establish a causal relationship.*

## 5. Business Recommendation

Based on the evaluation results, SVM is recommended as the best overall
model because it achieved the highest accuracy (75.23%), F1-score
(62.59%), and ROC-AUC (82.68%).

The company can use this model to identify customers who may leave and
take preventive actions, such as offering discounts, improving customer
support, and providing suitable subscription plans.

If the business gives the highest priority to identifying as many churn
customers as possible, Gaussian Naive Bayes may also be considered
because it achieved the highest recall (83.96%).

## 6. Limitations and Future Scope

The models may produce false positive and false negative predictions.
Further improvements can include hyperparameter tuning, testing ensemble
algorithms, threshold optimization, and evaluating the models on new
customer data. The model should also be monitored regularly after
deployment.

## 7. Final Conclusion

This project demonstrates how supervised machine learning can help
predict customer churn. Four classification algorithms were evaluated
using accuracy, precision, recall, F1-score, and ROC-AUC.

Among the tested models, SVM delivered the best overall performance. The
feature importance analysis identified tenure, MonthlyCharges, and
TotalCharges as the leading features for recall-based prediction.

Overall, this project provides a useful foundation for customer
retention strategies and data-driven business decisions.
