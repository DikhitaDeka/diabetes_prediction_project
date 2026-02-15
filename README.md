# Diabetes Prediction Project

> This is a machine learning project that predicts if a person has diabetes using their health data.

## About

I used the Pima Indian Diabetes Dataset to train and compare 3 different machine learning models:
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)

## Dataset

The dataset has 8 features:
- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Age
- Diabetes Pedigree Function

Target: Outcome (0 = No Diabetes, 1 = Diabetes)

## How to Run

1. Install required libraries:
```bash
pip install pandas numpy scikit-learn
```

2. Open the notebook in Google Colab or Jupyter Notebook

3. Run all cells

## Results

| Model | Accuracy | ROC-AUC Score |
|-------|----------|---------------|
| Logistic Regression | 71% | 0.823 |
| KNN | 70% | 0.740 |
| SVM | - | 0.828 |

SVM performed the best with ROC-AUC score of 0.828.

## What I Learned

- How to load and explore data
- How to split data into training and testing sets
- How to scale features
- How to train different classification models
- How to evaluate and compare model performance

---
Created for Spring 2026 assignment