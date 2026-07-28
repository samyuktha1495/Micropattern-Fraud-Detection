# Micropattern-Based Financial Fraud Detection

## Project Overview

This project presents a two-stage machine learning framework for detecting fraudulent mobile money transactions using the **PaySim synthetic financial transaction dataset**. The workflow combines extensive exploratory data analysis, feature engineering, and XGBoost-based classification to address the highly imbalanced nature of financial fraud detection.

The project identifies behavioral micropatterns within transaction histories by analyzing transaction types, temporal trends, balance inconsistencies, and account-level activity. These insights are transformed into predictive features that improve fraud detection while minimizing false positives.

A two-stage XGBoost pipeline is implemented, where the first model identifies potentially fraudulent transactions with high recall, and the second model performs high-precision classification on the flagged subset to improve overall detection performance.

---

## Model

The fraud detection framework consists of the following stages:

- Performed extensive exploratory data analysis to identify fraud patterns across transaction types, transaction amounts, time-of-day behavior, account balances, and origin/destination account activity.
- Engineered multiple behavioral and transactional features, including logarithmic amount transformation, balance-based features, temporal features, transaction frequency, and account-level statistics.
- Developed a two-stage XGBoost classification pipeline specifically designed for highly imbalanced fraud detection.
  - **Stage 1:** High-recall XGBoost model to identify suspicious transactions.
  - **Stage 2:** High-precision XGBoost model trained only on transactions flagged during Stage 1 to reduce false positives.
- Evaluated model performance using **Precision, Recall, F1-score, ROC-AUC, PR-AUC, and Confusion Matrix**.

---

## Key Findings

The exploratory analysis revealed several important fraud micropatterns:

- Nearly all fraudulent transactions occurred in **TRANSFER** and **CASH_OUT** transaction types.
- Fraud frequency increased significantly for high-value transactions.
- Fraudulent activity peaked during early morning hours (approximately **3 AM – 6 AM**).
- Fraudulent transactions frequently exhibited abnormal balance updates and destination account inconsistencies.
- Destination account behavior provided stronger fraud indicators than origin account activity.

---

## Results

The proposed two-stage XGBoost framework demonstrated strong performance for fraud detection on a highly imbalanced financial transaction dataset.

### Stage 1: Fraud Screening Model

- **Accuracy:** 95.06%
- **ROC-AUC:** 0.9621
- **Average Precision:** 0.5988
- **Fraud Recall:** 87.89%

Successfully identified the majority of fraudulent transactions while reducing missed fraud cases.

### Stage 2: High-Precision Refinement Model

The second-stage model was trained only on transactions flagged by Stage 1, reducing the dataset from **554,082** transactions to **182,606** suspicious transactions.

- **Accuracy:** 99.73%
- **ROC-AUC:** 0.9959
- **Average Precision:** 0.9015
- **Precision:** 99.09%
- **Recall:** 69.59%
- **F1-Score:** 81.76%

The staged classification strategy significantly reduced false positives while maintaining high fraud detection capability, making the framework suitable for practical financial fraud screening applications.

---

## Confusion Matrix

![Confusion Matrix](Confusion%20matrix.png)
