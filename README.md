# Telecom Customer Churn Analysis

CSC-487 Introduction to Data Science - Assignment 2 (Complex Computing Problem), Bahria University Karachi.

## Contents
- `churn_analysis.ipynb` - data audit, charts, Logistic Regression and KNN, evaluation, recommendation
- `ds_ASS.mp4` - demo video (about 5 minutes)
- `Churn_Report.pdf` - 4-page report
- `Telco-Customer-Churn.csv` - dataset
- `figures/` - plots used in the report
- `requirements.txt`

## Dataset
IBM Telco Customer Churn (7,043 customers, 21 columns).
Source: https://github.com/IBM/telco-customer-churn-on-icp4d

To download it again:

    curl -L -o Telco-Customer-Churn.csv https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv

## Run
    pip install -r requirements.txt
    jupyter notebook churn_analysis.ipynb

Run all cells from top to bottom. The random seed is fixed (`random_state=42`), so results are reproducible.

## Main results (test set, 1,409 customers)
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.806 | 0.657 | 0.559 | 0.604 | 0.842 |
| KNN (K=99) | 0.785 | 0.597 | 0.583 | 0.590 | 0.832 |
