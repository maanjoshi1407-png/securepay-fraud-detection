# SecurePay Fraud Detection

## Project Overview

SecurePay Fraud Detection is a machine learning project that detects fraudulent credit card transactions using anomaly detection algorithms.
The system analyzes transaction patterns and identifies unusual behavior that may indicate fraud.

This project demonstrates how machine learning can be applied to financial transaction data to improve security and detect suspicious activities.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Machine Learning Models

The following anomaly detection models were used:

### 1. Isolation Forest

Isolation Forest isolates anomalies instead of profiling normal data points.
It works efficiently on high-dimensional datasets and is widely used for fraud detection.

### 2. Local Outlier Factor (LOF)

Local Outlier Factor identifies anomalies by measuring the local density deviation of a given data point with respect to its neighbors.

---

## Dataset

This project uses the **Credit Card Fraud Detection dataset** which contains transactions made by European cardholders.

Dataset details:

* Total Transactions: **284,807**
* Fraudulent Transactions: **492**

Dataset Source:
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

Note:
The dataset is not included in this repository due to GitHub file size limits.

---

## Project Structure

securepay-fraud-detection

DATA – Dataset folder (local use)
NOTEBOOK – Jupyter notebook for fraud detection model
REPORT – Project report and exported HTML file

---

## Features

* Data preprocessing and feature scaling
* Fraud vs Normal transaction visualization
* Anomaly detection using Isolation Forest
* Outlier detection using Local Outlier Factor
* PCA visualization of fraud patterns
* Model evaluation using classification metrics

---

## Results

The implemented models successfully identified fraudulent transactions by detecting abnormal transaction patterns within the dataset.

The project demonstrates how anomaly detection algorithms can help financial institutions detect potential fraud and improve transaction security.

---

## Conclusion

Machine learning techniques such as Isolation Forest and Local Outlier Factor can effectively detect anomalies in financial transaction datasets.
This approach can assist banks and financial systems in identifying suspicious transactions and preventing fraud.

---

## Author

MAAN JOSHI
B.Tech Artificial Intelligence & Machine Learning
Karnavati University
