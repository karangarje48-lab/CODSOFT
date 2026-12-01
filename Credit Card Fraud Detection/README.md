# Credit Card Fraud Detection

A Jupyter notebook project that explores a credit-card transaction dataset and trains two classifiers to identify fraudulent transactions: Logistic Regression and Random Forest.

## Project structure

```text
Credit Card Fraud Detection/
├── Data/
│   └── creditcard.csv
├── Notebook/
│   └── Credit_Card_Fraud_Detection.ipynb
├── models/
│   ├── logistic_regression.pkl
│   ├── random_forest.pkl
│   └── scaler.pkl
└── outputs/
    └── model_comparison.csv
```

The dataset is expected at `Data/creditcard.csv`. It should contain a `Class` target column (`0` for legitimate transactions and `1` for fraud), along with transaction features including `Time`, `Amount`, and anonymized `V1`–`V28` columns.

## Setup

Use Python 3 and install the notebook dependencies:

```bash
python -m pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn joblib jupyter
```

## Run the notebook

From the project directory, start Jupyter:

```bash
jupyter notebook Notebook/Credit_Card_Fraud_Detection.ipynb
```

Run the cells in order. The notebook loads the CSV, explores the data, splits it into stratified training and test sets, scales the features, applies SMOTE to the training set, trains and evaluates both models, and saves the trained models and comparison results under `models/` and `outputs/`.

The final notebook section demonstrates a fraud prediction using a transaction from the test set. Predictions expect the same feature order used during training.

## Model results

The committed comparison in `outputs/model_comparison.csv` reports the following results:

| Model | Accuracy | Precision | Recall | F1 score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.9741 | 0.0578 | 0.9184 | 0.1088 | 0.9708 |
| Random Forest | 0.9987 | 0.5915 | 0.8571 | 0.7000 | 0.9826 |

Because fraud cases are rare, accuracy alone can be misleading. Consider precision, recall, and F1 score alongside ROC-AUC when comparing these models.
