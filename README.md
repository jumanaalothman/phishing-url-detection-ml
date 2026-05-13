# Phishing URL Detection Using Machine Learning

## Overview
This project applies machine learning techniques to detect phishing and legitimate URLs based on URL-related features. The goal is to build and compare classification models that can identify phishing websites accurately.

## Dataset
The dataset was obtained from Kaggle and contains 10,000 URL instances and 50 columns. The features represent URL structure, domain information, hyperlinks, forms, and HTML-related characteristics. The target column is `CLASS_LABEL`, which indicates whether a URL is phishing or legitimate.

## Technologies Used
- Python
- Machine Learning
- Data Mining
- Scikit-learn
- XGBoost
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Models Used
- Support Vector Machine (SVM)
- Random Forest
- XGBoost

## Methodology
- Loaded and inspected the dataset
- Checked for missing values and duplicate rows
- Removed non-predictive columns such as the ID column
- Separated the input features from the target column
- Split the dataset into training and testing sets using an 80:20 ratio
- Applied feature scaling using StandardScaler for the SVM model
- Trained and compared SVM, Random Forest, and XGBoost models
- Evaluated model performance using accuracy, precision, recall, F1-score, and AUC

## Results
Random Forest achieved the highest accuracy of 98.55%, followed by XGBoost with 98.45% accuracy. SVM also achieved strong performance with 96.90% accuracy.

## Key Findings
- Ensemble models achieved the best performance on this dataset.
- Random Forest produced the highest accuracy and AUC.
- XGBoost achieved very strong recall, making it effective for detecting phishing cases.
- URL-based features such as redirects, domain mismatch, hyperlinks, and URL structure were useful for distinguishing phishing and legitimate URLs.

## What I Learned
- How to apply supervised machine learning to a cybersecurity problem
- How to preprocess structured datasets
- How to train and compare multiple classification models
- How to evaluate models using accuracy, precision, recall, F1-score, and AUC
- How URL-based features can help detect phishing websites# phishing-url-detection-ml
Machine learning project for detecting phishing URLs using SVM, Random Forest, and XGBoost.
