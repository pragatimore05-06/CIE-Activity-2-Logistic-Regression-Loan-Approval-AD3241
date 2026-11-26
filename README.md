# Activity 2: Loan Approval Prediction Using Logistic Regression

## Project Overview

This project focuses on predicting loan approval status using **Logistic Regression**, a supervised machine learning classification algorithm.

The Loan Prediction Dataset is used to classify loan applications into two categories:

- **Y (1):** Loan Approved
- **N (0):** Loan Rejected

The model uses applicant information such as income, loan amount, credit history, education, employment status and property area to predict the historical loan approval status.

## Dataset Information

- **Dataset Name:** Loan Prediction Dataset
- **File Name:** `train.csv`
- **Number of Records:** 614
- **Number of Columns:** 13
- **Target Variable:** `Loan_Status`
- **Dataset Source:** [Kaggle – Loan Prediction Dataset](https://www.kaggle.com/datasets/ninzaami/loan-predication)

### Input Features

| Feature | Description |
|---|---|
| Gender | Applicant's gender |
| Married | Marital status |
| Dependents | Number of dependents |
| Education | Education qualification |
| Self_Employed | Employment status |
| ApplicantIncome | Applicant's income |
| CoapplicantIncome | Co-applicant's income |
| LoanAmount | Requested loan amount |
| Loan_Amount_Term | Loan repayment term |
| Credit_History | Credit history information |
| Property_Area | Property location category |

**Target Variable:** `Loan_Status`

- Y = Approved
- N = Rejected

`Loan_ID` is removed because it is only an identification column.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. Import required Python libraries.
2. Load the Loan Prediction dataset.
3. Explore the dataset using head(), info(), describe() and missing-value analysis.
4. Clean the data and remove duplicate records.
5. Convert the target variable into numerical values (Y = 1, N = 0).
6. Separate input features and target variable.
7. Visualize loan approval status, education and income relationships.
8. Handle missing values using median and mode imputation.
9. Apply StandardScaler to numerical features.
10. Apply OneHotEncoder to categorical features.
11. Split the dataset into 80% training and 20% testing data.
12. Train the Logistic Regression model.
13. Predict loan approval status.
14. Evaluate the model using classification metrics.
15. Visualize the confusion matrix and ROC curve.
16. Compare classification thresholds (0.3, 0.5 and 0.7).
17. Compare Logistic Regression with a baseline model.
18. Visualize the sigmoid function.
19. Display model coefficients.
20. Predict the loan status of a new applicant.

## Model Evaluation

The model is evaluated using the following classification metrics:

- Accuracy
- Precision
- Recall
- Specificity
- F1 Score
- ROC-AUC Score
- Confusion Matrix
- Classification Report

### Model Results

Update this table with the actual values obtained after running your notebook.

| Evaluation Metric | Result |
|---|---|
| Accuracy |86.18 % |
| Precision | 0.84 |
| Recall | 0.9882 |
| F1 Score | 0.9081t |
| ROC-AUC Score |0.8523 |

## Visualizations

The project includes:

- Loan Approval Status Count Plot
- Education vs Loan Approval Plot
- Applicant Income vs Loan Amount Plot
- Confusion Matrix
- ROC Curve
- Sigmoid Function

## New Applicant Prediction

The trained model accepts a new applicant's details and predicts:

- Loan Approved
- Loan Rejected

It also displays the predicted loan approval probability.

## Conclusion

The Loan Approval Prediction project demonstrates the implementation of Logistic Regression for a binary classification problem. Data preprocessing, feature encoding, feature scaling, model training and evaluation are performed using Python and Scikit-learn.

The model predicts historical loan approval status based on applicant information. This project helps understand the practical application of classification algorithms in machine learning.

## Repository Contents

- `train.csv` – Dataset file (include only if redistribution is permitted).
- `Activity_2_Loan_Approval.ipynb` – Complete Python implementation.
- `README.md` – Project documentation.

## Faculty Reference

GitHub: [https://github.com/complexiota](https://github.com/complexiota)

---

**Activity:** CIE Activity 2  
**Topic:** Loan Approval Prediction Using Logistic Regression  
**Domain:** Machine Learning – Classification
