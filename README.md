# Wine Quality Prediction Using Machine Learning

## Project Overview

This project analyzes the physicochemical properties of red and white wines to identify key predictors of wine quality and evaluate the performance of various machine learning models.

## Dataset

- **Source:** [UCI Wine Quality Dataset](https://archive.ics.uci.edu/dataset/186/wine+quality)
- **Original observations:** 6,497
- **Cleaned observations:** 5,320
- **Input features:** 12
- **Target:** Low/Medium Quality (≤6) and High Quality (≥7)

## Methodology

- Data Cleaning and Exploratory Data Analysis (EDA)
- Clustering and Principal Component Analysis (PCA)
- Naive Bayes and Decision Trees
- Linear and Logistic Regression
- AdaBoost, Gradient Boosting, and XGBoost
- Hyperparameter Tuning, Cross-Validation, and Early Stopping
- Model Evaluation and Feature Importance Analysis

## Key Results

| Classification Model | Test Accuracy |
|---|---:|
| XGBoost | **84.30%** |
| Gradient Boosting | 83.74% |
| Decision Tree (Gini) | 82.61% |
| AdaBoost | 81.39% |
| Logistic Regression | 81.02% |
| Naive Bayes | 81.02% |

## Key Findings

- XGBoost achieved the highest test accuracy (84.30%) and balanced accuracy (65.87%).
- Alcohol, volatile acidity, and sulphates emerged as the most important predictors in XGBoost.
- Class imbalance remains a challenge in identifying high-quality wines, highlighting the importance of evaluating recall and balanced accuracy alongside overall accuracy.

## Project Website

[Wine Quality Prediction – Complete Analysis and Results](https://wine-quality-prediction.base44.app)
