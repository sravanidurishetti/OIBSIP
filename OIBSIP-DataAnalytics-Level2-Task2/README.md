# OIBSIP Level 2 - Task 2: Wine Quality Prediction

## Objective
To predict wine quality categories using machine learning classification models based on physicochemical properties.

## Dataset
- Dataset: Red Wine Quality Dataset
- Total Records: 1599
- Total Columns: 12
- Target: Wine Quality

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Data Analysis
- Dataset inspection
- Missing value analysis
- Quality score distribution
- Correlation heatmap
- Chemical feature distribution plots
- Class imbalance analysis

## Feature Engineering
Wine quality scores were grouped into three categories:
- Low: Scores 3 and 4
- Medium: Scores 5 and 6
- High: Scores 7 and 8

## Machine Learning Models
Three classification models were trained:
1. Random Forest
2. SGD Classifier
3. Support Vector Classifier (SVC)

## Model Accuracy

| Model | Accuracy |
|---|---:|
| Random Forest | 86.56% |
| SGD Classifier | 82.50% |
| SVC | 84.38% |

## Conclusion
Random Forest achieved the highest accuracy of 86.56% among the three models. However, class imbalance affected the prediction of minority classes.

This project demonstrates how machine learning can be used to classify wine quality based on chemical properties.
