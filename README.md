# 🧠 Credit Risk Analyzer

This project aims to predict whether individuals applying for credit are **good** or **bad** credit risks based on their financial and personal attributes.  
The goal is to develop a machine learning model that helps financial institutions make more accurate and data-driven lending decisions.

---

## 📊 Dataset

- **Source:** [Kaggle](https://www.kaggle.com/datasets/kabure/german-credit-data-with-risk)
- Target variable: `Risk` (`good` = 0, `bad` = 1)
- Features include:
  - Age, credit amount, duration, job, savings account, checking account, purpose, etc.

---

## 🧱 Project Structure

- `EDA`: Exploratory data analysis
- `Modeling`: Logistic Regression, Random Forest, XGBoost
- `Explainability`: SHAP-based model interpretation
- `Feature Selection`: Correlation filtering, RFE, Feature Importance, SHAP

---

## ⚙️ Models Applied

| Model               | Feature Selection Method       |
|--------------------|-------------------------------|
| Logistic Regression| RFE (Recursive Feature Elimination) |
| Random Forest       | Feature Importance             |
| XGBoost             | SHAP Value Importance          |

---

## 🔍 Key Insights

- Most impactful features include:
  - Checking account status
  - Credit duration and amount
  - Age
  - Loan purpose (e.g., radio/TV)
- Removing highly correlated features improved model generalizability.
- SHAP visualizations helped communicate model decisions to non-technical stakeholders.

---

## 📌 Future Improvements

- Hyperparameter tuning (GridSearchCV)
- Real-time credit scoring system
- Model validation with real-world customer data

---

## 🧠 Tools & Libraries

- Python 
- pandas, numpy, matplotlib, seaborn, scikit-learn, xgboost, shap
- Jupyter Notebook
 
