# road-traffic-severity-prediction
🚗 Road Traffic Accident Severity Classification

A machine learning project to classify the severity of road traffic accidents using the RTA Dataset.
This project includes preprocessing, model training, comparison of multiple algorithms, and visual performance evaluation.

📌 Project Overview

The goal of this project is to build a predictive model that classifies the accident severity based on various factors (driver details, vehicle information, environmental conditions, etc.).

The project includes:

Data loading & preprocessing

Label encoding

Model training

Comparing multiple algorithms

Visualizing performance

Selecting the best model

📂 Dataset

The dataset used is RTA Dataset.csv, consisting of:

Multiple categorical features

One target column: Accident_severity

Missing values handled using basic imputation

🧠 Machine Learning Models Used

The following models were trained and compared:

Random Forest Classifier

Gradient Boosting Classifier

Logistic Regression

Support Vector Machine (SVM)

Each model was evaluated on:

Accuracy

F1-Macro Score

📊 Performance Visualization

Two bar charts are generated for easy comparison:

Model Accuracy Comparison

Model F1-Macro Comparison

These help identify which model performs best overall.

🏆 Best Model

Based on evaluation metrics, the Gradient Boosting Classifier achieved the highest F1-Macro score and was selected as the best-performing model.
