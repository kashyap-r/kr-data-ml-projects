# 2026-12-26 — Framing the problem

**Goal:** turn a four-line project brief into a problem worth solving.
**Output:** [problem statement v0.1](../01-problem-statement.md), [decision log](../decisions.md), [domain primer](../domain-primer.md)

## How the brief changed

| The brief said | It became | Because |
|---|---|---|
| Define "default" | 90+ DPD or charge-off within 12 months, on 36-month loans | A PD needs a period, and the period decides how soon a model can be retrained |
| Remove fields known after issue | An allow-list, plus removing LendingClub's grade and rate | A block-list misses the field nobody noticed. Grade is another model's answer |
| Test on later loans | Train only on labels known by the deployment date | A later test set does not stop future outcomes entering training |
| SHAP reasons for each decline | First define a cut-off | A model outputs a probability. Without a policy there are no declines |
| Add drift checks on SageMaker | Open-source checks | Model Monitor is closed to new customers |
| Read up on the EU AI Act | Also cover the Consumer Credit Directive | The AI Act duties moved to December 2027. The directive already applies |

## Not yet known

Nothing has been checked against the data itself. The snapshot dates, the FICO columns in the newer file and the meaning of `last_pymnt_d` come from documentation or other people's work. They are the first task in the next step.

## Next

Review v0.1, settle D1 and D2, then write requirements and the data contract with the real file in hand.
