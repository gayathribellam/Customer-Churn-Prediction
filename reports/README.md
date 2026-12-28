# Churn model results

[← Project overview](../README.md)

The [model comparison](../notebooks/03_model_training.ipynb) tests logistic regression, a decision tree, K-nearest neighbors, a support vector machine and a random forest. The reduced feature set leaves out `gender` and `PhoneService`, which showed little association with churn.

## Logistic regression on the reduced feature set

| Metric | Score |
|--------|------:|
| Accuracy | 80.6% |
| Precision | 65.9% |
| Recall | 55.9% |
| F1 Score | 0.605 |
| ROC-AUC | 0.842 |

![Confusion matrix for the 1,409 test customers](figures/confusion-matrix.png)

- Of 317 customers flagged for outreach, 209 left and 108 stayed.
- Of 1,092 customers the model expected to stay, 165 left and 927 stayed.

The [evaluation notebook](../notebooks/04_evaluation.ipynb) includes the ROC curve. The comparison and final report reuse the same split, and exploratory feature choices drew on the wider dataset. A useful next test would reserve a fresh sample, tune the decision threshold on validation data and measure how many extra calls each additional detected churner costs.

The images in [figures](figures/) come from notebooks 01 and 04.
