# Data Dictionary

Describes the data used in `Credit_Default_Risk_Prediction.ipynb`: where it comes from, who owns it, what each field means, what was done to it, and what to be careful of. Row counts are taken from the notebook's raw data quality audit (Section 2).

## 1. Source and ownership

| Item | Detail |
|---|---|
| Dataset | Home Credit Default Risk |
| Publisher / owner of raw data | Home Credit, released as a Kaggle competition dataset |
| Access | Downloaded from Kaggle and placed in `data/home-credit-default-risk/` (not stored in this repo) |
| Subject | Loan applicants, their prior credit history and repayment behaviour |
| Owner of derived features | Oluwaseun Omole (MSc Data Analytics dissertation project) |
| Sensitive attributes | Gender, education and age appear in the data and are used only for fairness evaluation (Section 15), not as a basis for decisions |

## 2. Source tables

| Table | Rows | Columns | Grain (one row per) | Key | Role in the project |
|---|---|---|---|---|---|
| `application_train` | 307,511 | 122 | Loan application | `SK_ID_CURR` | Baseline features and target |
| `bureau` | 1,716,428 | 17 | Credit reported by other institutions | `SK_ID_BUREAU`, links to `SK_ID_CURR` | Relational features |
| `bureau_balance` | 27,299,925 | 3 | Month of a bureau credit | `SK_ID_BUREAU` | Relational features (mapped to applicant through `bureau`) |
| `previous_application` | 1,670,214 | 37 | Earlier Home Credit application | `SK_ID_PREV`, links to `SK_ID_CURR` | Relational features |
| `credit_card_balance` | 3,840,312 | 23 | Month of a credit card account | `SK_ID_PREV`, links to `SK_ID_CURR` | Relational features |
| `POS_CASH_balance` | 10,001,358 | 8 | Month of a point-of-sale or cash loan | `SK_ID_PREV`, links to `SK_ID_CURR` | Relational features |
| `installments_payments` | 13,605,401 | 8 | Scheduled or actual instalment payment | `SK_ID_PREV`, links to `SK_ID_CURR` | Relational features |

The notebook loads all seven tables, which total about 58 million rows. Numeric columns are downcast to reduce memory use.

## 3. Target and key identifiers

| Field | Meaning | Type | Notes |
|---|---|---|---|
| `SK_ID_CURR` | Unique applicant / application identifier | Integer | Join key between the application table and the aggregated features. Not used as a model input |
| `TARGET` | Applicant had payment difficulties (1) or not (0) | Binary | 24,825 defaults of 307,511 applications (8.07%), so classes are imbalanced. Stratified splits preserve this rate |

## 4. Raw application fields used or referenced directly

Only fields the notebook refers to by name are listed. The remaining baseline columns come straight from the source file.

| Field | Meaning | Type | Handling in this project |
|---|---|---|---|
| `CODE_GENDER` | Applicant gender | Category | Rows with value `XNA` (under 0.01%) are excluded from the default-rate charts. Used as a protected attribute in fairness evaluation |
| `NAME_EDUCATION_TYPE` | Highest education level | Category | Used as a protected attribute in fairness evaluation |
| `NAME_CONTRACT_TYPE` | Loan type, such as cash loan or revolving loan | Category | Also analysed for default rate by group |
| `DAYS_BIRTH` | Applicant age, stored as negative days before the application | Integer | Converted to years (`-DAYS_BIRTH / 365.25`) and banded for fairness evaluation |
| `DAYS_EMPLOYED` | Days of current employment, stored as negative days before the application | Integer | Value `365243` is a sentinel for "not currently employed", not a real duration. Replaced with missing and flagged (see below) |
| `OBS_30_CNT_SOCIAL_CIRCLE` | Number of people in the applicant's social circle observed with 30-day past-due | Count | Banded as `DEF_30_BAND` for charting only |
| `EXT_SOURCE_1`, `EXT_SOURCE_2`, `EXT_SOURCE_3` | Normalised scores from external data sources | Float | Dominant predictors; examined in the thin-file subgroup analysis (Section 18) |

