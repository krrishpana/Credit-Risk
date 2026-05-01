# Credit Risk Prediction using Machine Learning

## Overview

This project focuses on building a machine learning model to predict **credit risk** based on applicant data. It includes comprehensive data preprocessing, feature engineering, and model training to improve prediction accuracy.

The goal is to classify whether a loan applicant is likely to default or not, helping financial institutions make informed lending decisions.

---

## Features

* Data cleaning and preprocessing
* Handling missing values using statistical methods (mean/median based on skewness)
* Outlier detection and removal using IQR
* Feature selection and correlation analysis
* Encoding categorical variables
* Model training and evaluation

---

## Machine Learning Workflow

### 1. Data Preprocessing

* Identified and handled null values
* Removed unrealistic/impossible values
* Used **Interquartile Range (IQR)** method to eliminate outliers
* Dropped redundant features to reduce multicollinearity
  *(e.g., removed `person_age` due to high correlation with credit history length)*

### 2. Feature Engineering

* Encoded categorical variables into numerical form
* Selected relevant features based on domain understanding and correlation

### 3. Model Building

* Applied machine learning algorithms to classify credit risk
* Trained models on cleaned dataset

### 4. Evaluation

* Evaluated model performance using appropriate metrics
* Compared results to identify best-performing model

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib / Seaborn
* Scikit-learn

---

## Key Insights

* Proper preprocessing significantly improves model performance
* Removing correlated and irrelevant features reduces noise
* Handling outliers is critical for financial datasets

---

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```
3. Open the Jupyter Notebook:

   ```bash
   jupyter notebook
   ```
4. Run all cells step-by-step

---

## Future Improvements

* Hyperparameter tuning
* Testing advanced models (XGBoost, LightGBM)
* Deployment as a web application (Django/Streamlit)
* Integration with real-time datasets

---

## Author

Krrishpana Karmacharya
Data Science Student | Machine Learning Enthusiast
