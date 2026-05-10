# Customer Churn Prediction

Predicts telecom customer churn using supervised ML and segments 
at-risk customers via unsupervised clustering.

## Dataset
IBM Telco Customer Churn — 7,043 customers, 21 features

## Tools
Python, scikit-learn, XGBoost, pandas, SQLite, matplotlib, seaborn

## Models compared
| Model | Precision | Recall | F1-Score |
|---|---|---|---|
| Logistic Regression | 0.508 | 0.709 | 0.592 |
| Random Forest | 0.554 | 0.586 | 0.570 |
| XGBoost | 0.498 | 0.701 | 0.582 |

Logistic Regression achieved the highest churn class F1 (0.592).
Random Forest achieved best overall accuracy (76%).

## Key findings
- Month-to-month customers churn at 42.7% vs 2.8% for 2-year contracts
- High-risk segment (month-to-month, high charges, no tech support): 56.1% churn
- Top churn drivers: Contract type, MonthlyCharges, TotalCharges, tenure
- K-means identified 3 segments — Segment 1 (44.5% churn, avg tenure 16 months)
  is highest priority for retention campaigns

## How to run
pip3 install -r requirements.txt
Open churn_analysis.ipynb in VS Code or Jupyter