# Food Price and Nutrition Insecurity Early Warning System

## Overview

This project is a Machine Learning based Early Warning System designed to predict food price risk levels using historical food market data.

The system analyzes food price trends and classifies risk into:

- Low Risk
- Medium Risk
- High Risk

The project aims to support early detection of food price instability and potential nutrition insecurity.

---

# Problem Statement

Food price fluctuations can lead to:

- Food insecurity
- Inflation
- Nutrition crises
- Economic instability

This project uses Machine Learning models to identify risky food price trends early using historical market data.

---

# Features

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Risk Classification
- Random Forest Classifier
- XGBoost Classifier
- Model Comparison
- Confusion Matrix Evaluation
- Feature Importance Analysis
- Custom Risk Prediction Function

---

# Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

---

# Dataset

The project uses a food price dataset containing:

- Country information
- Market information
- Food commodity details
- Monthly food prices
- Historical food trends

---

# Feature Engineering

The following engineered features were created:

- `price_lag_1`
- `price_lag_3`
- `price_change_percent`
- `rolling_avg_3`

These features help capture time-series price behavior.

---

# Machine Learning Models

## 1. Random Forest Classifier

Used for:

- Robust classification
- Handling large datasets
- Reducing overfitting

---

## 2. XGBoost Classifier

Used for:

- Gradient boosting
- Improved prediction performance
- Model comparison

---

# Evaluation Metrics

The models were evaluated using:

- Accuracy Score
- Classification Report
- Confusion Matrix

---

# Project Workflow

1. Import Libraries  
2. Load Dataset  
3. Data Cleaning  
4. Exploratory Data Analysis  
5. Feature Engineering  
6. Risk Label Creation  
7. Data Encoding  
8. Train-Test Split  
9. Model Training  
10. Model Evaluation  
11. Model Comparison  
12. Final Prediction System  

---

# Sample Prediction

```python
predict_food_risk(

    country="India",

    market="Delhi",

    commodity="Rice",

    month=5,

    year=2026,

    price=60,

    price_lag_1=55,

    price_lag_3=50,

    rolling_avg_3=55
)
```

## Output

```python
Medium
```

---

# Results

- Random Forest achieved high classification accuracy
- Feature engineering significantly improved predictions
- Historical food prices strongly influenced risk classification

---

# Future Improvements

- Deep Learning Models
- Real-time API Integration
- Live Dashboard Visualization
- Weather and Economic Data Integration
- Deployment using Flask or Streamlit

---

# Conclusion

This project successfully developed a Machine Learning based Food Price and Nutrition Insecurity Early Warning System capable of predicting food price risk levels using historical food market trends.

The project demonstrates the practical application of Machine Learning in solving real-world food security challenges.

---

# Author

**Ayana Dipu**
