**Predictive Customer Churn – Machine Learning Project**
**Project Overview**

Customer churn is one of the biggest challenges in subscription-based businesses. This project builds an end-to-end machine learning pipeline to predict which telecom customers are likely to leave the service.

The goal is to help businesses proactively identify at-risk customers and take retention actions before churn occurs.

**Business Problem**

Acquiring new customers is significantly more expensive than retaining existing ones. By predicting churn early, companies can:

Improve customer retention strategies

Reduce revenue loss

Increase customer lifetime value

Enable data-driven decision making

This project simulates a real-world telecom churn prediction use case.

**Dataset**

Dataset Name: Telco Customer Churn

Source: Kaggle

Records: ~7,000 customers

Features: 20+ demographic, service usage, and billing features

Target Variable: Churn (Yes / No)

Key feature examples:

Tenure

MonthlyCharges

TotalCharges

Contract type

Payment method

Internet service

**Technologies Used**

Python

Pandas

NumPy

Scikit-learn

Matplotlib

Seaborn

**Project Workflow**
**1️ Data Preprocessing**

Removed irrelevant columns (e.g., customerID)

Handled missing values

Converted TotalCharges to numeric

Encoded categorical variables

Standardized numerical features

**2️ Model Development**

Implemented two classification models:

Logistic Regression

Random Forest Classifier

**3️ Model Evaluation**

Evaluated performance using:

Accuracy

Precision

Recall

F1-score

Confusion Matrix

ROC Curve

AUC Score

**Results**
Model	Accuracy	ROC-AUC
Logistic Regression	~0.80	~0.84
Random Forest	~0.82	~0.86

(Note: Exact results may vary slightly due to random train-test splits.)

**🔍 Top 5 Factors Influencing Churn**

Based on Random Forest feature importance:

Contract Type

Tenure

Monthly Charges

Total Charges

Internet Service Type

These insights help businesses understand key drivers behind customer attrition.

**Visualizations Included**

Churn distribution analysis

Confusion matrix heatmap

ROC curve comparison

Feature importance chart

Tenure vs Churn analysis
**Business Impact**

This project demonstrates how predictive analytics can:

Identify high-risk customers early

Enable targeted retention campaigns

Optimize marketing spend

Improve long-term profitability

**Key Skills Demonstrated**

End-to-end ML pipeline development

Data cleaning and feature engineering

Classification modeling

Model performance evaluation

Business insight extraction

Data visualization

**Author**

Sai Shanth Valasapalli
Aspiring Data Scientist | Machine Learning Enthusiast
