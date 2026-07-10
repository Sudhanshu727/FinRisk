# 🏦 FinRisk: Risk-Assessment Pipeline

**FinRisk** is an end-to-end machine learning solution designed to automate the loan approval process. By analyzing 5,000+ historical records, the model identifies high-risk applicants and predicts eligibility with high precision, focusing on model transparency and feature interpretability.



## 🎯 Project Impact
* **Accuracy:** 92% overall accuracy in predicting loan outcomes.
* **Reliability:** Achieved a 0.89 F1-score, ensuring a balanced trade-off between precision (minimizing defaults) and recall (maximizing approvals).
* **Explainability:** Implemented Feature Importance ranking to ensure credit decisions are transparent and justifiable.

## 🛠️ Tech Stack
* **Python:** Core logic and data processing.
* **Scikit-Learn:** Random Forest Classifier and evaluation metrics.
* **Pandas & NumPy:** Data cleaning, encoding, and feature engineering.
* **Seaborn/Matplotlib:** Exploratory Data Analysis (EDA).

## 📊 The Pipeline
1. **Data Cleaning:** Handled missing values and outliers in a 5,000+ record dataset.
2. **Preprocessing:** Performed One-Hot Encoding on 10+ categorical variables (e.g., education, employment status).
3. **Exploratory Data Analysis (EDA):** Visualized correlations between income-to-debt ratios and approval rates.

4. **Modeling:** Trained a Random Forest model with hyperparameter tuning to optimize for F1-score.
5. **Evaluation:** Generated Confusion Matrices and ROC-AUC curves to validate performance.

## 📈 Key Insights
Through this model, it was determined that **Credit Score** and **Annual Income** were the strongest predictors of approval, while **Loan Amount** had a secondary impact, demonstrating the model's ability to prioritize long-term financial stability.
