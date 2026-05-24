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
# Results

- Random Forest achieved high classification accuracy and outperformed XGBoost in overall prediction performance.
- Feature engineering significantly improved the model’s ability to identify food price risk patterns.
- Historical food prices and lag-based features strongly influenced risk classification.
- The project successfully classified food price instability into Low, Medium, and High risk categories.
- The confusion matrix and classification report demonstrated effective model performance across different risk levels.

---

# Future Improvements

The project can be further enhanced by:

- Implementing Deep Learning models such as LSTM for advanced time-series forecasting
- Integrating real-time food market APIs for live predictions
- Developing interactive dashboard visualizations
- Incorporating weather, economic, and inflation indicators
- Deploying the system using Flask or Streamlit for real-world accessibility

---

# Conclusion

This project successfully developed a Machine Learning based Food Price and Nutrition Insecurity Early Warning System capable of predicting food price risk levels using historical food market trends.

The system demonstrates how Machine Learning can be applied to real-world food security challenges by analyzing market behavior, identifying price instability, and generating early risk predictions.

The project also highlights the importance of feature engineering, model evaluation, and comparative analysis in building reliable predictive systems.

---

# Author

**Ayana Dipu**
