# credit-default-pipeline

A credit default model taken through its full life: define the target, train, calibrate, explain, deploy on SageMaker, detect drift, retrain, promote and roll back.

**Status:** problem statement in review. There is no code or model result in this repo yet.

## The question

Given only what a lender knows on the day someone applies, how likely is that person to default, and can the system that answers be trusted, explained and safely replaced?

Many public notebooks on LendingClub data report scores that would not survive production, for three reasons this project is built around:

1. **Leakage.** The file mixes application data with fields updated for years after the loan was issued.
2. **Labels from the future.** Testing on later loans is not enough. On the day a model is trained, the outcome of recent loans is not known yet.
3. **Learning the lender's own answer.** LendingClub's grade and interest rate already contain its risk model.

## Life cycle

```mermaid
flowchart LR
    A[Raw loans] --> B[Data contract<br/>allow-listed fields]
    B --> C[Label and<br/>as-of split]
    C --> D[Train and<br/>calibrate]
    D --> E{Promotion<br/>gate}
    E -->|pass| F[Model registry]
    E -->|fail| X[Keep champion]
    F --> G[Endpoint:<br/>PD + reasons]
    G --> H[Drift checks]
    H -->|retrain| C
    F -.->|rollback| G
```

## Documents

| # | Document | Status |
|---|---|---|
| 00 | [Context summary](docs/00-context-summary.md) | Living document |
| 01 | [Problem statement](docs/01-problem-statement.md) | Draft v0.1, in review |
| 02 | Requirements and data contract | Not started |
| 03 | Functional design | Not started |
| 04 | Technical design | Not started |
| 05 | Test cases | Not started |
| 06+ | Code increments | Not started |

Supporting: [decision log](docs/decisions.md) · [domain primer](docs/domain-primer.md) · [journal](docs/journal/)

## Data

LendingClub's public loan data, downloaded from Kaggle. **The data is not in this repo**, because its redistribution terms are unclear. See decision D3.

## Limits

This is a portfolio project on historical US loans. It is not a lending product, and nothing here is legal advice.
