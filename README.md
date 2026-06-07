# Disease Prediction Model Using Machine Learning

## Overview

This project is a Machine Learning-based Disease Prediction System developed as part of the CodeAlpha Machine Learning Internship.

The system analyzes medical features from patient data and predicts whether a patient is at risk of disease. Multiple machine learning algorithms are trained and compared to select the best-performing model.

---

## Features

* Data Preprocessing
* Exploratory Data Analysis (EDA)
* Feature Scaling using StandardScaler
* Multiple Machine Learning Models
* Model Performance Comparison
* ROC Curve Analysis
* Feature Importance Analysis
* Disease Risk Prediction
* Model Persistence using Joblib

---

## Dataset

The project uses the Breast Cancer Wisconsin Dataset available in Scikit-Learn.

Dataset Characteristics:

* Total Samples: 569
* Features: 30 Medical Attributes
* Classes:

  * Malignant (Disease Risk)
  * Benign (No Disease Risk)

---

## Machine Learning Algorithms Used

* Logistic Regression
* Support Vector Machine (SVM)
* Random Forest Classifier
* XGBoost Classifier

---

## Evaluation Metrics

The models are evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC Score

---

## Project Workflow

1. Load Dataset
2. Perform Exploratory Data Analysis
3. Preprocess and Scale Data
4. Train Multiple Models
5. Compare Model Performance
6. Select Best Model
7. Save Model and Scaler
8. Predict Disease Risk

---

## Generated Files

* disease_prediction.py
* best_disease_model.joblib
* scaler.joblib
* correlation_heatmap.png
* model_comparison.png
* roc_curves.png

---

## Sample Prediction

Output Example:

Prediction: Benign (No Malignant Disease)

Confidence: 98.45%

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* XGBoost
* Joblib

---

## Future Improvements

* Streamlit Web Application
* Real-Time Patient Prediction
* Deep Learning Integration
* Cloud Deployment
* Medical Dashboard

---

## Author

**Prachith Balaji G**

Machine Learning Intern – CodeAlpha
