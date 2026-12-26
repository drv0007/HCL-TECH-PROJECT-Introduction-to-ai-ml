# Marketing Campaign Response Prediction & Customer Lifetime Value Modelling

Machine learning capstone project for a direct-to-consumer retail brand.

## Objective
1. **Classification:** predict `campaign_response` (Yes/No), accounting for contact-frequency fatigue.
2. **Regression:** predict `customer_lifetime_value`, so campaigns can target high-value customers.

## Dataset
`marketing_response_clv.csv`: synthetic customer data (5,566 rows, 26 columns) with missing values, duplicates, mixed date formats, inconsistent categories and impossible values.

## Workflow
1. Data quality audit and cleaning
2. Exploratory data analysis
3. Feature engineering and encoding
4. Classification: Logistic Regression, Decision Tree, Random Forest, KNN, Naive Bayes
5. Regression: Linear Regression, Decision Tree, Random Forest, KNN
6. Class imbalance handling and hyperparameter tuning
7. Feature importance and business recommendations

## Results
Replace each `__` with the values from your notebook.

| Task | Best model | Score | Target |
|---|---|---|---|
| Classification | __ | Accuracy __, ROC-AUC __, Recall __ | Accuracy ≥ 0.83, ROC-AUC ≥ 0.78, Recall ≥ 0.55 |
| Regression | __ | R² __, RMSE __, MAE __ | R² ≥ 0.66, RMSE ≤ 6,000 |

## Key Findings
- __
- __

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Google Colab

## How to Run
1. Open `marketing_ML_Project_QUESTIONS.ipynb` in Google Colab.
2. Upload `marketing_response_clv.csv` using the Files panel.
3. Select **Runtime → Run all**.
