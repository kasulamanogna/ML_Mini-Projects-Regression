1.Multiple Linear Regression Mini Project
 ---------------------------------------

This project demonstrates how to perform multiple linear regression using Python, pandas, numpy, matplotlib, seaborn, and scikit-learn. The objective is to predict the index price based on interest rate and unemployment rate using an economic dataset.

## Steps Covered:-
..................

1. **Import Libraries**  
   Import essential libraries for data manipulation, visualization, and modeling.

2. **Load Data**  
   Read the dataset from a CSV file using pandas.

3. **Data Cleaning**  
   Remove unnecessary columns and check for missing values.

4. **Data Exploration & Visualization**  
   - Display the dataset and its head.
   - Visualize relationships between variables using scatter plots and pair plots.
   - Calculate correlation between features.

5. **Feature Selection**  
   Select independent features (`interest_rate`, `unemployment_rate`) and the dependent feature (`index_price`).

6. **Train-Test Split**  
   Split the data into training and testing sets.

7. **Feature Scaling**  
   Standardize the features using `StandardScaler`.

8. **Model Training**  
   - Train a multiple linear regression model using scikit-learn.
   - Display model coefficients and intercept.

9. **Cross-Validation**  
   Evaluate the model using cross-validation and calculate mean squared error.

10. **Prediction & Evaluation**  
    - Predict index price for test data.
    - Evaluate model performance using Mean Squared Error (MSE), Mean Absolute Error (MAE), R-squared, and Adjusted R-squared.

11. **Assumptions & Residual Analysis**  
    - Plot residuals and check their distribution.
    - Visualize prediction vs residuals.

## Requirements

- Python
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## How to Run

1. Install the required libraries (if not already installed).
2. Place the dataset (`economic_index.csv`) in the specified path.
3. Run the notebook step by step to see the results and visualizations.

...................................................................................................................................................................

2.Simple Linear Regression Mini Project
  -------------------------------------
This project demonstrates how to perform simple linear regression using Python, pandas, matplotlib, seaborn, scikit-learn, and statsmodels. The goal is to predict height based on weight using a dataset stored in an Excel file.

## Steps Covered

1. **Import Libraries**
   - Essential libraries for data manipulation, visualization, and modeling are imported.

2. **Load Data**
   - The dataset is loaded from an Excel file using pandas.

3. **Data Exploration**
   - Display the dataset and its head.
   - Visualize the relationship between weight and height using scatter plots.
   - Calculate correlation between variables.

4. **Data Preparation**
   - Select independent (Weight) and dependent (Height) features.
   - Reshape data as needed for modeling.

5. **Train-Test Split**
   - Split the data into training and testing sets.

6. **Feature Scaling**
   - Standardize the features using StandardScaler.

7. **Model Training**
   - Train a linear regression model using scikit-learn.
   - Display model coefficients and intercept.

8. **Visualization**
   - Plot the best fit line on the training data.

9. **Prediction & Evaluation**
   - Predict height for test data.
   - Evaluate model performance using Mean Squared Error (MSE), Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R-squared.

10. **Adjusted R-squared**
    - Calculate the adjusted R-squared value.

11. **OLS Regression**
    - Fit and summarize an Ordinary Least Squares (OLS) regression using statsmodels.

12. **Prediction for New Data**
    - Predict height for a new weight value.

## Requirements

- Python
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- statsmodels

## How to Run

1. Install the required libraries (if not already installed).
2. Place the dataset (`Linear Regression.csv`) in the specified path.
3. Run the notebook step by step to see the results and visualizations.

...................................................................................................................................................................

3.Polynomial Regression Mini Project
  ----------------------------------

This project demonstrates how to perform polynomial regression using Python, pandas, numpy, matplotlib, scikit-learn, and related libraries. The goal is to model and predict a non-linear relationship between variables, specifically using a quadratic and cubic equation.

## Steps Covered

1. **Import Libraries**
   - Import essential libraries for data manipulation, visualization, and modeling.

2. **Create Non-linear Dataset**
   - Generate a dataset where the relationship between X and Y is quadratic.
   - Visualize the dataset using scatter plots.

3. **Train-Test Split**
   - Split the data into training and testing sets.

4. **Simple Linear Regression**
   - Train a linear regression model and evaluate its performance.
   - Visualize the fit and calculate R2 score.

5. **Polynomial Transformation**
   - Apply polynomial transformation to the features.
   - Train polynomial regression models (degree 2 and 3).
   - Evaluate and compare R2 scores for polynomial regression.
   - Visualize the polynomial fit.

6. **Prediction for New Data**
   - Predict values for new data points using the trained polynomial regression model.
   - Visualize predictions alongside training and testing data.

7. **Pipeline Concepts**
   - Demonstrate the use of scikit-learn pipelines for polynomial regression.

## Requirements

- Python
- pandas
- numpy
- matplotlib
- scikit-learn

## How to Run

1. Install the required libraries (if not already installed).
2. Run the notebook step by step to see the results, visualizations, and model performance.

...................................................................................................................................................................

4.Polynomial Regression Example Project

This project demonstrates the difference between linear regression and polynomial regression using Python, numpy, matplotlib, and scikit-learn. The example uses a simple quadratic dataset to show how polynomial regression can better fit non-linear relationships compared to linear regression.

## Steps Covered

1. **Import Libraries**
   - Import essential libraries for data manipulation, visualization, and modeling.

2. **Create Example Dataset**
   - Generate a dataset with a quadratic relationship (y = x^2).

3. **Linear Regression**
   - Fit a linear regression model to the data.
   - Predict and visualize the linear fit.

4. **Polynomial Regression**
   - Transform features using polynomial features (degree 2).
   - Fit a polynomial regression model to the data.
   - Predict and visualize the polynomial fit.

5. **Visualization**
   - Plot the original data, linear regression line, and polynomial regression curve for comparison.

## Requirements

- Python
- numpy
- matplotlib
- scikit-learn

## How to Run

1. Install the required libraries (if not already installed).
2. Run the notebook step by step to see the results and visualizations.




