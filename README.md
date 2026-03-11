# 🏦 Credit Risk Prediction — Loan Default Classification

## 📌 Task Objective
Predict whether a loan applicant is likely to default on a loan using machine learning classification models. This project uses the **Loan Prediction Dataset** from Kaggle.

## 🔧 Approach
1. **Data Loading & Understanding** — Explored 614 records with 13 features
2. **Data Cleaning** — Handled missing values using mode (categorical) and median (numerical)
3. **Feature Engineering** — Created `TotalIncome`, `EMI`, `Balance_Income`, and log-transformed features
4. **EDA** — Visualized distributions, relationships, and correlations with professional-grade charts
5. **Encoding & Scaling** — Label Encoded categorical features; StandardScaler for Logistic Regression
6. **Model Training** — Logistic Regression, Decision Tree, Random Forest
7. **Evaluation** — Accuracy, Confusion Matrix, Classification Report, ROC Curve

## 📊 Results

| Model | Accuracy | AUC Score |
|---|---|---|
| Logistic Regression | ~80% | ~0.76 |
| Decision Tree | ~75% | ~0.68 |
| Random Forest | ~80% | ~0.77 |

## 💡 Key Insights
- **Credit History** is the single most important predictor of loan approval
- Graduates with higher combined income have better approval chances
- Semi-Urban property areas show the highest approval rates
- Random Forest and Logistic Regression perform comparably well

## 🛠️ Technologies Used
- Python 3.x
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn

## 📁 Files
- `credit_risk_prediction.ipynb` 
- `train.csv` — Dataset


