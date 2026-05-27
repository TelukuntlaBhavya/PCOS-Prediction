````md
# PCOS Prediction using Machine Learning

## Overview
PCOS (Polycystic Ovary Syndrome) is a common hormonal disorder affecting women and can lead to serious health complications if not identified early. This project focuses on predicting the likelihood of PCOS using Machine Learning techniques and clinical health data.

The system analyzes multiple health parameters and compares different classification algorithms to determine the most effective model for prediction.

---

## Objective
The primary objective of this project is to develop a Machine Learning–based prediction system that can identify the possibility of PCOS using women’s medical and lifestyle-related data.

---

## Dataset Information
The dataset contains various medical attributes related to women's health, including hormonal levels, body measurements, menstrual cycle details, and follicle information.

### Sample Features
- BMI
- Weight
- Height
- Cycle Length
- AMH Levels
- Follicle Count
- Hormonal Measurements
- PCOS (Y/N)

---

## Technologies Used

### Programming Language
- Python

### Libraries & Tools
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

### Machine Learning Algorithms
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Decision Tree Classifier

---

## Project Workflow

### 1. Data Collection
Imported the PCOS dataset using Pandas.

### 2. Data Cleaning & Preprocessing
- Removed duplicates
- Handled missing values
- Replaced invalid values with NaN
- Filled numerical missing values using median
- Filled categorical missing values using mode

### 3. Exploratory Data Analysis (EDA)
Performed visual analysis using:
- Histograms
- Correlation Heatmaps
- Pairplots
- Distribution Graphs

### 4. Feature Scaling
Applied StandardScaler for normalization of numerical features.

### 5. Model Training
Trained multiple Machine Learning models:
- SVM
- KNN
- Decision Tree

### 6. Model Evaluation
Evaluated models using:
- Accuracy Score
- Confusion Matrix
- Classification Report
- ROC-AUC Score

### 7. Visualization
Created visual comparisons of model performance and prediction accuracy.

---

## Visualizations Included
- PCOS Distribution Graph
- Numerical Feature Histograms
- Correlation Heatmap
- Pairplot Analysis
- Confusion Matrices
- Decision Tree Structure
- Accuracy Comparison Chart

---

## Results
The project successfully compared multiple Machine Learning algorithms for PCOS prediction.

### Key Outcomes
- Identified important health-related risk factors
- Compared model performances effectively
- Improved understanding of prediction accuracy using evaluation metrics
- Enabled better interpretation of medical data through visual analysis

---

## Future Enhancements
- Deploy the model using Flask or Streamlit
- Add real-time prediction interface
- Improve accuracy using advanced ensemble models
- Integrate deep learning techniques
- Build a healthcare recommendation system

---


## Project Structure

```text
PCOS-Prediction/
│
├── dataset/
│   └── PCOSuc.csv
│
├── notebooks/
│   └── PCOS_Prediction.ipynb
│
├── images/
│   ├── heatmap.png
│   ├── confusion_matrix.png
│   └── accuracy_chart.png
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Conclusion

This project demonstrates how Machine Learning can be applied in the healthcare domain to assist in early prediction of PCOS. By combining data preprocessing, visualization, and predictive modeling, the system provides valuable insights into women’s health and disease prediction.

---

## Author

Bhavya Telukuntla

```
```
