# Decision Log

Each entry records what was chosen, why, what it costs, and what would change it. **Proposed** means awaiting review.

| # | Decision | Status |
|---|---|---|
| D1 | Target: 12-month default on 36-month loans | Proposed |
| D2 | Exclude LendingClub's grade and interest rate | Proposed |
| D3 | Use the 2007–2020Q3 file | Proposed, needs data checks |
| D4 | Split by when the label was known | Proposed |
| D5 | Open-source drift checks and SHAP, not Model Monitor or Clarify | Proposed |
| D6 | Decline the riskiest 20% | Proposed |
| D7 | XGBoost first | Proposed, final in technical design |

---

## D1. Target: 12-month default on 36-month loans

**Choice:** 90+ days past due or charge-off within 12 months of issue.

| Option | For | Against |
|---|---|---|
| **12 months (proposed)** | Matches the 12-month PD used in IFRS 9 stage 1. Labels arrive after one year, so retraining can be demonstrated several times | Misses later defaults. The default date must be estimated |
| 24 months | Catches more defaults | Two-year label delay, fewer retraining cycles |
| Lifetime (36 months) | Uses final status directly, comparable with published work | Three-year delay: a model deployed in Jan 2016 could learn only from loans issued up to 2012 |

**Would change it:** the loan-age plot showing that 12 months captures too few defaults to be useful.

## D2. Exclude LendingClub's grade and interest rate

**Choice:** `grade`, `sub_grade`, `int_rate` and `installment` are not features. `sub_grade` alone is a baseline.

**Why:** they are outputs of LendingClub's own risk assessment. A new lender would not have them, and reasons such as "your interest rate was high" are circular.

**Cost:** lower AUC. One run with these fields included will measure how much. The model may not beat LendingClub's grade, and the result will be reported either way.

## D3. Use the 2007–2020Q3 file

**Choice:** [Lending Club 2007–2020Q3](https://www.kaggle.com/datasets/ethon0426/lending-club-20072020q1) for loans. The [2007–2018Q4 set](https://www.kaggle.com/datasets/wordsforthewise/lending-club) is the fallback, and the source of rejected applications.

**Why:** the older file reportedly stops observing loans in March 2019, and the newer one around October 2020. The extra 18 months let the 2018 vintage finish its 12-month window and add a real shock for the drift stage.

**To verify on the data:** snapshot date (latest payment month), presence of application-time FICO columns, column names, duplicates.

**Licence:** Kaggle lists the newer file as "Other (specified in description)" without clear terms, and the publisher of the older one notes a terms-of-service popup at LendingClub. So raw data and row-level samples are never committed. A [CC BY 4.0 derivative on Zenodo](https://zenodo.org/records/11295916) exists, but it removed unresolved loans and lacks the payment dates that D1 needs.

## D4. Split by when the label was known

**Choice:** for a model deployed on date *T*, use only loans whose full window closed before *T*. Fit, calibration and gate periods follow each other in time.

**Why:** splitting by issue date alone lets a model learn from outcomes that had not happened yet.

**Cost:** the newest loans used for fitting are 21 months old at deployment, so scores will look worse than in most published notebooks.

## D5. Open-source drift checks and SHAP, not Model Monitor or Clarify

**Choice:** a scheduled job that computes PSI and data-quality checks (Evidently or own code) and publishes to CloudWatch. SHAP runs directly in the inference code.

**Why:** AWS has closed [Model Monitor](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor-availability-change.html) and [Clarify](https://docs.aws.amazon.com/sagemaker/latest/dg/clarify-availability-change.html) to new customers. AWS's own replacement guidance points to Evidently with MLflow, and to the SHAP library.

**Related:** SageMaker Python SDK v3 [removed `Estimator`, `Model` and `Predictor`](https://github.com/aws/sagemaker-python-sdk/discussions/5357) in favour of `ModelTrainer` and `ModelBuilder`, so most older tutorials no longer run. Require version 3.22.1 or later: earlier v3 releases are [reported](https://letsdatascience.com/news/aws-patches-sagemaker-python-sdk-bug-that-could-expose-train-c144d888) to have a default-bucket flaw, CVE-2026-149929. Always pass our own bucket explicitly.

## D6. Decline the riskiest 20%

**Choice:** set the cut-off on the calibration period so that the 20% of loans with the highest PD are declined, then hold that PD value fixed.

**Why:** a PD is not a decision. Some rule is needed before "reasons for each decline" means anything. A fixed share is easy to explain, and a fixed PD value makes drift visible as a changing decline rate.

**Would change it:** an expected-profit rule in v2.

## D7. XGBoost first

**Choice:** XGBoost for the first version, behind an interface that allows LightGBM.

**Why:** AWS maintains an XGBoost container for SageMaker, so there is less to build and patch. The two libraries usually perform similarly on tables of this size, and the data work will matter more.

**Would change it:** a clear LightGBM advantage in accuracy or training time on this data.
