# Required Assignment 17.1: Comparing Classifiers (Practical Application III)

**ML-AI Certification Course — Berkeley**

This project uses the **module 17 starter pack** (Practical Application III) to compare classifiers on the UCI Bank Marketing dataset.

## Summary of Findings

- **Business goal:** Predict whether a client will subscribe to a term deposit (`y`) so the bank can prioritize outreach and improve campaign efficiency.
- **Models compared:** K Nearest Neighbor (KNN), Logistic Regression, Decision Trees, and Support Vector Machines (SVM), with default and tuned hyperparameters.
- **Evaluation:** Accuracy is reported for baseline comparison; **ROC-AUC** is used for model selection and grid search because the target is **imbalanced** (few “yes” subscriptions).
- **Key takeaways:** Contact type (cellular vs. telephone), previous campaign outcome, and economic indicators are strong predictors. Tuned Logistic Regression offers a good balance of performance and interpretability for deployment.

Full analysis, visualizations, model comparison table (train time, train/test accuracy), grid search results, coefficient interpretation, and actionable recommendations are in the Jupyter Notebook below.

## Jupyter Notebook

**[Comparing Classifiers — Practical Application III](comparing_classifiers.ipynb)**

The notebook follows the starter structure (Problems 1–11): data understanding, read-in, feature engineering, train/test split, baseline, simple Logistic Regression model, model comparisons (KNN, Logistic Regression, Decision Tree, SVM), and model improvement (grid search, ROC-AUC).

## Starter Pack Contents

- **CRISP-DM-BANK.pdf** — Reference for data and methodology.
- **data/bank-additional-full.csv** — Full dataset (used in the notebook).
- **data/bank-additional.csv** — 10% sample (optional for faster runs).
- **data/bank-additional-names.txt** — Variable descriptions.

## Project Structure

```
assignment-17.1-comparing-classifiers/
├── README.md
├── comparing_classifiers.ipynb
├── prompt_III.ipynb          # Original starter (empty cells)
├── CRISP-DM-BANK.pdf
└── data/
    ├── bank-additional-full.csv
    ├── bank-additional.csv
    └── bank-additional-names.txt
```

## Data Source

Bank Marketing dataset (Moro et al., 2014).  
S. Moro, P. Cortez and P. Rita. A Data-Driven Approach to Predict the Success of Bank Telemarketing. Decision Support Systems (2014).
