# 📊 Customer Churn Prediction

An end-to-end machine learning project that analyzes customer behavior and predicts whether a customer is likely to churn.

## 🎯 Project Overview

Customer churn is a major challenge for businesses. Identifying customers who are likely to leave can help companies take proactive measures and improve customer retention.

This project analyzes customer demographics, services, account details, and billing information to understand churn patterns and build machine learning models for customer churn prediction.

## 📂 Dataset

The dataset used in this project is the **Telco Customer Churn dataset**, containing information about 7,043 customers and 21 features.

📌 **Dataset:** [Telco Customer Churn Dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)


## 📓 Project Notebooks

Each notebook has saved outputs and can run independently. Follow the links in order to explore the full analysis.

| Notebook | What it covers |
|---|---|
| [01 · Exploratory Data Analysis](notebooks/01_eda.ipynb) | Missing charges, service categories, customer groups and churn patterns |
| [02 · Feature Engineering](notebooks/02_feature_engineering.ipynb) | Statistical tests, effect sizes, encoding, feature selection and scaling |
| [03 · Model Training](notebooks/03_model_training.ipynb) | Five classifiers compared using full and reduced feature sets |
| [04 · Evaluation](notebooks/04_evaluation.ipynb) | Logistic regression, classification report, confusion matrix and ROC curve |

To run locally, install the dependencies with `python -m pip install -r requirements.txt`. Download the dataset linked above, extract `WA_Fn-UseC_-Telco-Customer-Churn.csv` into a `data/` folder at the repository root, and open any notebook in Jupyter or VS Code. On Kaggle, attach the Telco Customer Churn dataset.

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
