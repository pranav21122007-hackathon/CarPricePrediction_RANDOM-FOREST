# Car Price Prediction Project

This project aims to predict car prices using historical dataset characteristics. 

## Project Overview
In this notebook, we built a machine learning pipeline using a **Random Forest Regressor** to predict the `price` of cars. Since the raw dataset contains a mix of categorical and numerical features, this current implementation specifically focuses on leveraging the **numerical characteristics** of the vehicles to perform the regression task.

## Dataset Description
The dataset contains various attributes of cars including:
*   **Target Variable**: `price` (The market price of the car)
*   **Features Used**: Numerical attributes such as `enginesize`, `horsepower`, `curbweight`, `wheelbase`, `carlength`, `carwidth`, `carheight`, `boreratio`, `stroke`, `compressionratio`, `peakrpm`, `citympg`, and `highwaympg`.
*   **Excluded Columns**: Categorical features (`CarName`, `fueltype`, `aspiration`, etc.) and unique identifiers (`car_ID`).

## Workflow & Methodology

1.  **Data Loading & Initial Cleaning**:
    *   Loaded the dataset from `dataset.csv`.
    *   Dropped unique identifiers like `car_ID` which do not contribute to predictive power.
2.  **Feature Selection**:
    *   Separated the target variable `price` ($Y$) from features ($X$).
    *   Filtered and extracted only the numerical columns to form the training feature space.
3.  **Feature Scaling**:
    *   Applied standard scaling (`scale` from `sklearn.preprocessing`) to bring all numerical features onto a uniform scale, helping optimization and distance-based interpretations.
4.  **Data Splitting**:
    *   Split the processed dataset into a training set (80%) and testing set (20%) using `train_test_split` to evaluate performance on unseen data.
5.  **Model Training**:
    *   Trained a **Random Forest Regressor** model on the scaled training subset.
    *   Visualized one of the individual estimators (Decision Trees) from the ensemble forest to inspect the decision-making rules.
6.  **Evaluation**:
    *   Predicted prices on the testing set.
    *   Evaluated model performance using Root Mean Squared Error (RMSE) and $R^2$ Score.

## Key Results
*   **RMSE**: ~2,790
*   **$R^2$ Score**: ~86.09%

This demonstrates that the numerical features of the cars alone are highly predictive, explaining over 86% of the variance in vehicle prices.
