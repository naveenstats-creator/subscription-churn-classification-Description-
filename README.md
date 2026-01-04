# Subscription Customer Churn Classification

## Overview
This project builds a churn prediction system for a subscription-based service, focusing on decision-making rather than raw accuracy. The emphasis is on cost-sensitive threshold optimization to minimize expected business loss from customer attrition.

## Dataset
The dataset contains ~7,000 customer records with demographic, billing, service usage, and contract information. A publicly available churn dataset was used as a proxy for subscription-based digital services.

## Data Cleaning
- Removed identifier variables to prevent leakage
- Converted TotalCharges to numeric and handled missing values using domain knowledge
- Encoded categorical variables using one-hot encoding
- Converted churn labels to binary format

## Exploratory Data Analysis
EDA revealed that churn is strongly associated with customer tenure, contract type, and monthly charges. Month-to-month contracts and higher charges exhibit significantly higher churn rates, while longer tenure and service engagement reduce churn.

## Modeling
Models evaluated:
- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting
- XGBoost

Evaluation metrics:
- ROC–AUC
- PR–AUC
- Expected business cost at optimal threshold

## Results
| Model | ROC–AUC | Expected Cost |
|------|--------|---------------|
| XGBoost | 0.847 | ₹518,000 |
| Logistic Regression | 0.842 | ₹528,500 |
| Gradient Boosting | 0.846 | ₹528,500 |
| Random Forest | 0.844 | ₹535,000 |
| Decision Tree | 0.837 | ₹551,000 |

## Threshold Optimization
Instead of using the default probability threshold (0.5), decision thresholds were optimized using a cost-sensitive framework. Due to asymmetric costs, the optimal threshold was significantly lower, prioritizing recall to minimize missed churners.

## Conclusion
While XGBoost achieved the lowest expected cost, logistic regression delivered comparable performance with superior interpretability. Logistic regression was retained as the primary model, with ensemble methods serving as robustness checks.

## Tools
Python, Pandas, NumPy, scikit-learn, XGBoost, Matplotlib, Seaborn
