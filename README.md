# Lead Conversion Prediction using Machine Learning

## 📌 Project Overview
This project focuses on predicting whether a lead will convert into a customer using machine learning classification techniques. The objective is to help businesses identify high-potential leads and improve sales conversion efficiency through data-driven decision-making.

## 🎯 Business Problem
Businesses often spend significant time and resources on leads that may never convert. This project helps sales and marketing teams prioritize high-quality leads, reduce effort on low-conversion prospects, and improve overall conversion strategy.

## 📊 Dataset Information
The dataset contains customer lead information such as:
- Lead Source
- Lead Origin
- Website Activity
- Total Visits
- Time Spent on Website
- Last Activity
- Occupation
- Specialization
- City
- And other behavioral features

Target Variable:
- Converted → Whether the lead converted (1) or not (0)

## 🛠️ Data Preprocessing
- Handled missing values strategically
- Removed irrelevant and redundant columns
- Performed feature engineering
- Applied One-Hot Encoding for categorical variables
- Reduced multicollinearity using correlation analysis
- Converted categorical variables into machine-readable format

- ## 🤖 Models Implemented
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- XGBoost Classifier
- AdaBoost Classifier
- Gradient Boosting Classifier

- 📈 Model Evaluation
Models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

- | Model               | Accuracy |
| ------------------- | -------- |
| XGBoost             | ~85.6%   |
| Random Forest       | ~85.4%   |
| Gradient Boosting   | ~85.3%   |
| Logistic Regression | ~84.4%   |


## 🚀 Business Impact
- Helps identify high-conversion probability leads
- Improves sales and marketing efficiency
- Supports data-driven lead prioritization
- Reduces effort spent on low-quality leads

## 🧰 Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn
