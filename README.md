📊 Census Income Prediction using Machine Learning
📌 Project Overview
This project predicts whether an individual earns more than $50K annually based on demographic and employment data. It is based on the Adult Census Income dataset, widely used for classification problems.

The goal is to explore the impact of different features on income level and build an accurate predictive model.

✅ Key Features
Data Cleaning and Preprocessing

Handling class imbalance using SMOTE

Feature encoding and scaling using ColumnTransformer

Comparison of multiple models:

Logistic Regression

Random Forest

XGBoost

Hyperparameter tuning with GridSearchCV

Evaluation using Accuracy, Precision, Recall, F1-score

Feature Importance Analysis

🛠 Technologies Used
Python

Pandas, NumPy for data manipulation

Scikit-learn for ML models and preprocessing

XGBoost for gradient boosting

Matplotlib, Seaborn for visualization

SMOTE (Imbalanced-learn) for oversampling

📂 Dataset
Source: UCI Adult Census Income Dataset

Target Variable: income (<=50K or >50K)

⚙ Workflow
Data Preprocessing

Handle missing values

Encode categorical variables (OneHotEncoding)

Scale numerical features (StandardScaler)

Handle Class Imbalance

Applied SMOTE to balance target classes

Model Training & Evaluation

Logistic Regression (Baseline)

Random Forest (Tuned with GridSearchCV)

XGBoost (Tuned)

Performance Comparison

Best model: XGBoost with ~90% accuracy and high F1-score

📈 Results
Model	Accuracy	F1-Score
Logistic Regression	~82%	0.82
Random Forest	~89%	0.88
XGBoost	90%	0.89
Key Features: Education, Occupation, Hours-per-week were the most important predictors.

📊 Visualizations
Correlation Heatmap

Income distribution by demographic attributes

Feature Importance (XGBoost)

✅ Conclusion
XGBoost outperformed other models with the best balance between precision and recall.

Handling class imbalance using SMOTE was crucial for fair predictions.

This project demonstrates real-world ML practices like data preprocessing, model tuning, and evaluation on imbalanced data.

