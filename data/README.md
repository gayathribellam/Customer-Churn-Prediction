# Telco customer data

[← Project overview](../README.md)

Download the [Telco Customer Churn dataset on Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn). Extract the CSV directly into this folder.

```text
data/
    README.md
    WA_Fn-UseC_-Telco-Customer-Churn.csv
```

Check for 7,043 customer rows and 21 columns, including the identifier `customerID` and the outcome `Churn`. Keep the original column names. The [first notebook](../notebooks/01_eda.ipynb) investigates blank values in `TotalCharges`.

Git ignores this local CSV. On Kaggle, attach the dataset to the notebook instead.
