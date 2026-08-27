# Loan Approval Prediction using Machine Learning

## Project Overview

This project uses machine learning classification techniques to predict whether a loan application will be approved based on applicant information.

The project demonstrates a complete beginner-friendly machine learning workflow, including:

- Data exploration
- Exploratory Data Analysis (EDA)
- Data preprocessing
- Train-test split
- Categorical feature encoding
- Feature scaling
- Logistic Regression
- Random Forest Classification
- Model evaluation
- Confusion matrix
- Model comparison

## Dataset

The dataset contains 60 applicant records with the following features:

- Age
- Income
- LoanAmount
- CreditScore
- EmploymentYears
- ExistingLoans
- DebtToIncome
- Education
- HomeOwner

### Target Variable

`Approved`

- `0` = Not Approved
- `1` = Approved

The dataset is a small educational dataset created for demonstrating the machine learning workflow.

## Machine Learning Models

Two classification algorithms were evaluated:

1. Logistic Regression
2. Random Forest Classifier

## Results

| Model | Accuracy |
|---|---:|
| Logistic Regression | 91.67% |
| Random Forest | 91.67% |

Both models achieved the same accuracy on the test set.

The test set contained only 12 observations, so the results should be interpreted as an educational demonstration rather than production-level performance.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
loan-approval-prediction-ml/
│
├── data/
│   └── loan-approval.csv
│
├── notebooks/
│   └── loan_approval_prediction.ipynb
│
├── README.md
└── requirements.txt