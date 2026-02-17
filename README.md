# Explainable AI for Loan Approval Prediction using SHAP

## 📌 Project Overview

This project applies machine learning models to predict loan approval outcomes and uses SHAP (SHapley Additive exPlanations) to improve model interpretability. The goal is to enhance transparency, fairness, and trust in automated lending systems.

Loan approval is a critical financial decision, and while machine learning models provide high predictive accuracy, they often operate as black boxes. This project demonstrates how explainable AI techniques can make these decisions more transparent and understandable.

---

## 🎯 Objectives

- Build machine learning models for loan approval prediction  
- Compare Logistic Regression, Random Forest, and XGBoost  
- Apply SHAP for global and local interpretability  
- Analyze feature importance and fairness considerations  

---

## 📊 Dataset Information

- **Dataset:** Loan Prediction Dataset  
- **Target Variable:** Loan_Status (Approved = 1, Rejected = 0)  
- **Key Features:**
  - Credit_History
  - ApplicantIncome
  - LoanAmount
  - Dependents
  - Property_Area
  - Education
  - Employment Status

Data preprocessing included:
- Handling missing values
- Encoding categorical variables
- Log transformation of income and loan amount
- Train-test split

---

## 🤖 Machine Learning Models Used

1. Logistic Regression  
2. Random Forest  
3. XGBoost (Best Performing Model)

### 📈 Model Performance

| Model | Accuracy | Precision | Recall | F1-score |
|--------|----------|------------|---------|-----------|
| Logistic Regression | 75.60% | 0.77 | 0.76 | 0.76 |
| Random Forest | 82.92% | 0.83 | 0.83 | 0.82 |
| XGBoost | 82.93% | 0.83 | 0.83 | 0.82 |

XGBoost achieved the highest overall performance and was selected for SHAP analysis.

---

## 🔍 Explainability using SHAP

SHAP was applied to interpret the XGBoost model.

### ✔ Global Explanation
- SHAP Summary Plot identifies overall feature importance.
- **Credit_History** is the most influential feature.

### ✔ Feature Dependence Analysis
- Higher **ApplicantIncome** increases approval probability.
- Higher **LoanAmount** reduces approval probability.
- Clear separation observed for **Credit_History**.

### ✔ Local Explanation
- Waterfall plots explain individual loan decisions.
- Strong credit history can compensate for moderate financial risk.

---

## 📌 Key Findings

- Credit_History is the dominant factor in loan approval.
- Higher income improves approval probability.
- Larger loan amounts are considered riskier.
- SHAP improves transparency and trust in automated decisions.
- Some imbalance observed in predicting rejected loans.

---

## ⚠ Limitations

- Dataset size is relatively small.
- Only SHAP was used for explainability.
- Future work can include fairness metrics and comparison with other XAI methods.

---

## 🛠 Technologies Used

- Python
- pandas
- numpy
- scikit-learn
- xgboost
- shap
- matplotlib

---

## 📂 Project Structure

├── data/
├── notebooks/
├── models/
├── shap_analysis/
├── Research_Paper.pdf
└── README.md



---

## ▶ How to Run

1. Clone the repository:

2. Install dependencies:

3. Run the notebook or training script.

---

## 👨‍💻 Author

**Yelagonda Rohak**  
Department of Computer Science (AI & ML)  
Neil Gogte Institute of Technology, Hyderabad, India  
Email: yelagondarohak@gmail.com

---

## 📌 Conclusion

This project demonstrates that combining XGBoost with SHAP not only achieves strong predictive performance (82.93% accuracy) but also significantly improves interpretability. Explainable AI techniques like SHAP are essential for building transparent and trustworthy financial decision-making systems.
