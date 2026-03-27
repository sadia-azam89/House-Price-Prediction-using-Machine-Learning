# House Price Prediction using Machine Learning

## Overview

This project focuses on predicting house prices based on key property features such as square footage, number of bedrooms, and location. The goal is to build a regression model that can accurately estimate house prices and evaluate its performance using standard metrics.

---

## Objectives

* Perform data preprocessing and cleaning
* Handle missing values and categorical features
* Train regression models (Linear Regression & Gradient Boosting)
* Evaluate model performance using MAE and RMSE
* Visualize actual vs predicted house prices

---

## Dataset

The dataset is obtained from Kaggle and contains information about housing features such as:

* Square footage
* Number of bedrooms
* Location
* Price (target variable)

---

## Technologies Used

* Python 
* Pandas
* NumPy
* Matplotlib
* Scikit-learn

---

## Data Preprocessing

* Removed missing/null values
* Converted categorical variables (e.g., location) using one-hot encoding
* Selected relevant features for training

---

##  Models Used

### 1. Linear Regression

* Simple and interpretable baseline model

### 2. Gradient Boosting Regressor

* Improved accuracy by combining multiple weak learners

---

##  Model Evaluation

The model performance was evaluated using:

* **MAE (Mean Absolute Error)** → Measures average prediction error
* **RMSE (Root Mean Squared Error)** → Penalizes larger errors

---

## Visualization

A scatter plot was created to compare:

* Actual house prices
* Predicted house prices

This helps visualize how close the model predictions are to real values.

---

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/your-username/house-price-prediction.git
```

2. Navigate to the project folder:
```bash
cd house-price-prediction
```
3. Install dependencies:
```bash
pip install -r requirements.txt
```
4. Run the notebook or script:
```bash
jupyter notebook
```
---
## Results

* The Gradient Boosting model performed better than Linear Regression
* Predictions showed a strong correlation with actual prices
* Model accuracy can be further improved with more features
## Future Improvements
* Add more features (bathrooms, area, year built)
* Use advanced models like XGBoost
* Deploy as a web application using Streamlit
* Hyperparameter tuning for better performance

This project is open-source and available under the MIT License.
