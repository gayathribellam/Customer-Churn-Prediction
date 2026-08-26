# 📊 Customer Churn Prediction

An end-to-end machine learning project that analyzes customer behavior and predicts whether a customer is likely to churn.

## 🎯 Project Overview

Customer churn is a major challenge for businesses. Identifying customers who are likely to leave can help companies take proactive measures and improve customer retention.

This project analyzes customer demographics, services, account details, and billing information to understand churn patterns and build machine learning models for customer churn prediction.

## 📂 Dataset

The dataset used in this project is the **Telco Customer Churn dataset**, containing information about 7,043 customers and 21 features.

📌 **Dataset:** [Telco Customer Churn Dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)


## 🔄 Project Workflow

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Statistical Feature Analysis
- Feature Selection
- Data Preprocessing
- Model Training and Comparison
- Final Model Evaluation

## 🤖 Models Evaluated

The following classification models were trained and evaluated:

- Logistic Regression
- Decision Tree
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Random Forest

## 📊 Evaluation Metrics

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

## 🏆 Results

Logistic Regression achieved the strongest overall performance:

| Metric | Score |
|--------|------:|
| Accuracy | 80.6% |
| Precision | 65.9% |
| Recall | 55.9% |
| F1 Score | 0.605 |
| ROC-AUC | 0.842 |

## 💡 Key Insights

- Customer churn is strongly associated with factors such as contract type, internet service, payment method, tenure, and monthly charges.
- `gender` and `PhoneService` showed little association with churn.
- Removing these features had minimal impact on model performance.
- Logistic Regression provided the best overall balance between predictive performance and model simplicity.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn

## 🚀 Future Improvements

- Hyperparameter tuning
- Additional feature engineering
- Handling class imbalance
- Classification threshold optimization
- Testing additional ensemble and boosting models

---

⭐ If you found this project useful, feel free to star the repository!
