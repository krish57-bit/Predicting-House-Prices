## 📍 Introduction

Housing price prediction is a classic regression problem in machine learning. This project uses the California Housing dataset to build and evaluate multiple regression models to predict housing prices based on 8 different features.

# California Housing Price Prediction 🏡

This project predicts California housing prices using Machine Learning techniques like **Linear Regression**, **Lasso**, and **Ridge Regression**. It includes complete data preprocessing, normalization, visualization, model evaluation, and residual analysis.

---

## 📂 Dataset
- Used the built-in `fetch_california_housing()` dataset from `scikit-learn`.

---

## 🔍 Features Used
- MedInc: Median income in block
- HouseAge: Median house age
- AveRooms: Average number of rooms
- AveBedrms: Average number of bedrooms
- Population
- AveOccup: Average occupancy
- Latitude & Longitude

---

## 📈 Workflow
- Data loading and exploration
- Handling outliers via boxplots
- Train-test split
- Feature scaling (StandardScaler)
- Model training: Linear Regression, Lasso, Ridge
- Evaluation: MAE, MSE, RMSE, R², Adjusted R²
- Residual plot visualization
- Pickling model for future use

---

## 📊 Model Evaluation
| Model           | RMSE     |
|----------------|----------|
| LinearRegression | ~0.72 |
| Lasso            | ~0.73 |
| Ridge            | ~0.72 |

---

## 📁 Outputs
- 📊 `boxPlot.jpg`, `boxPlotTrainData.jpg`, `boxPlotTestData.jpg`
- 📉 `residuals.jpg`
- 🧠 `regmodel.pkl` (pickled model)

---

## 💼 Skills Demonstrated
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Regression Modeling
- Residual and Error Analysis
- Model Serialization (Pickle)
- Regularization techniques
- Working with Scikit-learn and Matplotlib/Seaborn

---

## 📌 How to Run
```bash
pip install -r requirements.txt
jupyter notebook
