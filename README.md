# Credit Risk Prediction

## Project Overview

This project develops a machine learning classification model to predict whether a credit card customer is likely to default on their payment in the following month.

The goal is to identify patterns associated with customer default and demonstrate how machine learning can support credit risk assessment.

## Business Problem

Financial institutions face the risk of customers failing to make required payments. Identifying customers who may be at risk of default can help institutions improve risk monitoring and make better-informed decisions.

This project uses historical customer information to build a model that predicts the likelihood of default.

## Dataset

- **Dataset:** Default of Credit Card Clients
- **Source:** UCI Machine Learning Repository
- **Location:** Taiwan
- **Records:** 30,000
- **Original Features:** 23
- **Target Variable:** `default payment next month`

Target interpretation:
- `0` — Did not default
- `1` — Defaulted

Dataset source: https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients

## Methodology

The project followed these stages:

1. Data loading and inspection
2. Data quality checks
3. Exploratory data analysis
4. Feature preparation
5. Stratified training, validation and test splitting
6. Data preprocessing using a Scikit-learn pipeline
7. Model training and comparison
8. Cross-validation
9. Hyperparameter tuning
10. Final model evaluation
11. Model interpretation and documentation

## Machine Learning Algorithms

Four classification approaches were compared:

- Logistic Regression
- Balanced Logistic Regression
- Random Forest
- Gradient Boosting

Balanced Logistic Regression was selected based on its validation performance, particularly its balanced accuracy, recall and F1-score.

Hyperparameter tuning selected `C = 1`.

## Final Model Performance

The final model was evaluated on a separate test dataset containing 3,000 records.

| Metric | Result |
|---|---:|
| Accuracy | 78.00% |
| Balanced Accuracy | 72.43% |
| Precision | 50.18% |
| Recall | 62.44% |
| F1-score | 55.65% |

### Confusion Matrix

| | Predicted No Default | Predicted Default |
|---|---:|---:|
| Actual No Default | 1,926 | 411 |
| Actual Default | 249 | 414 |

The model identified 414 customers who defaulted, while missing 249 actual defaults. It also incorrectly flagged 411 customers who did not default.

## Key Findings

Repayment-status variables appeared prominently among the model's strongest coefficients. This suggests that historical repayment behaviour provides useful predictive information.

These are model associations and should not be interpreted as proof of causation.

## Model Artifact

The trained model was saved using Joblib:

`models/credit_risk_model.joblib`

The saved pipeline includes the preprocessing steps and trained classifier.

## Limitations

- The dataset represents credit card clients in Taiwan and dates from 2005.
- Its findings may not generalize to present-day financial institutions or other countries, including Nigeria.
- The model makes imperfect predictions and produces both false positives and false negatives.
- A full fairness assessment and real-world deployment evaluation have not been completed.

## Responsible Use

This model is intended for educational purposes and as a demonstration of credit risk analysis.

It should support further assessment rather than automatically approving or rejecting customers. Human review and additional evidence are necessary before real-world decisions.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook
- Joblib

## Project Structure

```text
Credit_Risk_Prediction/
│
├── Data/
│   └── raw/
│
├── models/
│   └── credit_risk_model.joblib
│
├── reports/
│   └── model_card.md
│
├── credit_risk_analysis.ipynb
├── README.md
└── requirements.txt
```

---

**Project Status:** Model development and final evaluation completed. Documentation and repository preparation in progress.