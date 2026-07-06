# Bank Marketing Prediction

Predicting whether a client will subscribe to a term deposit based on the UCI Bank Marketing dataset.

## Dataset

- **Source**: UCI Bank Marketing Dataset (Portuguese bank, 2008–2010)
- **Size**: 41,188 records, 20 features
- **Target**: `y` — whether the client subscribed to a term deposit (yes/no)
- **Class imbalance**: ~89% No, ~11% Yes

## Features

- **Client info**: age, job, marital status, education, default, housing loan, personal loan
- **Campaign info**: contact type, month, day of week, call duration, number of contacts
- **Previous campaign**: days since last contact, previous contacts, previous outcome
- **Economic indicators**: employment variation rate, consumer price index, consumer confidence index, Euribor 3M rate, number of employees

## Models & Results

| Model | CV AUC (5-fold) |
|---|---|
| Logistic Regression | 0.937 |
| Random Forest | 0.940 |
| XGBoost | 0.942 |

## Key Findings

- **Call duration** is the strongest predictor, but is only known after the call ends — excluded in real deployment scenarios
- **Previous campaign outcome** and **Euribor 3M rate** are strong pre-call predictors
- XGBoost achieves the best AUC (~0.942), with all three models performing comparably

## Structure

```
├── bank_marketing.ipynb       # Full analysis notebook
├── bank-additional-full 2.csv # Dataset
└── report final.pdf           # Final report
```

## Requirements

```
pandas, numpy, matplotlib, seaborn, scikit-learn, xgboost
```
