# Machine-learning-project
# 🧠 Malware Detection using Decision Trees and Random Forest  

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Google Colab](https://img.shields.io/badge/Google%20Colab-ML%20Project-orange)
![License](https://img.shields.io/badge/License-MIT-green)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML%20Library-yellow)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## 📘 Project Overview  
This project focuses on building a **Machine Learning model** that detects whether a file or process is **malware or benign** using two supervised learning algorithms —  
🌳 **Decision Tree Classifier** and 🌲 **Random Forest Classifier**.  

The goal is to demonstrate how ML can be applied in **cybersecurity** to automate malware detection and achieve higher accuracy than traditional signature-based antivirus systems.  

---

## 📂 Dataset  
- **Dataset Name:** `Malware dataset.csv`  
- **Source:** [Kaggle – Malware Detection Dataset](https://www.kaggle.com/datasets/nsaravana/malware-detection)  
- **Description:**  
  The dataset contains system/process attributes labeled as *benign* or *malware*.  
  Features include system priority, memory usage, VM size, process state, etc.

---

## ⚙️ Libraries and Tools Used  
- **Python (Google Colab)**  
- **NumPy** → numerical computations  
- **Pandas** → data loading & preprocessing  
- **Matplotlib / Seaborn** → visualizations  
- **Scikit-learn** → ML models, metrics, preprocessing  

---

## 🔍 Methodology  

1. **Data Preprocessing**
   - Removed the `hash` column (unique ID, not needed for training).
   - Label-encoded categorical columns such as `state`, `policy`, etc.
   - Split data into **training (80%)** and **testing (20%)** sets.

2. **Model Training**
   - Trained a **Decision Tree Classifier**.
   - Trained a **Random Forest Classifier** with 100 estimators.

3. **Model Evaluation**
   - Calculated **Accuracy**, **Precision**, **Recall**, and **F1-score**.
   - Displayed **Confusion Matrices** for both models.
   - Visualized **Feature Importances** using Random Forest.

---

## 💻 Code Snippet  

```python
from sklearn.tree import DecisionTreeClassifier
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, classification_report, confusion_matrix

# Decision Tree
dt_model = DecisionTreeClassifier(random_state=42)
dt_model.fit(X_train, y_train)
y_pred_dt = dt_model.predict(X_test)

# Random Forest
rf_model = RandomForestClassifier(n_estimators=100, random_state=42)
rf_model.fit(X_train, y_train)
y_pred_rf = rf_model.predict(X_test)

# Evaluation
print("Decision Tree Accuracy:", accuracy_score(y_test, y_pred_dt))
print("Random Forest Accuracy:", accuracy_score(y_test, y_pred_rf))
