# Credit Card Fraud Detection

## Overview
Machine learning project to detect fraudulent credit card transactions using a dataset of 284,807 transactions where only 0.17% are fraud.

## Problem
Highly imbalanced dataset — 99.83% legitimate vs 0.17% fraud. A naive model would ignore fraud entirely.

## Solution
- Used SMOTE to balance the training data
- Trained and compared 3 models: Logistic Regression, Random Forest, XGBoost
- Evaluated using ROC-AUC, Precision, Recall and F1-Score

## Results
| Model | ROC-AUC | Fraud Precision | Fraud Recall |
|-------|---------|-----------------|--------------|
| Logistic Regression | 0.9700 | 0.06 | 0.92 |
| Random Forest | 0.9753 | 0.87 | 0.83 |
| XGBoost | 0.9753 | 0.69 | 0.87 |

**Best model: Random Forest** — best balance of precision and recall.

## Tools
Python, Pandas, Scikit-learn, XGBoost, Imbalanced-learn, Matplotlib, Seaborn

## Dataset
[Kaggle Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
