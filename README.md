📊 Customer Churn Prediction – Machine Learning Project

This project predicts customer churn (whether a customer will leave the service) using the Telco Customer Churn dataset.
It includes multiple models, class balancing techniques, and an evaluation comparing:

✔ Logistic Regression

✔ Logistic Regression with Class Weights

✔ Logistic Regression with SMOTE Oversampling

The goal is to identify customers likely to churn so a company can take action and prevent revenue loss.

📁 Project Structure
customer-churn-prediction/
│── data/
│   └── telco_churn.csv
│
│── notebooks/
│   └── churn_model.ipynb
│
│── requirements.txt
│── README.md
└── (optional) saved models .pkl

📦 Dataset

Dataset: Telco Customer Churn (Kaggle)
Rows: 7,032
Target Column: Churn (Yes/No → converted to 1/0)

Important Columns

gender, SeniorCitizen, Partner, Dependents

InternetService, Contract, PaymentMethod

MonthlyCharges, TotalCharges, tenure

Cleaning Steps

Converted TotalCharges to numeric

Removed rows with missing values

Converted Churn → 0/1

🔧 Technologies Used

Python

pandas, numpy

scikit-learn

matplotlib, seaborn

SMOTE (imbalanced-learn)

🚀 Project Workflow
1️⃣ Data Cleaning

Converted incorrect data types

Removed missing values

Encoded target variable

Identified numeric vs categorical features

2️⃣ Feature Engineering

One-hot encoded categorical columns

Scaled numeric features using StandardScaler

Split into train/test sets (80/20 split)

3️⃣ Models Trained
✔ 1. Logistic Regression (baseline)

Works well but struggles with imbalanced data

Good accuracy, lower churn recall

✔ 2. Logistic Regression (class_weight='balanced')

Improves recall for churn

Slightly reduces overall accuracy

✔ 3. Logistic Regression + SMOTE (oversampling)

Oversamples minority class (churn = 1)

Best balance between recall and accuracy

Most practical for business use

📊 Model Performance Comparison
Model	Accuracy	Recall (Churn)	F1-score (Churn)	Notes
Baseline Model	0.805	0.57	0.61	High accuracy, low churn detection
Balanced Model	0.726	0.79	0.61	Best recall, accuracy drops
SMOTE Model	0.743	0.72	0.60	Best overall trade-off
🏆 Final Decision

The SMOTE model is selected as the best-performing model
because it balances accuracy and recall, making it more useful for real churn prediction scenarios.

SMOTE model detects far more actual churners, which is critical for business value.