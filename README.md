# HR-Employee-Churn-Prediction

## 📋 Project Overview

This project aims to predict employee churn, a critical task in human resources management. By analyzing a dataset containing various employee metrics, the project builds and evaluates multiple classification models to identify the most significant factors leading to an employee's departure. This analysis can help organizations proactively address issues and improve employee retention.

## 📈 Methodology

1.  **Data Loading & Preprocessing**: The project begins by loading the HR dataset and performing necessary preprocessing. A `ColumnTransformer` is used to handle different data types, applying `StandardScaler` to numerical features and `OneHotEncoder` to categorical features. The pipeline also handles duplicate records in the training data, removing 3,008 duplicate rows to ensure model accuracy.
2.  **Model Pipelines**: The preprocessing steps and classifiers are integrated into `Pipeline` objects to streamline the workflow. This ensures a clean and reproducible process for each model.
3.  **Model Training & Evaluation**: Several classification models, including **Logistic Regression**, **Decision Tree**, **Random Forest**, and **XGBoost**, are trained on the data. Their performance is evaluated using **accuracy, precision, and recall scores** to determine the best-performing model for the task.
4.  **Prediction**: The best-performing model is used to make predictions on a separate test dataset.

## 📁 Repository Contents

* `Employee churn prediction.ipynb`: The main Jupyter Notebook that contains all the code for the project, including data loading, preprocessing, model pipelines, training, and evaluation.
* `HR_Dataset.csv`: The training dataset used to build the predictive models.
* `HR_Dataset_test.csv`: A separate test dataset used to evaluate the final model's performance.

## 📦 Requirements

This project requires a Python environment with the following libraries:

* `pandas`
* `numpy`
* `sklearn`
* `xgboost`
* `pickle`
