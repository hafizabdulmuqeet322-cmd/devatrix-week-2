# Week 2: Regression and Model Baselines

## 1. Project Overview

In this project, I used the Auto MPG dataset to predict the fuel efficiency of cars.

The target variable is `mpg` (miles per gallon). I used Linear Regression to make predictions and compared its performance with a baseline model.

## 2. Dataset Information

- Dataset: Auto MPG
- Total Records: 398
- Total Columns: 9
- Target Variable: `mpg`
- Input Features:
  - cylinders
  - displacement
  - horsepower
  - weight
  - acceleration
  - model_year

I removed the `car_name` and `origin` columns because they were not included in this week's selected input features.

## 3. Data Cleaning

First, I checked the dataset for missing values and duplicate records.

- There were 6 missing values in the horsepower column.
- No duplicate records were found.
- Missing values were handled using SimpleImputer with the median strategy.
- Duplicate records were removed before splitting the data.

## 4. Train-Test Split

I divided the dataset into two parts:

- 80% training data
- 20% testing data

I used `random_state=42` to get a reproducible split.

The model was trained using training data and evaluated using testing data.

## 5. Baseline Model

I used DummyRegressor with the mean strategy as the baseline model.

This model predicts the average MPG value from the training data for every test record.

It provides a simple performance level for comparison with Linear Regression.

## 6. Linear Regression Model

I created a Pipeline containing:

1. SimpleImputer with median strategy to handle missing values.
2. LinearRegression to predict car fuel efficiency.

The pipeline was fitted only on the training data.

## 7. Model Evaluation

I used three evaluation metrics:

- **MAE:** Measures the average absolute difference between actual and predicted values.
- **RMSE:** Measures prediction errors and gives more importance to larger errors.
- **R² Score:** Shows how much variation in the target variable is explained by the model.

### Model Performance Comparison

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| DummyRegressor | 5.955 | 7.347 | -0.004 |
| Linear Regression | 2.467 | 3.072 | 0.824 |

### Results Explanation

Linear Regression performed much better than the baseline model.

- MAE decreased from 5.955 to 2.467.
- RMSE decreased from 7.347 to 3.072.
- R² score improved from -0.004 to 0.824.

The R² score of 0.824 means that the model explains approximately 82.4% of the variation in MPG values in the test data.

These results show that Linear Regression is a better model than the baseline for this dataset.

## 8. Prediction Error Analysis

I checked the five predictions with the largest errors.

The results show that the model sometimes predicts MPG values higher or lower than the actual values.

For example, one car had an actual MPG of 44, but the model predicted 34.567 MPG.

This shows that the model does not make accurate predictions for every car.

## 9. Model Limitations

The model has some limitations:

- It uses only six input features.
- Some important factors, such as transmission type and driving conditions, are not included.
- Linear Regression may not capture complex relationships between vehicle features and fuel efficiency.
- It may make larger errors for vehicles with unusually high or low MPG values.

## 10. Historical Data and Modern Vehicles

The Auto MPG dataset contains information about older vehicles.

Modern vehicles use improved technologies, such as hybrid engines, electric powertrains and more efficient engine designs.

Because of these changes, a model trained on historical data may not make accurate predictions for modern vehicles.

To use this model for modern cars, it would need to be tested and evaluated using suitable modern vehicle data.

## 11. Avoiding Test Data Leakage

I used the training data to fit the imputer and Linear Regression model.

The testing data was used only for final model evaluation.

I did not tune the model using test data. This helps provide a fair evaluation of model performance.

## 12. Data Source and Instructions

Dataset: Auto MPG Dataset

Source: UCI Machine Learning Repository

Link: https://archive.ics.uci.edu/dataset/9/auto+mpg

Download the dataset files `auto-mpg.data` and `auto-mpg.names`.

Place both files inside the `data/raw/` folder.

To run this project:

1. Install the required libraries using `pip install -r requirements.txt`.
2. Open `notebooks/week02_regression.ipynb`.
3. Run all notebook cells from beginning to end.

## 13. Conclusion

In this project, I trained a Linear Regression model to predict car fuel efficiency.

The model performed better than the DummyRegressor baseline, achieving an MAE of 2.467, RMSE of 3.072 and R² score of 0.824.

However, the model still makes some prediction errors and may not work well on modern vehicles because it was trained on historical data.

This project helped me understand regression, baseline models, data cleaning, model evaluation and prediction error analysis.
