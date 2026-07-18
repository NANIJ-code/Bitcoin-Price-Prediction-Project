# Predicting Stock Price Direction (Bitcoin)

## Overview
This project aims to predict the direction of Bitcoin stock prices using Machine Learning techniques in Python. The goal is to predict a signal that indicates whether buying Bitcoin on a given day will be profitable or not (i.e., whether the next day's closing price will be higher than today's).

## Dataset
The dataset used contains historical Bitcoin prices, including OHLC (Open, High, Low, Close) values.

## Steps Involved
1. **Importing Libraries & Dataset**: Setting up the environment using `pandas`, `numpy`, `matplotlib`, `seaborn`, `sklearn`, and `xgboost`.
2. **Exploratory Data Analysis (EDA)**: Visualizing the continuous features and identifying underlying trends and outliers using distribution plots and boxplots.
3. **Feature Engineering**: Deriving new features from the date (year, month, day), indicating quarter ends, and creating custom financial indicators (`open-close`, `low-high`).
4. **Correlation Analysis**: Checking for highly correlated features using a heatmap to ensure the model receives useful, non-redundant information.
5. **Data Preprocessing**: Splitting the dataset into training and validation sets (70/30 ratio) and normalizing the features using `StandardScaler` to ensure stable training.
6. **Model Development and Evaluation**: Training state-of-the-art models including:
   - Logistic Regression
   - Support Vector Classifier (SVC)
   - XGBClassifier (XGBoost)
   
   The models are evaluated using the ROC-AUC score to measure their accuracy in predicting soft probabilities. A Confusion Matrix is also analyzed to evaluate the chosen model's specific predictive behavior.

## Conclusion
The project evaluates multiple models to understand which performs best for predicting Bitcoin price movements. While XGBoost may provide high accuracy, it can be prone to overfitting in this context, making Logistic Regression a stable and reliable alternative.