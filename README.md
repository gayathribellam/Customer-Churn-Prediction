# Customer Churn Prediction

Which telecom customers are likely to leave? I explored 7,043 customer records and compared five classifiers to see how well they identify churn.

**[Explore the data](notebooks/01_eda.ipynb)** · [All four notebooks](notebooks/) · [Model results](reports/) · [Get the dataset](data/)

## Does contract length tell the whole story?

Compare customers who stayed and left **within each contract type**. The boxes show the middle half of each group’s time with the company. To compare how often customers leave, use the churn rates in the [exploratory analysis](notebooks/01_eda.ipynb).

![Tenure in months by contract and churn status](reports/figures/tenure-by-contract.png)

## How many customers did the model miss?

Logistic regression reached **80.6% accuracy** on 1,409 customers. Of the 374 who left, the model flagged 209 and missed 165. That makes recall an important measure for a retention team deciding whom to contact.

[Inspect the confusion matrix](reports/) · [Open the evaluation notebook](notebooks/04_evaluation.ipynb)

## Follow the project

| Question | Where to look |
|---|---|
| Where do I put the Kaggle CSV? | [Data setup](data/) |
| How were missing charges and service categories handled? | [01 · Data exploration](notebooks/01_eda.ipynb) |
| Which variables were kept? | [02 · Feature engineering](notebooks/02_feature_engineering.ipynb) |
| Did removing two variables change the scores? | [03 · Model comparison](notebooks/03_model_training.ipynb) |
| What do the errors mean? | [04 · Evaluation](notebooks/04_evaluation.ipynb) |

## Run locally

Follow the [data setup](data/), then run these commands from the repository root in a Python virtual environment.

```bash
python -m pip install -r requirements.txt jupyterlab
python -m jupyter lab
```

Open any file in [notebooks](notebooks/). Each runs independently. The saved charts and tables are also visible on GitHub without installing Python.
