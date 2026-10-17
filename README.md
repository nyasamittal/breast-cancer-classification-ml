# Breast Cancer Classification - ML Pipeline

## Overview
End-to-end supervised learning pipeline to classify breast cancer tumors
as malignant or benign using the Wisconsin Breast Cancer dataset 
(569 samples, 30 features).

## Models Trained & Compared
| Model | Accuracy |
|---|---|
| Logistic Regression | 97.37% |
| Random Forest | 96.49% |
| kNN (k=9) | 96.49% |
| Decision Tree (tuned) | 95.61% |
| Gradient Boosting | 95.61% |

## Key Highlights
- Achieved 97.37% accuracy and 99.74% ROC-AUC using Logistic Regression
- Performed data preprocessing including missing value analysis, encoding, feature scaling, and train-test splitting
- Compared five machine learning models to evaluate performance and interpretability
- Conducted feature importance analysis, identifying concave_points_mean as the most influential predictor

## Tools & Libraries
Python · pandas · scikit-learn · Matplotlib · Seaborn · Jupyter Notebook

## Dataset
Wisconsin Breast Cancer Dataset — UCI Machine Learning Repository
