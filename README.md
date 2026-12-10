# Credit Default Risk Prediction

MSc dissertation project: a 3×2 factorial comparison of credit default prediction models
on the [Home Credit Default Risk](https://www.kaggle.com/competitions/home-credit-default-risk)
Kaggle dataset: three feature tiers crossed with two model families, evaluated not just
on accuracy but on interpretability, statistical significance, and fairness.

## What it does

Six models (M1–M6), built from three feature tiers × two model families:

| | Logistic Regression | LightGBM |
|---|---|---|
| Baseline (application data only) | M1 | M2 |
| + Relational (aggregates from 6 linked tables) | M3 | M4 |
| + Relational + Graph (KNN graph topology features) | M5 | M6 |

- **Relational feature engineering** across all 6 linked Home Credit tables (bureau,
  bureau_balance, previous_application, credit_card_balance, POS_CASH_balance,
  installments_payments), with sparsity and multicollinearity diagnostics at each stage
- **Graph feature engineering** via a leak-safe KNN graph featurizer (fit on train,
  transformed on val/test only, so there's no leakage)
- **Leak-safe preprocessing**: L1-regularised feature selection and CV scoring are refit
  within each fold, not on the full dataset first
- **SHAP interpretability** for all six models (TreeExplainer for LightGBM,
  LinearExplainer for logistic regression), with top-15 feature importance and beeswarm
  plots
- **DeLong's test** for statistical significance across 8 pre-specified hypotheses (H01–H08)
  comparing model pairs
- **Fairness evaluation**: demographic parity and equalized odds across protected
  attributes (contract type, gender, education)
- **Multi-seed robustness check** and a **thin-file subgroup analysis** (sparse-history
  applicants) to test whether the relational/graph features specifically help the
  hardest-to-score applicants

## Results

Test set, ranked by AUC-ROC:

| Model | Test AUC-ROC | Test AUC-PR | F1 |
|---|---|---|---|
| Relational (LightGBM) | 0.7758 | 0.2712 | 0.3298 |
| Relational + Graph (LightGBM) | 0.7753 | 0.2714 | 0.3319 |
| Relational (Logistic Regression) | 0.7662 | 0.2524 | 0.3160 |
| Relational + Graph (Logistic Regression) | 0.7661 | 0.2527 | 0.3136 |
| Baseline (LightGBM) | 0.7604 | 0.2481 | 0.3109 |
| Baseline (Logistic Regression) | 0.7496 | 0.2299 | 0.3010 |

Best-performing configuration: **M4, Relational (LightGBM)**. Adding relational aggregates
gave the largest single jump in performance; the graph-topology features added only a
marginal further improvement on top of that.

## Data dictionary

See [`DATA_DICTIONARY.md`](DATA_DICTIONARY.md) for the source tables, field and feature definitions, data quality issues and limitations.

## Tech stack

Python · Pandas · scikit-learn · LightGBM · SHAP · NetworkX · Fairlearn

## Running it yourself

```bash
pip install -r requirements.txt
```

Download the [Home Credit Default Risk dataset](https://www.kaggle.com/competitions/home-credit-default-risk/data)
from Kaggle and place the extracted CSVs in `data/home-credit-default-risk/`, then run
the notebook.

## Notes

Originally built and run in Google Colab with data mounted from Google Drive; this repo
version loads from a local `data/` folder so it runs anywhere.
