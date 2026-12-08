# ML--Multiple-linear-Regression
# Multiple Linear Regression – Sales Prediction

## Project Overview
This project implements Multiple Linear Regression, a supervised machine learning algorithm used to predict continuous numerical values.

The project uses the Sample Superstore dataset to predict Sales based on multiple independent variables.

## Objective
To build a Multiple Linear Regression model and understand the relationship between input variables and sales prediction.

## Dataset
**Dataset Name:** Sample - Superstore.csv

- Total Records: 9,994
- Total Columns: 21
- File Format: CSV

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Independent and Dependent Variables

**Independent Variables (X):**
- Quantity
- Discount
- Profit

**Dependent Variable (Y):**
- Sales

## Project Workflow

1. Import the required Python libraries.
2. Load the Sample Superstore dataset.
3. Explore dataset information and dimensions.
4. Check column names and data types.
5. Identify missing values.
6. Select independent and dependent variables.
7. Split the dataset into training and testing data.
8. Build the Multiple Linear Regression model.
9. Train the model using the fit() function.
10. Predict sales using the predict() function.
11. Evaluate model performance.
12. Visualize actual and predicted sales.
13. Predict sales for new input data.

## Model Formula

Y = b0 + b1X1 + b2X2 + b3X3

Where:
- Y = Predicted Sales
- X1 = Quantity
- X2 = Discount
- X3 = Profit
- b0 = Intercept
- b1, b2, b3 = Coefficients

## Model Evaluation Results

| Evaluation Metric | Result |
|---|---:|
| MAE | 245.0756 |
| MSE | 680377.4564 |
| RMSE | 824.8500 |
| R² Score | -0.1518 |

**Note:** The negative R² score indicates that the current model performs worse than a mean-value baseline on the test dataset. Further feature selection and model improvement are required.

## Sample Prediction

**Input Values:**
- Quantity: 5
- Discount: 0.1
- Profit: 20

**Predicted Sales:** 245.8448

## Visualization
The project uses Matplotlib to visualize:
- Actual Sales
- Predicted Sales
- Actual vs Predicted Sales comparison

## Applications
- Sales forecasting
- Business analysis
- Revenue prediction
- Demand forecasting
- Data-driven decision-making

## Advantages
- Easy to implement.
- Uses multiple independent variables.
- Helps understand relationships between variables.
- Suitable for predicting continuous values.

## Limitations
- Assumes a linear relationship.
- Sensitive to outliers.
- Can be affected by multicollinearity.
- Performance depends on data quality and feature selection.

## Conclusion
This project demonstrates the implementation of Multiple Linear Regression using Python and the Sample Superstore dataset. It covers data preprocessing, model training, prediction, evaluation and visualization. The project provides practical knowledge of supervised machine learning and regression techniques.

---
**Project Type:** Machine Learning  
**Algorithm:** Multiple Linear Regression  
**Language:** Python
