# 🩺 Machine Learning Healthcare Projects

This repository contains **four Machine Learning projects** focused on healthcare and medical insurance.  
Each project includes data exploration (EDA), model training, evaluation, and supervised prediction.

---

## 📂 Projects

### 1. [Diabetes Prediction](./1.%20Diabetes%20Prediction)
**Goal:** Predict whether a patient has diabetes based on medical data (PIMA Indians Diabetes Dataset).  
**Final Model:** Support Vector Machine (SVM) with linear kernel.  
**Results:**  
- Training Accuracy: ~78%  
- Test Accuracy: ~77%  

**Technologies:** Python, Pandas, NumPy, Scikit-learn.

---

### 2. [Heart Disease Prediction](./2.%20Heart%20Disease%20Prediction)
**Goal:** Predict the presence of heart disease using the UCI Heart Disease Dataset.  
**Final Model:** Logistic Regression.  
**Results:**  
- Training Accuracy: ~85%  
- Test Accuracy: ~82%  

**Technologies:** Python, Pandas, NumPy, Scikit-learn.

---

### 3. [Parkinson's Disease Detection](./3.%20Parkinson's%20Disease%20Detection)
**Goal:** Detect Parkinson’s disease from voice measurement features (Oxford Parkinson's Disease Detection Dataset).  
**Final Model:** Support Vector Machine (SVM) with linear kernel.  
**Results:**  
- Training Accuracy: 88%  
- Test Accuracy: 87%  

**Technologies:** Python, Pandas, NumPy, Scikit-learn.

---

### 4. [Medical Cost Prediction](./4.%20Medical%20cost%20Prediction)
**Goal:** Predict annual medical insurance costs based on variables such as age, BMI, smoking status, and region.  
**Final Model:** GradientBoostingRegressor (best performance after comparing multiple models).  
**Results:**  
- Low RMSE and high R² on test data.  
- Key factors: smoking status, BMI, age.

**Technologies:** Python, Pandas, NumPy, Scikit-learn, Optuna, SHAP.

---

## 📊 General Workflow Across Projects
1. **EDA** – Explore and analyze data to identify patterns, outliers, and correlations.  
2. **Preprocessing** – Scaling, encoding, and splitting into train/test sets.  
3. **Model Training** – Compare multiple supervised learning models.  
4. **Evaluation** – Use metrics such as Accuracy, RMSE, and R².  
5. **Predictions** – Implement functions for new patient data prediction.  
6. **Interpretability** – Use SHAP values and feature importance analysis.

---
