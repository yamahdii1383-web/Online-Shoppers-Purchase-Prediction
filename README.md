# Online Shoppers' Purchasing Intention Prediction

## Project Overview

This project focuses on classifying and predicting purchase occurrence
in online shopping sessions using machine learning algorithms.

The objective is to identify whether an online shopping session results
in a purchase based on the visitor's behavioral and session-related data.

## Dataset

The project uses the Online Shoppers Purchasing Intention Dataset
from the UCI Machine Learning Repository.

- Dataset: Online Shoppers Purchasing Intention Dataset
- Source: UCI Machine Learning Repository
- Dataset ID: 468
- DOI: https://doi.org/10.24432/C5F88Q
- License: CC BY 4.0

### Dataset Description

- Original records: 12,330
- Records after duplicate removal: 12,205
- Input features: 17
- Target variable: Revenue
- Numerical features: 10
- Categorical features: 7

Each record represents an online shopping session.
The target variable indicates whether a purchase occurred during that session.

## Data Preprocessing

The following preprocessing steps were performed:

- Dataset inspection and exploratory data analysis
- Duplicate record identification and removal
- Missing-value examination
- Numerical feature standardization
- Categorical feature encoding using One-Hot Encoding
- Stratified train-test split (80% training and 20% testing)

A Pipeline-based approach was used to help prevent data leakage
during model training and cross-validation.

## Machine Learning Algorithms

Five classification algorithms were evaluated:

1. Decision Tree
2. K-Nearest Neighbors (KNN)
3. Random Forest
4. XGBoost
5. CatBoost

Hyperparameter tuning was performed using GridSearchCV
with 5-fold Stratified Cross-Validation.

## Model Evaluation

The models were evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

F1-score was used as the main selection metric because
the target classes are imbalanced.

## Main Results

Among the five evaluated models, CatBoost achieved
the best overall test performance.

- Accuracy: 0.9045
- F1-score: 0.6750
- ROC-AUC: 0.9350

Decision Tree achieved an F1-score of approximately 0.6712
and was the strongest model among the three required
algorithms (Decision Tree, KNN, and Random Forest).

## Additional Analysis

Additional experiments and analyses included:

- Exploratory analysis of class imbalance and its impact on model evaluation- Overfitting assessment using training and testing F1-scores
- Feature importance analysis
- Model performance comparison with and without PageValues

Removing PageValues resulted in a substantial decline
in model performance. This finding raises a potential
data leakage concern that requires further investigation.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- CatBoost
- Matplotlib
- Seaborn

## Project Files

This repository includes:

- Python source code
- Jupyter Notebook
- Dataset and processed data files
- Exploratory data analysis results
- Model evaluation results
- Final project report (PDF and Word)
- Project presentation (PowerPoint)

## Author

**Fayzeh Abdolmaleki**

M.Sc. Student in Industrial Engineering

Data Mining Course

December 2026
