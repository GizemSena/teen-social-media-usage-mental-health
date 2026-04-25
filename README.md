📘 Teen Social Media Usage & Mental Health Analysis
📌 Project Overview

This project analyzes the relationship between teenagers' social media usage and their mental health. The goal is to uncover patterns that influence stress, anxiety, and depression risk, and to build a predictive model for identifying high-risk individuals.

📂 Dataset Description

The dataset contains 2,500 records with the following features:

age: Age of the individual
gender: Gender of the individual
daily_social_media_hours: Average daily social media usage
platform_usage: Most frequently used platform
sleep_hours: Average sleep duration
screen_time_before_sleep: Screen exposure before sleep
academic_performance: Academic performance score
physical_activity: Physical activity level
social_interaction_level: Level of social interaction
stress_level: Measured stress level
anxiety_level: Measured anxiety level
depression_risk: Target variable (risk category)

🎯 Objectives
Perform exploratory data analysis (EDA)
Identify key factors affecting mental health
Analyze relationships between behavioral and psychological variables
Build a machine learning model to predict depression risk

📊 Exploratory Data Analysis

The dataset was explored using statistical summaries and visualizations to understand:
Distribution of numerical features
Class distribution of categorical variables
Patterns in mental health indicators
Relationships between lifestyle habits and psychological outcomes

🔥 Key Findings from EDA
Higher social media usage is associated with increased stress and anxiety
Lower sleep duration correlates with higher anxiety levels
Increased physical activity is linked to lower depression risk
Screen time before sleep negatively impacts mental well-being
Social interaction level influences emotional health

🤖 Machine Learning Model
Model Used
Random Forest Classifier
Target Variable
depression_risk
Steps Performed
Data preprocessing and encoding of categorical variables
Train-test split
Model training and evaluation
Evaluation Metrics
Accuracy score
Classification report (precision, recall, F1-score)

📊 Feature Importance

The model identified the most influential features for predicting depression risk:

Daily social media usage
Sleep hours
Physical activity
Screen time before sleep

🛠️ Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn

🚀 Future Improvements
Apply advanced models such as XGBoost and LightGBM
Perform feature engineering for better performance
Hyperparameter tuning
Develop a real-time prediction system
Expand dataset with more diverse features

👩‍💻 Author

Gizem Sena Çengel
Computer Engineer
