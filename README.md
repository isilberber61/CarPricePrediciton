# CarPricePrediciton

This project focuses on predicting car prices using machine learning algorithms based on various vehicle characteristics. The main objective is to analyze the relationship between vehicle features and market prices, preprocess the dataset, train different regression models, and evaluate their prediction performance.

The project was developed using Python and machine learning libraries such as Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib, and Seaborn.

## 📌 Project Overview

Accurately estimating car prices can be challenging because vehicle prices depend on multiple factors such as brand, model, production year, mileage, engine characteristics, fuel type, and other technical specifications.

In this project, a machine learning-based regression approach is used to predict car prices from historical vehicle data.

The main stages of the project include:

* Data loading and exploration
* Data cleaning and preprocessing
* Handling missing values
* Processing numerical and categorical features
* Exploratory Data Analysis (EDA)
* Feature preparation
* Training machine learning models
* Model evaluation
* Performance comparison

## 🎯 Project Objective

The main objective of this project is to develop a machine learning model capable of predicting car prices based on vehicle characteristics.

The project also aims to:

* Analyze the factors affecting car prices
* Prepare raw vehicle data for machine learning models
* Compare different regression algorithms
* Evaluate model performance using regression metrics
* Identify the most suitable model for car price prediction

## 🛠️ Technologies and Libraries

The following technologies and libraries were used in this project:

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost

## 📊 Project Workflow

### 1. Data Loading

The dataset is loaded into the Python environment using Pandas.

Initial data exploration is performed to understand:

* Dataset dimensions
* Column structures
* Data types
* Missing values
* Numerical and categorical variables

### 2. Data Preprocessing

Raw datasets usually contain missing, inconsistent, or categorical values that cannot be directly processed by machine learning algorithms.

Therefore, preprocessing operations are applied before model training.

The preprocessing stage includes:

* Checking missing values
* Cleaning unnecessary data
* Processing numerical features
* Encoding categorical variables
* Preparing the dataset for machine learning algorithms

### 3. Exploratory Data Analysis

Exploratory Data Analysis (EDA) is performed to better understand the dataset and relationships between variables.

Visualization techniques are used to analyze:

* Distribution of vehicle prices
* Relationships between numerical features
* Correlations between variables
* Potential patterns affecting car prices

### 4. Feature Preparation

The dataset is divided into input features (`X`) and the target variable (`y`).

The target variable represents the car price that the machine learning models attempt to predict.

The data is then divided into training and testing datasets.

The training dataset is used to train the machine learning models, while the testing dataset is used to evaluate their performance on unseen data.

## 🤖 Machine Learning Models

Different regression algorithms are used and evaluated in this project.

### Random Forest Regressor

Random Forest is an ensemble learning algorithm that combines multiple decision trees.

Each tree generates a prediction, and the final output is obtained by combining the predictions of all trees.

Random Forest can effectively model complex and nonlinear relationships between vehicle characteristics and prices.

### XGBoost Regressor

XGBoost is a gradient boosting algorithm designed for high performance and predictive accuracy.

Unlike Random Forest, XGBoost builds decision trees sequentially. Each new tree attempts to correct the prediction errors made by previous trees.

XGBoost is widely used for structured and tabular machine learning problems.

## 📏 Model Evaluation

The performance of the trained models is evaluated using regression metrics.

### Mean Absolute Error (MAE)

Mean Absolute Error calculates the average absolute difference between actual and predicted car prices.

A lower MAE value indicates better prediction performance.

### Mean Squared Error (MSE)

Mean Squared Error calculates the average squared difference between actual and predicted values.

Because prediction errors are squared, larger errors have a greater impact on the final result.

### Root Mean Squared Error (RMSE)

RMSE represents the square root of Mean Squared Error.

It provides an interpretable measure of prediction error in the same unit as the target variable.

### R² Score

The R² score measures how well the model explains the variability of the target variable.

Values closer to `1` indicate stronger predictive performance.

## 📈 Results

The performances of the machine learning models are compared using regression evaluation metrics.

The Random Forest model achieved a Mean Absolute Error (MAE) of approximately `267,000`.

The results demonstrate that ensemble-based machine learning algorithms can be used to model complex relationships between vehicle characteristics and market prices.

Model performance can potentially be improved through additional feature engineering, hyperparameter optimization, and larger or more diverse datasets.

## 📂 Project Structure

```text
Car-Price-Prediction/
│
├── car_price_prediction.ipynb
│
├── dataset/
│   └── car_data.csv
│
└── README.md
```

## ▶️ How to Run the Project

### 1. Clone the repository

```bash
git clone <repository-url>
```

### 2. Navigate to the project directory

```bash
cd Car-Price-Prediction
```

### 3. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
```

### 4. Start Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the notebook

Open:

```text
car_price_prediction.ipynb
```

and run the cells sequentially.

## 🚀 Future Improvements

Possible improvements for the project include:

* Hyperparameter optimization
* Cross-validation
* Advanced feature engineering
* Comparison with additional regression algorithms
* Development of a web-based prediction interface
* Deployment of the trained model as an API
* Integration with real-world vehicle market data

## 👩‍💻 Author

**Işıl Berber**

Computer Engineering Graduate

Interested in Machine Learning, Artificial Intelligence, Data Engineering, and Backend Development.

## 📄 License

This project was developed for educational and machine learning practice purposes.
