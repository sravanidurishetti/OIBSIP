# Fraud Detection

## Project Overview
This project uses Machine Learning to identify fraudulent credit card transactions from a highly imbalanced dataset.

## Dataset
- Total Transactions: 284,807
- Genuine Transactions: 284,315
- Fraudulent Transactions: 492
- Fraud Percentage: 0.17%

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)

## Project Steps
1. Data Loading and Exploration
2. Class Imbalance Analysis
3. Exploratory Data Analysis
4. Data Preprocessing and Feature Scaling
5. SMOTE for Handling Imbalanced Data
6. Logistic Regression Model
7. Random Forest Model
8. Model Evaluation
9. ROC Curve Analysis
10. Feature Importance Analysis

## Model Performance

### Logistic Regression
- Precision: 5.80%
- Recall: 91.84%
- F1-Score: 10.92%
- ROC-AUC: 97.08%

### Random Forest
- Precision: 88.04%
- Recall: 82.65%
- F1-Score: 85.26%
- ROC-AUC: 96.23%

## Conclusion
Random Forest provided a better balance between precision and recall, while Logistic Regression achieved higher recall.

This project demonstrates how Machine Learning can help detect fraudulent financial transactions.

## Note
The Time column represents elapsed seconds from the first transaction, not actual clock time. Therefore, the Hour feature represents relative elapsed hours.