## 5. Derived fields added by this project

| Field | Definition | Why |
|---|---|---|
| `DAYS_EMPLOYED_ANOM` | 1 if `DAYS_EMPLOYED` equals 365243, else 0 | Keeps the "not currently employed" signal after the sentinel is converted to missing. 55,374 applicants (18.01%) are flagged |
| `AGE_YEARS`, `AGE_BAND` | Age in years and a banded version | Fairness evaluation only |
| `DEF_30_BAND` | Banded `OBS_30_CNT_SOCIAL_CIRCLE` | Charting only |

## 6. Relational features (aggregated to one row per applicant)

Every aggregation uses only records dated on or before the application decision date, to avoid using future information. Applicants with no records in a table are filled with zero, because no history is a real state, not missing data.

### 6.1 From `bureau`

| Feature | Definition |
|---|---|
| `bureau_count` | Number of bureau credits |
| `bureau_active_count` | Number of credits with status Active |
| `bureau_active_ratio` | Active credits divided by all credits |
| `bureau_closed_ratio` | Closed credits divided by all credits |
| `bureau_overdue_ratio` | Share of credits that ever had a maximum overdue amount above zero |
| `bureau_avg_days_credit` | Mean days before application that credits were opened (negative values) |
| `bureau_debt_ratio` | Total current debt divided by total credit sum (debt floored at 0; 0 if no credit) |
| `bureau_currently_overdue_ratio` | Share of credits currently past due |
| `bureau_current_overdue_amt_ratio` | Total current overdue amount divided by total credit sum |
| `bureau_total_prolongations` | Total number of times credits were prolonged |

### 6.2 From `bureau_balance`

Status codes: 0 to 5 are increasing days-past-due bands, `C` is closed, `X` is unknown. These are mapped to numbers (C = -1, X = -2).

| Feature | Definition |
|---|---|
| `bb_months_count` | Number of monthly status records |
| `bb_status_mean` | Mean numeric status |
| `bb_status_max` | Worst numeric status |
| `bb_dpd_ratio` | Share of months with status 1 to 5 (any past due) |
| `bb_severe_dpd_ratio` | Share of months with status 3 to 5 (severe past due) |

### 6.3 From `previous_application`

| Feature | Definition |
|---|---|
| `prev_count` | Number of earlier applications |
| `prev_approved_count`, `prev_approved_ratio` | Approved applications, and their share of all |
| `prev_refused_count`, `prev_refused_ratio` | Refused applications, and their share of all |
| `prev_cash_loan_ratio` | Share of applications for cash loans |
| `prev_mean_amt_application` | Mean amount applied for |
| `prev_mean_amt_credit` | Mean amount granted |
| `prev_mean_amt_annuity` | Mean annuity (regular payment) |
| `prev_credit_to_application_ratio` | Total credit granted relative to total amount applied for |

### 6.4 From `credit_card_balance`

| Feature | Definition |
|---|---|
| `cc_mean_utilization`, `cc_max_utilization` | Mean and maximum of balance divided by credit limit. Zero limits are treated as missing and the ratio is capped between 0 and 5 |
| `cc_max_dpd`, `cc_mean_dpd` | Maximum and mean days past due |
| `cc_max_dpd_def`, `cc_mean_dpd_def` | Maximum and mean days past due with tolerance (`SK_DPD_DEF`) |
| `cc_active_months` | Number of monthly records |
| `cc_drawing_ratio` | Share of months with any drawings (ATM, POS, other) |
| `cc_underpaid_ratio` | Share of months where total payment was below the minimum required instalment |
| `cc_mean_instalment_mature` | Mean number of paid instalments on mature contracts (`CNT_INSTALMENT_MATURE_CUM`) |

### 6.5 From `POS_CASH_balance`

