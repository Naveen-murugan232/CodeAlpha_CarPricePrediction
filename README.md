# CodeAlpha_CarPricePrediction
CodeAlpha Data Science Internship - Task 3

## Objective
Predict car prices using brand, horsepower, mileage and other features.

## Dataset
CarPrice_Assignment.csv (205 cars, American market), loaded from a public GitHub copy.

## Tools
Python, Pandas, Scikit-learn, Matplotlib, Seaborn, Google Colab

## Method
- Data cleaning and brand name correction
- Feature engineering: mileage and power-to-weight ratio
- Compared Linear Regression, Random Forest and Gradient Boosting

## Results
- Selected model: Random Forest
- Test R2: 0.958
- MAE: about 1270 USD, RMSE: about 1812 USD
- Most important features: engine size and curb weight

## Limitation
The dataset is small, so results do not reflect today's market.

## How to run
Open the notebook in Google Colab and select Runtime > Run all.
