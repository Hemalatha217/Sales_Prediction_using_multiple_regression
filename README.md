# Sales_Prediction_using_multiple_regression

##  Project Overview
This project uses Multiple Linear Regression to predict product sales based on Quantity and Discount using the Sample Superstore dataset.

The model is developed using Python and Scikit-learn.

##  Dataset
- Dataset: Sample Superstore
- Target Variable: Sales
- Independent Variables:
  - Quantity
  - Discount

##  Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

##  Algorithm
Multiple Linear Regression is a supervised machine learning algorithm used to predict a dependent variable using two or more independent variables.

### Regression Equation

Y = b0 + b1X1 + b2X2

Where:
- Y = Predicted Sales
- X1 = Quantity
- X2 = Discount
- b0 = Intercept
- b1, b2 = Coefficients

##  Project Workflow
1. Import required libraries.
2. Load the Sample Superstore dataset.
3. Explore the dataset.
4. Check missing values.
5. Select independent and dependent variables.
6. Split the dataset into training and testing sets.
7. Create the Linear Regression model.
8. Train the model.
9. Predict sales values.
10. Evaluate model performance using MSE and R² Score.
11. Visualize actual and predicted sales.

##  Project Structure

```text
Multiple-Linear-Regression/
│
├── multi_linear_regression.ipynb
├── Sample - Superstore.csv
└── README.md
```

##  How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/Hemalatha217/Sales_Prediction_using_multiple_regression/
```

### 2. Install Required Libraries

```bash
pip install pandas numpy scikit-learn matplotlib jupyter
```

### 3. Open Jupyter Notebook

```bash
jupyter notebook
```

### 4. Run the Notebook
- Open `multi_linear_regression.ipynb`.
- Make sure the CSV dataset is in the same folder.
- Run all cells.

##  Model Evaluation
The model performance is evaluated using:

- Mean Squared Error (MSE)
- R² Score

##  Key Learnings
- Understanding Multiple Linear Regression.
- Data loading and preprocessing.
- Training and testing a machine learning model.
- Making predictions.
- Evaluating model performance.
- Visualizing prediction results.

##  Conclusion
This project demonstrates how Multiple Linear Regression can be used to predict product sales based on Quantity and Discount.

##  Author
Hemalatha K