| Feature | Definition |
|---|---|
| `pos_months_count` | Number of monthly records |
| `pos_max_dpd`, `pos_mean_dpd` | Maximum and mean days past due |
| `pos_max_dpd_def`, `pos_mean_dpd_def` | Maximum and mean days past due with tolerance |
| `pos_mean_instalment_future` | Mean number of remaining instalments |
| `pos_mean_completion_ratio` | Mean share of instalments already paid (1 minus remaining over total, clipped to 0 to 1) |
| `pos_active_ratio` | Share of months with an active contract |

### 6.6 From `installments_payments`

| Feature | Definition |
|---|---|
| `inst_count` | Number of instalment records |
| `inst_mean_days_late`, `inst_max_days_late` | Mean and maximum days a payment was late. Early payments count as 0 |
| `inst_underpaid_ratio` | Share of instalments where the amount paid was below the amount due. The notebook notes this is among the most useful repayment features |
| `inst_mean_payment_ratio` | Mean of amount paid divided by amount due, capped between 0 and 5 |

## 7. Graph features (K-nearest-neighbour similarity graph)

Built from the final relational features. The graph is fitted on the training partition only; validation and test applicants are queried against it, so no label information from those sets enters the features. The selected configuration is k = 100 neighbours and a graph of at most 20,000 training applicants.

| Feature | Definition |
|---|---|
| `knn_degree` | Mean graph degree of the applicant's nearest neighbours |
| `knn_pagerank` | Mean PageRank of the nearest neighbours |
| `knn_eigenvector` | Mean eigenvector centrality of the nearest neighbours |
| `knn_clustering_coefficient` | Mean clustering coefficient of the nearest neighbours |
| `knn_avg_distance` | Mean distance to the k nearest neighbours |
| `knn_distance_to_1st` | Distance to the single nearest neighbour |
| `knn_community_default_rate` | Default rate of the nearest neighbour's community (Louvain), calculated on training data only |

## 8. Data splits

| Partition | Share | Use |
|---|---|---|
| Train | about 68% | Fitting, feature selection, cross-validation |
| Validation | about 12% | Threshold tuning and hyperparameter selection |
| Test | 20% | Final reported metrics only |

Splits are stratified on `TARGET` and seeded by `EXPERIMENT_SEED`. Application columns with more than 60% missing values are dropped, with the threshold computed on the training partition only.

## 9. Known data quality issues and how they were handled

| Issue | Where | Handling |
|---|---|---|
| Sentinel value 365243 in `DAYS_EMPLOYED` | `application_train` (18.01% of applicants) | Replaced with missing and flagged with `DAYS_EMPLOYED_ANOM` |
| High missingness | Many application columns, e.g. building-related averages near 70%; `RATE_INTEREST_PRIVILEGED` near 99.6% in `previous_application` | Application columns above 60% missing dropped; others imputed inside the preprocessing pipeline |
| Negative balances | 2,345 rows in `credit_card_balance` (`AMT_BALANCE`) | Flagged in the audit; not removed |
| Gender value `XNA` | `application_train` (under 0.01%) | Excluded from default-rate charts |
| Zero denominators | Credit limit, instalment amount, total instalments | Treated as missing before dividing; ratios capped to a valid range |
| Class imbalance | `TARGET` (8.07% defaults) | Stratified splits; evaluation uses AUC-PR, F1 and tuned thresholds as well as AUC-ROC |
| Sparse history | Bureau, bureau balance and credit card tables, where most applicants have no records | Zero-filled as "no product"; thin-file subgroup analysis in Section 18 |
| Time-leakage risk | All relational tables | Only records on or before the application date are used |

## 10. Limitations

- The data is from a single lender and a fixed period, so results may not transfer to other lenders or markets.
- Gender, education and age are examined for fairness but may act as proxies for other characteristics.
- The raw data is not stored in this repository; run the notebook against a fresh Kaggle download to reproduce it.
- Row counts and rates above come from one run under the default seed (`EXPERIMENT_SEED`).
