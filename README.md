# CardSecure — Credit Card Default Prediction

CardSecure is a behavioural credit-risk modelling project that estimates whether an existing credit-card customer will default on their payment in the following month. It uses historical repayment behaviour, billing amounts, payment amounts, credit limit, and customer attributes from the UCI Credit Card Default dataset.

> **Scope:** This is an account-management / behavioural risk exercise using existing customer history. It is not a credit-card origination or approval model.

## Project objectives

- Understand the dataset and investigate default patterns.
- Explore relationships between repayment behaviour, customer attributes, billing activity, and default.
- Engineer behavioural features that capture utilisation, payment trends, and repayment delays.
- Compare a logistic-regression baseline using raw features with a model using engineered features.
- Evaluate discrimination and classification trade-offs using credit-risk metrics and threshold analysis.

## Repository structure

```text
Credit-Card-Default-Prediction/
├── 01_data_understanding.ipynb
├── 02_exploratory_data_analysis.ipynb
├── 03_data_prep_&_scaling.ipynb
├── 04_baseline_model_development.ipynb
├── 05_model_tuning_and_validation.ipynb
├── data/
│   ├── credit_card_client_data.xls
│   ├── credit_data_clean.csv
│   ├── credit_data_eda.csv
│   └── processed/
│       ├── X_train.csv
│       ├── X_test.csv
│       ├── y_train.csv
│       └── y_test.csv
├── requirements.txt
└── README.md
```

The repository contains five notebooks covering data understanding, exploratory analysis, feature preparation, baseline model development, and model tuning/validation. The saved calibrated model artifact and a standalone prediction demo are not currently included.

## Notebook walkthrough

| Notebook | Description |
|---|---|
| `01_data_understanding.ipynb` | Loads the source workbook, standardises column names, handles undocumented category values, reviews data quality, and creates initial customer-level features. |
| `02_exploratory_data_analysis.ipynb` | Explores customer demographics, credit limits, repayment status, billing/payment behaviour, correlations, and credit utilisation. |
| `03_data_prep_&_scaling.ipynb` | Engineers behavioural features, prepares raw and engineered feature sets, creates stratified train/test splits, scales inputs, and compares logistic-regression baselines. It also explores KS, Accuracy Ratio, classification thresholds, and hypothetical error-cost scenarios. |
| `04_baseline_model_development.ipynb` | Fits and evaluates baseline logistic-regression models using raw and engineered features, comparing classification and ranking performance. |
| `05_model_tuning_and_validation.ipynb` | Tunes logistic-regression hyperparameters, compares models on a validation split, analyses thresholds and cost sensitivity, evaluates calibration, and saves the calibrated Model B artifact. |

## Feature engineering

The engineered feature set in the preprocessing notebook includes:

- **Average bill and average payment** across the observed billing months.
- **Credit utilisation**, calculated from average bill relative to the credit limit.
- **Bill trends**, capturing month-to-month changes in statement amounts.
- **Payment trends**, including average monthly payment change and variability.
- **Maximum repayment delay** across the repayment-history variables.

The notebook compares:
- **Model A:** logistic regression using raw customer and account-behaviour features.
- **Model B:** logistic regression using the engineered behavioural feature set.

Both models use standardisation and a stratified train/test split in the baseline notebook.

## Evaluation approach

The notebooks examine:

- Accuracy, precision, recall, and F1-score.
- ROC-AUC for ranking/discrimination.
- Kolmogorov–Smirnov (KS) statistic for separation between default and non-default customers.
- Accuracy Ratio (AR), calculated as `2 × ROC-AUC − 1`.
- Confusion matrices and classification-threshold trade-offs.
- Hypothetical cost-sensitive threshold scenarios where false negatives and false positives are assigned different relative costs.

The false-positive / false-negative cost ratios are illustrative sensitivity-analysis assumptions, not actual business loss estimates.

## Dataset

The project uses the **Default of Credit Card Clients** dataset (Taiwan), containing customer demographic information, credit limits, six months of repayment status, bill statement amounts, payment amounts, and the next-month default target.

- Target: `target` (1 = default; 0 = non-default).
- Source: [UCI Machine Learning Repository — Default of Credit Card Clients](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients).

Please retain the dataset's original attribution and review its terms before redistributing the data.

## Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/kahaan1302/Credit-Card-Default-Prediction.git
   cd Credit-Card-Default-Prediction
   ```

2. Create and activate a virtual environment (recommended):
   ```bash
   python -m venv .venv
   ```

   On Windows:
   ```bash
   .venv\\Scripts\\activate
   ```

   On macOS/Linux:
   ```bash
   source .venv/bin/activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Launch Jupyter:
   ```bash
   jupyter notebook
   ```

Run the notebooks in numerical order. Data paths in the main workflow use repository-relative paths (for example, `data/credit_data_clean.csv`).

## Important limitations

- The saved calibrated model artifact is generated by the final notebook but is not currently tracked in the repository. Re-run the final notebook to recreate it locally.
- Earlier experimentation used the available test split for model/threshold exploration. Results from that workflow should therefore be described as exploratory/validation results, not as an untouched final holdout estimate.
- Cost-sensitive results depend on hypothetical relative costs and should not be interpreted as monetary loss estimates.
- Model outputs are estimates for analytical demonstration and are not a substitute for a lender's validated production credit-risk framework, governance, or regulatory review.

## Reproducibility notes

- The final notebook saves `cardsecure_calibrated_model.pkl` in the project root when executed.
- Notebook outputs are retained for review; re-run notebooks in order when reproducing the workflow from a fresh clone.
- The test split was inspected during exploratory and baseline analysis, so it should not be presented as an untouched final test estimate.
- In the tuning notebook, the classification threshold is selected on the validation sample and metrics are reported on that same sample. Treat these as validation diagnostics; an independent holdout set is needed for an unbiased final performance estimate.
