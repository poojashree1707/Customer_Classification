## Telco Customer Churn Prediction Using Logistic Regression

### Project Overview

This project focuses on predicting customer churn using Machine Learning. It uses the Telco Customer Churn dataset to identify whether a customer is likely to leave a telecom service provider.

A Logistic Regression model is trained using customer information such as tenure, monthly charges, total charges, senior citizen status, partner status, and dependent status.

### Objectives

- Analyze customer data using Pandas and NumPy.
- Perform data preprocessing and cleaning.
- Convert categorical variables into numerical values.
- Split the dataset into training and testing sets.
- Build a Logistic Regression classification model.
- Evaluate model performance using accuracy score.

### Dataset

**Dataset Name:** WA_Fn-UseC_-Telco-Customer-Churn.csv

**Dataset:** https://www.kaggle.com/datasets/blastchar/telco-customer-churn

The dataset contains:
- 7,043 customer records
- 21 columns

### Features Used

| Feature | Description |
|---|---|
| tenure | Number of months the customer has stayed |
| MonthlyCharges | Monthly amount charged |
| TotalCharges | Total amount charged |
| SeniorCitizen | Whether the customer is a senior citizen |
| Partner | Whether the customer has a partner |
| Dependents | Whether the customer has dependents |

**Target Variable:** Churn

- Yes – Customer has left the service.
- No – Customer continues using the service.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Logistic Regression
- Label Encoding
- Matplotlib (optional, not used in the current implementation)

## Project Structure

```text
Telco-Customer-Churn-Prediction/
│
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── churn_prediction.py
└── README.md
```

## Key Learnings

- Understanding customer churn prediction.
- Working with real-world datasets.
- Data cleaning and preprocessing.
- Handling categorical variables.
- Implementing Logistic Regression.
- Training and testing Machine Learning models.
- Evaluating classification model accuracy.

## Conclusion

This project demonstrates how Machine Learning can be used to predict customer churn in the telecommunications industry. By implementing Logistic Regression, the model achieved 80.62% accuracy on the test dataset.

This project provided practical experience in data preprocessing, classification, model training, and evaluation using Python and Scikit-learn.
