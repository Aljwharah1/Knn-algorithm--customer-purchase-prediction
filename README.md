
# Customer Purchase Prediction using KNN

## Project Overview
This project demonstrates how to use **K-Nearest Neighbors (KNN)** for both **classification** and **regression** tasks using a small synthetic customer dataset.

The goal is to analyze customer behavior and answer two questions:

1. **Classification:** Will the customer buy a product?
2. **Regression:** How much money will the customer spend?

The project also includes visualizations to help understand model behavior and predictions.

---

## Dataset

The dataset contains simulated customer information:

| Feature | Description |
|-------|-------------|
| Age | Customer age |
| Income | Customer monthly income |
| Website_clicks | Number of clicks on the website |
| Will_buy | Target variable for classification (0 = No, 1 = Yes) |
| Amount_spent | Target variable for regression |

The **Amount_spent** variable is generated using a synthetic formula based on income and website activity.

---

## Project Workflow

### 1. Data Preparation
- Create a pandas DataFrame
- Define **features (X)** and **targets (y)**

Features:
- Age
- Income
- Website_clicks

Targets:
- `Will_buy` → classification
- `Amount_spent` → regression

---

### 2. Train/Test Split
The dataset is split into:

- **80% Training Data**
- **20% Testing Data**

This ensures the model is evaluated on unseen data.

---

### 3. Feature Scaling
Features are scaled using **StandardScaler** to normalize values before applying KNN.

Scaling is applied only to the **feature variables (X)**.

---

### 4. KNN Classification

Model used:
- `KNeighborsClassifier`

Goal:
Predict whether a customer will buy a product.

Visualization includes:
- Training points
- Test points
- Decision boundary

---

### 5. KNN Regression

Model used:
- `KNeighborsRegressor`

Goal:
Predict how much a customer will spend.

Visualizations include:

- **Actual vs Predicted Plot**
- **Residual Plot**

These plots help evaluate how well the model predicts continuous values.

---

## Model Evaluation

### Actual vs Predicted Plot
Shows how close the predictions are to the true values.

If the model is perfect, all points lie on the diagonal line.

---

### Residual Plot
Shows the difference between actual and predicted values.

Residual = Actual − Predicted

This helps identify:
- model bias
- overestimation
- prediction errors

---

## Libraries Used

- numpy
- pandas
- matplotlib
- scikit-learn

---

## Key Learning Points

This project demonstrates:

- Difference between **classification and regression**
- Using **KNN for both tasks**
- Feature scaling with **StandardScaler**
- Data splitting using **train_test_split**
- Visualizing model behavior

---

## Future Improvements

Possible improvements include:

- Using a larger dataset
- Testing different values of **k**
- Comparing KNN with other models
- Adding model evaluation metrics

---

## Author
Student Machine Learning practice project.
