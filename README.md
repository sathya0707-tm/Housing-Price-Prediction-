# 🏠 Housing Price Prediction Using Machine Learning

## 📌 Project Overview

This project focuses on predicting median house values using machine learning techniques with Python and Scikit-learn.

Two regression models, Linear Regression and Random Forest Regression, are developed and compared to identify which model provides better prediction accuracy.

The project also includes data preprocessing, model evaluation, feature importance analysis and data visualization.

## 🎯 Objectives

- Understand and explore the housing dataset.
- Perform data cleaning and preprocessing.
- Train a Linear Regression model.
- Train a Random Forest Regression model.
- Evaluate both models using RMSE and R² Score.
- Compare model performance and identify the better model.
- Analyze important features influencing house value predictions.

## 📂 Dataset Description

**Dataset:** housing.csv

The dataset contains 20,640 records and 10 columns, including nine input features and one target variable.

### Features

- longitude
- latitude
- housing_median_age
- total_rooms
- total_bedrooms
- population
- households
- median_income
- ocean_proximity

**Target Variable:** `median_house_value`

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## 🤖 Machine Learning Models

### 1. Linear Regression

Used as a baseline regression model to predict house values based on linear relationships between input features and the target variable.

### 2. Random Forest Regression

An ensemble learning algorithm that combines multiple decision trees to capture complex and nonlinear relationships in the housing dataset.

## 📊 Model Evaluation Metrics

Both models are evaluated using:

- **RMSE (Root Mean Squared Error):** Measures the prediction error. Lower values indicate better performance.
- **R² Score:** Measures the proportion of variation in house values explained by the model. Higher values generally indicate better performance.

## 📈 Model Comparison

| Evaluation Metric | Linear Regression | Random Forest |
|---|---:|---:|
| RMSE | 70,059.19 | 48,823.45 |
| R² Score | 0.6254 | 0.8181 |

*Note: These are preliminary experimental results. Refer to the final executed notebook for verified results.*

### Key Findings

- Random Forest achieved a lower RMSE than Linear Regression.
- Random Forest achieved a higher R² Score.
- Random Forest reduced RMSE by approximately 30.3%.
- Random Forest performed better at capturing complex relationships in the housing data.

## 🔍 Feature Importance Analysis

Feature importance analysis was performed using Random Forest to identify the most influential input variables for predicting median house values.

The analysis helps understand which housing characteristics contribute most to the model's predictive performance.

## ⚙️ Project Workflow

1. Import required Python libraries.
2. Load the housing dataset.
3. Explore and understand the data.
4. Handle missing values.
5. Encode categorical variables.
6. Split the dataset into training and testing sets.
7. Train Linear Regression.
8. Train Random Forest Regression.
9. Evaluate both models.
10. Compare model performance.
11. Visualize results.
12. Analyze feature importance.

## 🏆 Conclusion

The experimental results indicate that Random Forest Regression performs better than Linear Regression for this housing price prediction task.

Its ability to capture nonlinear relationships and interactions between features contributes to its improved predictive performance.

Therefore, Random Forest was selected as the preferred model based on the evaluated RMSE and R² Score.

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Open the notebook in Google Colab.
3. Upload the `housing.csv` dataset.
4. Run the notebook cells sequentially.
5. Review the evaluation results, comparison table and visualizations.

## 📌 Project Outcome

Successfully developed and compared two regression models using Scikit-learn to predict median house values and identify the better-performing model.
