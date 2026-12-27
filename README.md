# Datheon_Machine_Learning_-_Data_Science_Internship




# TASK 1 = Multi-Class Benchmark Classification Pipeline using Logistic Regression and Decision Tree on the Iris dataset.

 Iris Flower Classification — Machine Learning

## Project Overview
This project implements a Multi-Class Classification Pipeline using the Iris flower dataset. Two machine learning algorithms are trained and evaluated to predict the species of Iris flowers based on their measurements.

## Dataset
The dataset is obtained directly from the Seaborn GitHub repository.

Dataset URL: https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv

The dataset contains:
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width
- Species (Target)

## Machine Learning Models
1. Logistic Regression
2. Decision Tree Classifier

## Project Workflow
1. Importing Python libraries
2. Loading the dataset
3. Data inspection and preprocessing
4. Exploratory Data Analysis (EDA)
5. Train-test splitting
6. Feature scaling
7. Model training
8. Model predictions
9. Model evaluation
10. Confusion matrix visualization
11. Classification report
12. Model performance comparison

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## How to Run
1. Download the Jupyter Notebook from this repository.
2. Open it using Google Colab or Jupyter Notebook.
3. Run all cells in sequence.
4. The dataset is loaded directly from its GitHub CSV URL.

## Project File
`multi_class_classification_iris.ipynb`

## Conclusion
This project demonstrates an end-to-end machine learning classification workflow, including data exploration, model development, evaluation and comparison of two classification algorithms.


# TASK 2 = Real Estate Housing Price Prediction.

# Real Estate Housing Price Prediction

## Project Overview
This project predicts median house values using the California Housing dataset and compares three regression algorithms.

## Dataset
California Housing Dataset:

https://raw.githubusercontent.com/ageron/handson-ml2/master/datasets/housing/housing.csv

## Machine Learning Models
1. Ordinary Least Squares (OLS) Linear Regression
2. Ridge Regression (L2 Regularization)
3. Lasso Regression (L1 Regularization)

## Project Workflow
1. Data loading and inspection
2. Exploratory Data Analysis
3. Missing value handling
4. Feature engineering
5. Multicollinearity analysis using VIF
6. Categorical encoding
7. Feature standardization
8. Regression model training
9. Hyperparameter tuning using GridSearchCV
10. Model evaluation
11. Actual vs Predicted visualization
12. Residual error analysis

## Evaluation Metrics
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- R-squared (R²)

## Project File
`Housing_price_prediction.ipynb`

## Technologies Used
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Statsmodels and Google Colab.


## Results
Refer to the notebook for the actual model comparison table, best hyperparameters and evaluation visualizations.


# TASK 3: Predictive Customer Churn Classification

## Project Overview

This project predicts customer churn using the IBM Telco Customer Churn dataset. Random Forest and XGBoost classification algorithms are implemented and compared.

## Dataset

**IBM Telco Customer Churn Dataset**

https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv

## Machine Learning Models

1. Random Forest Classifier
2. XGBoost Classifier

## Project Workflow

1. Data loading and inspection
2. Exploratory Data Analysis (EDA)
3. Data cleaning and preprocessing
4. Missing-value handling
5. Categorical encoding
6. Train-test splitting
7. Class imbalance analysis
8. Class weighting
9. Random Forest model training
10. XGBoost model training
11. Hyperparameter tuning using RandomizedSearchCV
12. Model evaluation and comparison
13. Confusion matrix and classification reports
14. ROC curve and ROC-AUC analysis
15. Precision-Recall curve analysis
16. Feature importance visualization
17. Final model comparison and conclusion

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Average Precision

## Technologies Used

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn and XGBoost.

## Project Notebook

`Customer_Churn_Classification.ipynb`

## Results

Refer to the notebook for the actual model performance comparison, ROC curves, classification reports and feature importance analysis.
