<div align="center">

# 📩 Message Intelligence

### Smart Spam Detection using Machine Learning

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

Predicts whether a message is **Legitimate (0)** or **Spam (1)** using KNN, SVM and Gaussian Naive Bayes.

[Dataset](#-dataset) • [Workflow](#-workflow) • [Results](#-key-results) • [How to Run](#-how-to-run)

</div>

---

<div align="center">

| 📨 Messages | 🔢 Features | 🤖 Models | 🎯 Test Accuracy |
|:---:|:---:|:---:|:---:|
| **5,200** | **12** | **4** | **100%*** |

<sub>*See the caution note under Results before relying on this score.</sub>

</div>

---

## 📁 Project Structure

```text
📦 message-intelligence
 ┣ 📓 Message_Inteligence_1.ipynb          # Full workflow
 ┣ 🗃️ Message_Intelligence_Dataset.csv   # Input data
 ┣ 📄 Model_Evaluation_Metrics.csv       # Output: metrics table
 ┣ 📊 Model_Comparison.png               # Output: comparison chart
 ┣ 🖼️ *_Confusion_Matrix.png             # Output: 4 matrices
 ┗ 📘 README.md
```

---

## 💾 Dataset

- **Rows:** 5,200, with no duplicates
- **Target:** `spam_label`
- **Features (12):**

| Group | Columns |
|---|---|
| Message content | `message_length`, `word_count`, `num_urls`, `num_digits`, `num_special_chars` |
| Keywords | `spam_keyword_score`, `legit_keyword_score` |
| Sender | `sender_activity_score`, `sender_account_age_days`, `messages_sent_last_24h` |
| Time | `hour_of_day`, `day_of_week` |

- `message_id`, `message_text` and `timestamp` are excluded from the features.
- Missing values: `sender_activity_score` (106), `sender_account_age_days` (113), `messages_sent_last_24h` (162).

---

## 🔄 Workflow

```mermaid
flowchart LR
    A[📂 Load Data] --> B[🧹 Impute] --> C[📏 Scale] --> D[✂️ Split 80/20]
    D --> E[KNN]
    D --> F[SVM]
    D --> G[Naive Bayes]
    E --> H[📊 Evaluate]
    F --> H
    G --> H
```

---

## 🧪 Methodology

- **Missing values:** median imputation (`SimpleImputer`)
- **Scaling:** `StandardScaler`
- **Split:** 80% train (4,160) / 20% test (1,040), stratified, `random_state=42`
- **Metrics:** Accuracy, Precision, Recall, F1 Score and confusion matrix

---

## 📚 Topics Covered

| Topic | Work done |
|---|---|
| Preparation | Data exploration, features/target, imputation, scaling, split |
| KNN | K values 3 to 15, Euclidean/Manhattan/Minkowski distances, misclassification check |
| SVM | Linear and RBF kernels, support vectors, decision boundary scores |
| Naive Bayes | Conditional probabilities, posterior probability, manual vs model comparison |
| Evaluation | Model comparison table, chart, confusion matrices |

---

## 🏆 Key Results

### Model comparison (test set)

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---|---|---|---|
| KNN (K=5) | 1.00 | 1.00 | 1.00 | 1.00 |
| Linear SVM | 1.00 | 1.00 | 1.00 | 1.00 |
| RBF SVM | 1.00 | 1.00 | 1.00 | 1.00 |
| Naive Bayes | 1.00 | 1.00 | 1.00 | 1.00 |

### KNN tuning

| K | 3 | 5 | 7 | 9 | 11 | 15 |
|---|---|---|---|---|---|---|
| Accuracy | 100% | 100% | 99.90% | 99.90% | 99.90% | 99.90% |

All three distance metrics give 100% accuracy at K=5.

### Conclusions
- **Best model:** all four models are tied on the test set. The notebook names KNN only because it is listed first.
- **Separability:** Linear SVM needs only 10 support vectors (5 per class), so the classes are very easy to separate.

> [!WARNING]
> Perfect scores are unusual. The data may be synthetic, or a feature may directly reveal the label.

---

## 🚀 How to Run

### 1. Install requirements
```bash
pip install numpy pandas scipy scikit-learn matplotlib jupyter
```

### 2. Run the notebook
```bash
jupyter notebook Message_Inteligence_1.ipynb
```
Keep `Message_Intelligence_Dataset.csv` in the same folder and run the cells top to bottom.

> [!IMPORTANT]
> `train_test_split` is imported only in the last cell. Move `from sklearn.model_selection import train_test_split` to the first cell before using **Run All**, or the split cell will fail in a fresh session.

---

## 📝 Notes

- The imputer and scaler are fitted before the train-test split. Using a `Pipeline` would avoid this data leakage.
- Minkowski distance with the default `p=2` is the same as Euclidean.

---

## 🔮 Future Work

- [ ] Fix data leakage with a `Pipeline`
- [ ] Add cross-validation
- [ ] Check which features drive the perfect score
- [ ] Use `message_text` with TF-IDF

---

## 🛠️ Tech Stack

Python · NumPy · Pandas · SciPy · scikit-learn · Matplotlib

---

<div align="center">

[⬆ Back to top](#-message-intelligence)

⭐ **If you found this project useful, give it a star!** ⭐

</div>
