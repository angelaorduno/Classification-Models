# 💜 Multi-Class Obesity Risk Classification
*Machine Learning • Statistical Modeling • Health Data*

![Python](https://img.shields.io/badge/Python-3.x-ff69b4?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-8a2be2?logo=scikit-learn&logoColor=white)
![Classification](https://img.shields.io/badge/Task-Multi--Class%20Classification-c71585)
![Status](https://img.shields.io/badge/Status-Complete-9b59b6)

---

## 📌 Project Overview
This project applies multiple classification algorithms to predict **obesity risk levels** using demographic, anthropometric, and behavioral features.  
The focus is on **model comparison, interpretability, and assumptions**, not just predictive accuracy.

Seven obesity categories are modeled, creating a challenging **multi-class classification problem** with overlapping class boundaries.

---

## 🎯 Objectives
- Perform exploratory data analysis (EDA)
- Build and compare multiple classification models
- Evaluate model assumptions and limitations
- Interpret results using precision, recall, F1-score, and accuracy
- Identify the most suitable model for complex health data

---

## 🤖 Models Implemented
- Multinomial Logistic Regression  
- Linear Discriminant Analysis (LDA)  
- Quadratic Discriminant Analysis (QDA)  
- Naïve Bayes  
- Support Vector Classifier (SVC) with RBF kernel  

All models were evaluated on the same validation set for fair comparison.

---

## 🏆 Key Results
- **Best Overall Performance:** Support Vector Classifier (Accuracy ≈ 0.87)
- **Strong Interpretability:** Multinomial Logistic Regression
- **Effective for Extreme Classes:** LDA
- **Overfitting Example:** QDA (unstable covariance estimates)
- **Baseline Probabilistic Model:** Naïve Bayes

> A key insight from this project is that model performance is often constrained by intrinsic class overlap rather than model capacity.

---

## 📊 Model Accuracy Comparison

| Model | Accuracy |
|------|----------|
| Multinomial Logistic Regression | ~0.87 |
| Linear Discriminant Analysis | ~0.82 |
| Quadratic Discriminant Analysis | ~0.47 |
| Naïve Bayes | ~0.61 |
| **Support Vector Classifier (RBF)** | **~0.87** |

---

## 🧠 Interpretation & Assumptions
Each model was evaluated with respect to its theoretical assumptions:

- Logistic Regression: linear log-odds
- LDA: normality and shared covariance
- QDA: class-specific covariance
- Naïve Bayes: conditional independence
- SVC: margin maximization with no distributional assumptions

Observed misclassifications were interpreted in the context of these assumptions.

---


## 🛠️ Tools & Libraries
- Python
- pandas, numpy
- scikit-learn
- matplotlib, seaborn

---

## 🌸 Why This Project Matters
- Demonstrates an end-to-end machine learning workflow
- Emphasizes model interpretation and assumptions
- Applies ML to a realistic health-related dataset
- Balances predictive performance with explainability

---

## 👩‍💻 Author
**Angela Diaz**  
PhD Candidate in Data Science  
Focus: Statistical Modeling, Machine Learning, Applied AI
