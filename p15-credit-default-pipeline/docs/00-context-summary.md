# Running Context Summary — credit-default-pipeline (paste into a new chat)

**Project:** `credit-default-pipeline` (POC 1). Predict a calibrated 12-month probability of default on LendingClub loans, explain each decline, deploy on SageMaker, detect drift, retrain with a promotion gate, and demonstrate a rollback. Fictional lender: *OrbitLend*.

**Purpose:** public GitHub portfolio and interview preparation. Every step is documented.

**Working agreement:** same as `payflow-ingest`. One document at a time, stopping for review: problem statement → requirements and data contract → functional design → technical design → test cases → code in small increments. Interview questions after each document. Update this summary, the decision log and the journal at every step.

## Doc status

| # | Doc | Status |
|---|---|---|
| 01 | Problem statement | Draft v0.1, awaiting review |
| 02 | Requirements and data contract | Not started. Needs the Kaggle file |
| 03 | Functional design | Not started |
| 04 | Technical design | Not started |
| 05 | Test cases | Not started |
| 06+ | Code increments | Not started |

## Proposed decisions (details in `decisions.md`)

- D1 Target: 90+ DPD or charge-off within 12 months, 36-month loans only
- D2 Grade, sub-grade, interest rate and instalment are baselines, not features
- D3 Data: Kaggle 2007–2020Q3 file, with 2018Q4 as fallback. Never committed
- D4 Splits follow label availability: v1, v2, v3 deployed Jan 2016, 2017, 2018
- D5 Evidently/PSI and SHAP directly. Model Monitor and Clarify are closed to new customers. SageMaker SDK v3, 3.22.1 or later
- D6 Decline the riskiest 20%, cut-off fixed on the calibration period
- D7 XGBoost first, LightGBM possible

## Open questions

1. Is 12 months long enough? (loan-age plot)
2. Does `last_pymnt_d` include recoveries after charge-off?
3. Snapshot date and FICO columns of the 2020Q3 file
4. How much AUC does D2 cost?
5. Minimum gain needed to promote a challenger
