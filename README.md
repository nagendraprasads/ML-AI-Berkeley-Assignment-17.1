# ML-AI-Berkeley-Assignment-17.1

## Assignment 17.1: : Comparing Classifiers

## 1. Project Overview

This project uses the Practical Application III (starter pack) to compare classifiers on the UCI Bank Marketing dataset.

## 2. Jupyter Notebook

Link to Juoytwr notebook: https://github.com/nagendraprasads/ML-AI-Berkeley-Assignment-17.1/blob/main/comparing_classifiers.ipynb

## 3. Data

Bank Marketing dataset (Moro et al., 2014).  
S. Moro, P. Cortez and P. Rita. A Data-Driven Approach to Predict the Success of Bank Telemarketing. Decision Support Systems (2014).

## 4. Summary of Findings

- **Business goal:** Predict whether a client will subscribe to a term deposit (`y`) so the bank can prioritize outreach and improve campaign efficiency.
- **Models compared:** K Nearest Neighbor (KNN), Logistic Regression, Decision Trees, and Support Vector Machines (SVM), with default and tuned hyperparameters.
- **Evaluation:** Accuracy is reported for baseline comparison; **ROC-AUC** is used for model selection and grid search because the target is **imbalanced** (few “yes” subscriptions).
- **Key takeaways:** Contact type (cellular vs. telephone), previous campaign outcome, and economic indicators are strong predictors. Tuned Logistic Regression offers a good balance of performance and interpretability for deployment.

Full analysis, visualizations, model comparison table (train time, train/test accuracy), grid search results, coefficient interpretation, and actionable recommendations are in the Jupyter Notebook below.

## 5. Observations

1. Data and business context
- Data: Multiple marketing campaigns from a Portuguese bank, May 2008–November 2010 (phone calls to promote term deposits).
- Business goal: Predict whether a client will subscribe to a term deposit (y: yes/no) to prioritize who to contact and improve campaign efficiency.
- Target balance: Strong class imbalance — 36,548 “no” vs 4,640 “yes” (~11% subscription rate). So accuracy alone is misleading; ROC-AUC is used for tuning and evaluation.
  
2. Baseline and metric choice
- Baseline: A classifier that always predicts “no” has high accuracy (~88–89%) but no value for finding subscribers.
- Metric: ROC-AUC is used for model selection and grid search because it measures how well the model ranks positives vs. negatives and is suitable for imbalanced classification.
  
3. Model comparison 
- Default models (Problem 10): Logistic Regression, KNN, Decision Tree, and SVM are compared on train time, train accuracy, and test accuracy. SVM is typically slowest; Decision Tree often overfits (high train, lower test accuracy).
- After grid search (Problem 11):
- Logistic Regression — Best CV ROC-AUC (~0.80); best test ROC-AUC (~0.80); test accuracy ~0.90.
- KNN — CV ROC-AUC ~0.77.
- Decision Tree — CV ROC-AUC ~0.78 (tuning helps control overfitting).
- SVM — CV ROC-AUC ~0.72; slower and less competitive here.
- Observation: Tuned Logistic Regression gives the best trade-off between performance (ROC-AUC and accuracy) and interpretability (coefficients).

4. Actionable recommendations
- Prioritize cellular contact when planning channels.
- Re-contact clients with a successful previous campaign outcome.
- Use model scores to rank clients and focus on the top tier (e.g. top 20–30% by predicted probability).
- Use economic indicators (employment, Euribor, etc.) and month when timing and targeting campaigns.

5. Next steps
- Validate on a holdout period or new campaign.
- A/B test model-driven targeting vs. current process.
- Retrain periodically with new data.
- Set cost-sensitive thresholds if cost per contact and benefit per subscription are known.
- Bottom line: The problem is imbalanced; ROC-AUC is the right metric. Tuned Logistic Regression performs best and is interpretable. Contact type (cellular), previous success, economic context, and seasonality are the main levers for targeting term deposit campaigns.


## 6. Starter Pack Contents
- **data/bank-additional-full.csv** — Full dataset (used in the notebook).
- **data/bank-additional.csv** — 10% sample (optional for faster runs).
- **data/bank-additional-names.txt** — Variable descriptions.

## 7. Project Structure

```
├── README.md
├── comparing_classifiers.ipynb
└── data/
    ├── bank-additional-full.csv
    ├── bank-additional.csv
    ├── bank-full.csv
    ├── bank.csv
    └── bank-additional-names.txt
```

