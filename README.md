# Customer Churn Analysis and Prediction

A machine-learning project that analyzes customer behavior and predicts whether a telecommunications customer will churn.

## Overview

The notebook performs exploratory data analysis, preprocesses the Telco Customer Churn dataset, trains several classification models, and compares their performance using accuracy, F1 score, classification reports, and confusion matrices.

## Dataset

The project uses `Telco-Customer-Churn.csv`, containing customer demographics, account information, service subscriptions, billing details, and the target column `Churn`.

The `customerID` column is removed before model training. `TotalCharges` is converted to numeric and missing values are replaced with the median.

## Models

The following classifiers are trained and evaluated:

- Random Forest
- XGBoost
- CatBoost
- LightGBM

## Project Workflow

1. Load and inspect the dataset.
2. Analyze the churn distribution.
3. Convert `TotalCharges` to a numeric type.
4. Encode categorical features with `LabelEncoder`.
5. Split the data into training and test sets.
6. Standardize numerical features with `StandardScaler`.
7. Train and compare four classification models.
8. Evaluate predictions with accuracy, F1 score, classification reports, and confusion matrices.

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- NumPy
- pandas
- Matplotlib
- seaborn
- scikit-learn
- XGBoost
- CatBoost
- LightGBM

## Installation

Create and activate a virtual environment, then install the required packages:

```bash
python -m venv .venv
source .venv/bin/activate
pip install numpy pandas matplotlib seaborn scikit-learn xgboost catboost lightgbm jupyter
```

## Usage

From the project directory, start Jupyter:

```bash
jupyter notebook
```

Open `Customer_Churn_Analysis_Prediction_.ipynb` and run the cells in order.

## Project Structure

```text
.
├── Customer_Churn_Analysis_Prediction_.ipynb
├── Telco-Customer-Churn.csv
└── README.md
```

## Results

The notebook reports:

- Accuracy for each model
- F1 score for each model
- Precision, recall, and F1 score per churn class
- Confusion matrices for visual comparison

## Data Source

This project uses the IBM Telco Customer Churn dataset. The CSV file is included in the project directory.
