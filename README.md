# Customer Churn Prediction & Customer Segmentation

## 📌 Project Overview

Customer Churn Prediction is a Machine Learning project that analyzes customer data to identify customers who are likely to leave a company.

The project applies multiple classification algorithms to predict customer churn, regression models for predictive analysis, and K-Means clustering to segment customers into groups.

The main objective is to understand customer behavior, identify potential churn risks, and generate insights that can help businesses improve customer retention.

## 🎯 Project Objectives

- Predict whether a customer is likely to leave the company.
- Estimate monthly customer charges using regression models.
- Identify customer segments based on tenure and billing behavior.
- Compare different machine learning algorithms.
- Evaluate model performance using appropriate metrics.

## 📂 Dataset Information

- Dataset: Telco Customer Churn
- Total Records: 7,043 customers
- Target Variable (Classification): Churn
- Regression Target: MonthlyCharges
- Clustering Features: Tenure, TotalCharges, MonthlyCharges

The dataset contains customer demographics, account information, subscribed services, contract details, and billing information.

## 🛠️ Technologies & Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## 🔍 Project Workflow

### 1. Data Cleaning & Preprocessing

- Loaded and explored the dataset.
- Checked data types and missing values.
- Converted TotalCharges into numeric format.
- Handled missing values.
- Removed the unnecessary customer ID column.
- Converted categorical variables into numerical format.
- Applied one-hot encoding.
- Prepared features and target variables.

### 2. Classification – Customer Churn Prediction

Implemented and compared five classification algorithms:

| Algorithm | Accuracy |
|---|---:|
| K-Nearest Neighbors (KNN) | 75.87% |
| Support Vector Classifier (SVC) | 80.27% |
| Decision Tree | 74.52% |
| Random Forest | 79.84% |
| Gaussian Naive Bayes | 75.44% |

Best Accuracy: Support Vector Classifier (80.27%).

Evaluation metrics:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

![algorithm_comparison](./01algorithm_comparison.png)

### 3. Regression – Monthly Charges Prediction
Implemented four regression algorithms to predict monthly customer charges.

| Algorithm         | MAE    | R² Score |
|-------------------|--------|----------|
| Linear Regression | 0.7803 | 0.9989   |
| Decision Tree     | 1.1393 | 0.9973   |
| Random Forest     | 0.9439 | 0.9982   |
| KNN Regression    | 3.3982 | 0.9695   |

Evaluation metrics:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

Best Recorded R² Score: Linear Regression (0.9989).

### 4. Customer Segmentation – K-Means Clustering
Applied K-Means clustering to group customers based on:
- Tenure
- Total Charges
- Monthly Charges

Used the Elbow Method to examine the appropriate number of clusters.

The model generated two customer segments:
- Cluster 0: 2,101 customers
- Cluster 1: 4,942 customers

Visualized the customer segments using a scatter plot

## 📊 Key Outcomes
- Compared five classification algorithms for predicting customer churn.
- Achieved 80.27% accuracy using Support Vector Classifier.
- Evaluated four regression algorithms for monthly charge prediction.
- Applied K-Means to identify two customer segments.
- Practiced data preprocessing, feature engineering, model training, and evaluation.

## 🚀 Future Improvements
- Perform hyperparameter tuning to improve model performance.
- Address class imbalance in churn prediction.
- Improve feature selection and preprocessing.
- Apply feature scaling before K-Means clustering.
- Explore additional customer behavior patterns.
- Develop a customer churn prediction dashboard.

## 👩‍💻 Author
Meera Prabhakaran

GitHub: @meeraprabhakaran

This project was developed as part of my Machine Learning learning journey to gain practical experience in data analysis and predictive modeling.
