# Used Car Price Prediction

A machine learning project that predicts the price of used cars based on their features.

## Overview
This notebook walks through a full ML workflow: exploring the data, cleaning it, creating new features, removing outliers, and training models to predict car prices.

## Dataset
The data comes from a used cars CSV file (`data/used_cars.csv`) with columns such as brand, model, model year, mileage, fuel type, transmission, engine, accident history, and price.

## What the project does
1. **Data exploration:** check shapes, data types, missing values, and duplicates
2. **Data cleaning:** fill or remove missing values, convert price and mileage to numbers
3. **Feature engineering:**
   - Extract engine size and cylinders from the engine description
   - Simplify transmission into Automatic, Manual, CVT, or Other
   - Convert car model into a frequency feature
   - Encode text columns with Label Encoding
4. **Outlier removal:** IQR method on price, then One-Class SVM
5. **Modeling:** compare four models using 5-fold cross-validation
   - Linear Regression
   - Decision Tree
   - Random Forest
   - XGBoost
6. **Evaluation:** R² score and MAE (in dollars), plus an actual vs. predicted plot

## Tools used
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, XGBoost

## How to run
1. Clone this repository
2. Install the libraries:
   ```
   pip install numpy pandas matplotlib seaborn scikit-learn xgboost
   ```
3. Put the dataset in a folder named `data/` as `used_cars.csv`
4. Open `Car_Price_Predict.ipynb` in Jupyter Notebook and run all cells

## Results
Add your best model and its R² / MAE here, for example:
- Best model: XGBoost
- R²: 0.XX
- MAE: $X,XXX
