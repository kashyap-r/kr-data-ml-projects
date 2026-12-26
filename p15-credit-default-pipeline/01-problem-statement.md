# 01 — Problem Statement: Credit Default Pipeline

| | |
|---|---|
| **Project** | `credit-default-pipeline` |
| **Doc status** | Draft v0.1, for review |
| **Date** | 26 Dec 2026 |
| **Next doc** | 02 — Requirements and data contract |

---

## 1. Context

**Fictional company:** *OrbitLend* offers 36-month unsecured personal loans. For each application it must estimate the **probability of default (PD)**, then approve or decline. A declined applicant is owed specific reasons.

LendingClub's public loan data stands in for OrbitLend's loan book. It covers over two million US loans, with application data and final outcomes.

```
 Application ──► PD model ──► Cut-off policy ──► Approve ──► repaid / defaulted
      │              │               │                             │
      │              │               └──► Decline + reasons        │ known 12+ months later
      │              │                                             ▼
      └──────────────┴────────◄──── drift checks, retraining ◄── labels
```

The feedback loop is slow. A wrong price recommendation shows up in a day. A wrong credit decision shows up a year later, after thousands more loans have been approved the same way.

## 2. The Problem

1. **The data contains the answer.** Fields such as total payments received, recoveries, last payment date and *last* FICO score are filled in after the loan is issued. A model that sees them scores brilliantly in testing and is useless on a new application.
2. **Recent loans have no outcome yet.** Dropping loans that are still "Current" keeps the ones that ended early, which distorts the default rate of recent months.
3. **Future labels slip into training.** On 1 January 2016, nobody knew how loans issued in late 2015 would end. Splitting by issue date alone still lets a model learn from outcomes that had not happened.
4. **Ranking is not enough.** Pricing, provisioning and cut-offs use the PD as a number. If the model says 5%, about 5 in 100 such loans should default.
5. **Declines must be explained.** "The model said no" is not a reason an applicant can act on, or one a lender can defend.
6. **Models decay without failing.** Applicants, products and the economy change. The endpoint keeps returning 200 OK while the PDs drift away from reality.
7. **Replacing a model is risky.** Without a promotion rule and a rehearsed rollback, a retrained model that is worse can go live unnoticed.

## 3. Problem Statement (one paragraph, for the interview)

> OrbitLend must decide on loan applications using only what is known on the application date, but its historical data mixes in fields and outcomes that became known later, so naive models look excellent and fail in production. We need a pipeline that predicts a **calibrated 12-month probability of default** from application-time data, is evaluated only with **labels that would have existed at the time**, gives **specific reasons for each decline**, and runs on SageMaker with drift checks, a retraining path that promotes a new model **only when it beats the current one**, and a **tested rollback**.

## 4. Stakeholders

| Stakeholder | What they need |
|---|---|
| **Credit risk** | A PD that ranks well and is numerically right, with performance by issue period |
| **Lending operations** | A clear approve/decline outcome and a cut-off they control |
| **Applicants** | Specific, accurate reasons for a decline and a route to human review |
| **Finance** | 12-month PDs that could feed IFRS 9 provisions |
| **Compliance / model validation** | Documented data, features, decisions, limits and approvals |
| **ML engineering / on-call** | Reproducible training, safe releases, useful alerts, fast rollback, controlled cost |

## 5. What "Default" Means Here

