# 🏠 House Price Prediction using Machine Learning

Predicting house prices using Machine Learning by analyzing property features such as area, bedrooms, bathrooms, parking availability, furnishing status, and other housing characteristics.

This project demonstrates the complete Machine Learning workflow, including data preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, and prediction using Python and Scikit-learn.

---

## 📌 Project Overview

The goal of this project is to build a regression model capable of predicting house prices based on various property attributes.

Through this project, I gained hands-on experience with:

* Data Cleaning and Preprocessing
* Exploratory Data Analysis (EDA)
* Data Visualization
* Feature Engineering
* Machine Learning Model Training
* Model Evaluation
* Regression Analysis

---

## 🚀 Features

✔ Data Cleaning and Preparation

✔ Exploratory Data Analysis (EDA)

✔ Correlation Analysis

✔ Categorical Feature Encoding

✔ Train-Test Split

✔ Linear Regression Model

✔ Model Evaluation using MAE, MSE, and R² Score

✔ Data Visualization using Matplotlib and Seaborn

---

## 🛠️ Tech Stack

### Programming Language

* Python

### Libraries Used

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

### Development Environment

* Jupyter Notebook

---

## 📂 Dataset

The dataset contains housing-related features and their corresponding prices.

### Features

| Feature           | Description                              |
| ----------------- | ---------------------------------------- |
| Area              | Size of the house                        |
| Bedrooms          | Number of bedrooms                       |
| Bathrooms         | Number of bathrooms                      |
| Stories           | Number of floors                         |
| Parking           | Available parking spaces                 |
| Main Road         | Access to main road                      |
| Guest Room        | Guest room availability                  |
| Basement          | Basement availability                    |
| Air Conditioning  | Air conditioning availability            |
| Preferred Area    | Preferred locality                       |
| Furnishing Status | Furnished / Semi-Furnished / Unfurnished |
| Price             | Target Variable                          |

### Dataset Source

https://www.kaggle.com/datasets/yasserh/housing-prices-dataset

---

## 📊 Exploratory Data Analysis

Several visualizations were created to understand the dataset and identify relationships between features.

### Visualizations Performed

* House Price Distribution
* Correlation Heatmap
* Area vs Price Analysis
* Actual vs Predicted Price Comparison

---

## 📷 Project Screenshots

### House Price Distribution

![House Price Distribution](images/price_distribution.png)

### Correlation Heatmap

![Correlation Heatmap](images/correlation_heatmap.png)

### Area vs Price

![Area vs Price](images/area_vs_price.png)

### Actual vs Predicted Prices

![Actual vs Predicted Prices](images/actual_vs_predicted.png)

## 🤖 Machine Learning Workflow

### Step 1: Data Preprocessing

* Loaded dataset using Pandas
* Checked for missing values
* Encoded categorical variables using One-Hot Encoding
* Prepared feature matrix and target variable

### Step 2: Train-Test Split

Dataset split into:

* Training Set (80%)
* Testing Set (20%)

### Step 3: Model Training

Algorithm Used:

* Linear Regression

### Step 4: Model Evaluation

Evaluation Metrics:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* R² Score

---

## 📈 Results

### Model Performance

| Metric   | Score       |
| -------- | ----------- |
| MAE      | 970,043     |
| MSE      | 1.75 × 10¹² |
| R² Score | 0.65        |

The model explains approximately **65% of the variance in house prices**, making it a strong baseline regression model.

---

## 🔍 Key Findings

* House area has a strong positive correlation with price.
* Properties with more bathrooms generally have higher prices.
* Additional amenities contribute positively to house value.
* Linear Regression provides a solid baseline for housing price prediction.

---

## 📁 Project Structure

```text
House_Price_Prediction/
│
├── data/
│   └── Housing.csv
│
├── notebooks/
│   └── House_Price_Prediction.ipynb
│
├── images/
│   ├── price_distribution.png
│   ├── correlation_heatmap.png
│   ├── area_vs_price.png
│   └── actual_vs_predicted.png
│
├── requirements.txt
│
└── README.md
```

---

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/devnickverma/House_Price_Prediction.git
```

### Navigate to the Project Folder

```bash
cd House_Price_Prediction
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
notebooks/house_price_prediction.ipynb
```

and run all cells.

---

## 🎯 Learning Outcomes

Through this project, I learned:

* Data preprocessing techniques
* Exploratory Data Analysis (EDA)
* Feature engineering fundamentals
* Machine Learning model training
* Regression analysis
* Model evaluation and interpretation
* Data visualization using Python
* Working with Scikit-learn pipelines

---

## 🔮 Future Improvements

* Random Forest Regressor
* Decision Tree Regressor
* XGBoost Regressor
* Hyperparameter Tuning
* Cross Validation
* Model Deployment using Flask or Streamlit
* Feature Importance Analysis

---

## 👨‍💻 Author

**Nikhil Verma**

GitHub:
https://github.com/devnickverma

LinkedIn:
https://www.linkedin.com/in/devnickverma/

---

⭐ If you found this project useful, consider giving it a star.