Proposed in [D1](decisions.md#d1-target-12-month-default-on-36-month-loans). A loan is **bad (1)** if it reaches **90 or more days past due, or charge-off, within 12 months of issue**. Otherwise it is **good (0)**.

- **Population:** accepted 36-month loans. 60-month loans are a different risk product and are excluded.
- **Only loans observed for the full 12 months count.** A loan that is still "Current" after its window closed is a good loan, not a missing one. This avoids problem 2.
- **Known weakness:** the file has a final status and a last payment date, not a monthly payment history. The default month must therefore be estimated. If the last payment was in month *L*, the next instalment is missed in *L+1* and reaches 90 days past due around *L+4*. For a loan with no payments at all, use issue month + 4.
- **Check before freezing:** plot cumulative defaults by loan age. If 12 months catches too small a share of lifetime defaults, move to 18 or 24.
- **Secondary label:** charged off at any time in the 36-month life, reported for comparison with published work.

## 6. What the Model May See

The rule is one question per field: **was this value known when the application was scored?** Fields are **allow-listed**, so an unknown or new column is excluded by default.

| Group | Examples | Treatment |
|---|---|---|
| Application | amount, purpose, income, employment length, home ownership | Allowed |
| Bureau at application | `fico_range_low/high`, `dti`, `delinq_2yrs`, `inq_last_6mths`, `revol_util` | Allowed |
| After issue | `total_pymnt`, `recoveries`, `out_prncp`, `last_pymnt_d`, `last_fico_range_low/high`, `hardship_*`, `settlement_*` | **Never a feature** |
| Lender's own decision | `grade`, `sub_grade`, `int_rate`, `installment` | Excluded, used as a baseline (D2) |
| Possible proxies | `zip_code`, `addr_state` | Excluded from v1, reviewed in fairness notes |
| Era markers | bureau fields that exist only for later years | Reviewed: a missing value can reveal the issue year |

`fico_range_*` and `last_fico_range_*` look alike. The first is known at application, the second is not.

## 7. Time-Honest Evaluation

A model deployed on date *T* may use only loans whose 12-month window closed before *T*. Proposed schedule ([D4](decisions.md#d4-split-by-when-the-label-was-known)):

| Model | Deployed | Fit on issues | Calibrate on | Promotion gate | Then "live" on |
|---|---|---|---|---|---|
| v1 | Jan 2016 | Jan 2012 – Mar 2014 | Apr – Sep 2014 | Oct – Dec 2014 | 2016 |
| v2 | Jan 2017 | Jan 2012 – Mar 2015 | Apr – Sep 2015 | Oct – Dec 2015 | 2017 |
| v3 | Jan 2018 | Jan 2012 – Mar 2016 | Apr – Sep 2016 | Oct – Dec 2016 | 2018 |

The newest loan used to fit each model is 21 months older than the first live loan: 12 months waiting for labels, plus 9 months held back for calibration and the gate. That is a real cost and should be visible in the results. Refitting on all labelled loans after the gate would narrow it, at the price of releasing a model the gate never saw.

Loans issued in 2018 finish their window by December 2019, before COVID-19. Loans issued in 2019 are kept apart as a **real drift scenario**.

## 8. Goals

- **G1. Leakage-free data.** An allow-listed data contract, enforced by tests.
- **G2. A useful, calibrated PD.** Compared against simple baselines, not against zero.
- **G3. Reasons for every decline.** SHAP contributions mapped to plain-language reasons.
- **G4. Reproducible delivery.** Tests, then train, register and deploy on SageMaker from code.
- **G5. Controlled change.** Drift checks, a promotion gate and a demonstrated rollback.
- **G6. Controlled cost.** No endpoint outlives its working session.

## 9. Non-Goals

- Real lending decisions, or a claim of regulatory compliance.
- Loss given default, exposure at default, or a full IFRS 9 provision. Only the PD part is built.
- Proving fairness. The data has no protected characteristics such as gender or age, so disparity cannot be measured directly. The project states this limit instead of working around it.
- Correcting for rejected applicants in v1. Reject inference is documented and may become a sensitivity test.
- Real-time feature stores, multi-region deployment, or a user interface.

## 10. Success Metrics

Targets are proposals until requirements are agreed.

| # | Metric | Target |
|---|---|---|
| M1 | Post-issue fields in the feature set | **0**, enforced by a test |
| M2 | Training rows whose label was unknown on the as-of date | **0**, enforced by a test |
| M3 | Ranking on the gate set | AUC above logistic regression, with the 95% interval of the difference above 0. LendingClub grade is also reported |
| M4 | Calibration on the gate set | Mean PD within **±10%** of the observed rate (relative). Live-year drift reported |
| M5 | Declines with valid reasons | **100%** have 1–4 reasons, and SHAP values add up to the model's raw score |
| M6 | Promotion | Only if the challenger beats the champion on the same gate set. A deliberately worse model is **refused** |
| M7 | Rollback to the previous version | **< 10 minutes**, demonstrated |
| M8 | Endpoints left running after a session | **0**, with a budget alarm as backup |
| M9 | Reproducibility | Same data hash, config and seed give the same metrics |

**Leakage alarm:** an AUC above **0.80** is treated as a suspected bug, not a success. As a reference point, one [published out-of-time study](https://www.k-dense.ai/use-cases/lendingclub-36-month-loan-survival-analysis) on 36-month loans reports 0.708 for lifetime default *with* grade and interest rate included. Our target and features differ, so the number is a plausibility check, not a goal.

## 11. Constraints and Assumptions

- **Only approved loans have outcomes.** The model learns from people LendingClub accepted, so it says less about applicants it would have rejected.
- **"Declines" are simulated.** Every loan in the data was approved. The cut-off (D6) shows what the model would have declined.
- **US data, European context.** The loans are American. EU rules shape the design as an exercise and do not apply to the data.
- **SageMaker Model Monitor and Clarify are closed to new customers** ([Model Monitor notice](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor-availability-change.html), [Clarify notice](https://docs.aws.amazon.com/sagemaker/latest/dg/clarify-availability-change.html)). Drift checks and explanations use open-source libraries (D5).
- **Data stays out of Git.** Only download steps, schema and checksums are committed.

## 12. Risks and Open Questions

1. **Window length:** is 12 months long enough? Decided by the loan-age plot in doc 02.
2. **Estimated default month:** does `last_pymnt_d` hold only regular payments, or also recoveries after charge-off? If the latter, some defaults would be dated too late.
3. **Dataset version:** does the 2007–2020Q3 file have the same application-time columns as the 2018Q4 file, and what is its true snapshot date?
4. **Dropping grade and interest rate** will cost accuracy. Is the cleaner story worth it? Proposed yes, and the cost will be measured.
5. **Cut-off:** a fixed decline share is simple. Would expected profit be a better policy for v2?
6. **Promotion on small gains:** how much better must a challenger be to justify a release?

## 13. Glossary

| Term | Meaning |
|---|---|
| **PD** | Probability of default over a stated period |
| **Calibration** | Agreement between predicted probabilities and observed rates |
| **Vintage** | Loans issued in the same period |
| **DPD** | Days past due |
| **Charge-off** | The lender writes the loan off as unlikely to be repaid |
| **Leakage** | Training on information not available at prediction time |
| **As-of date** | The date a model is assumed to be trained. Nothing later may be used |
| **Champion / challenger** | The live model and the candidate to replace it |
| **PSI** | Population stability index, a measure of how far a distribution has shifted |
| **Reject inference** | Methods for estimating how rejected applicants would have behaved |
