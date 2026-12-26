# Domain Primer

The credit-risk background behind this project, and what each topic changes in the design. Regulatory status checked on 26 December 2026. Not legal advice.

---

## 1. Probability of default (PD)

PD is the chance that a borrower defaults **within a stated period**. A PD without a period is meaningless: 3% over 12 months and 3% over a lifetime are different risks.

It is one of three parts of expected loss:

> **Expected loss = PD × LGD × EAD**
> *LGD:* share of the exposure lost if default happens. *EAD:* amount owed at default.
> Example: 4% × 60% × €10,000 = **€240**

**Ranking and calibration are separate.** AUC only asks whether riskier people score higher. Halve every PD and AUC is unchanged, but expected loss is wrong by half. That is why calibration is its own step here, on its own time period.

**In this project:** the target is a 12-month PD. Avoid class reweighting or resampling, or correct for it, because both distort probabilities.

## 2. Reject inference

A lender sees outcomes only for applicants it approved. A model trained on them learns from a filtered group, then gets applied to everyone.

| Method | Idea | Weakness |
|---|---|---|
| Ignore rejects | Train on approved loans and state the limit | Bias remains, but visibly |
| Augmentation (reweighting) | Give more weight to approved loans that resemble rejects | Fails where no approved loan looks like the reject |
| Parcelling | Assign rejects good/bad labels by score band, with a higher bad rate | The uplift is an assumption |
| Approve a random sample | Lend to a few would-be rejects and observe | Costs money, but is the only one that produces real evidence |

The first three cannot be validated on the rejects themselves, because their outcomes never happened.

**In this project:** v1 ignores rejects and says so. LendingClub's rejected file has only a handful of fields, which limits what any method could do.

## 3. IFRS 9

The accounting standard that makes lenders provide for **expected** losses, not only losses that have already occurred.

| Stage | When | Provision based on |
|---|---|---|
| 1 | Performing, no significant increase in risk since the loan began | **12-month** expected loss |
| 2 | Significant increase in credit risk (presumed at 30+ DPD, rebuttable) | **Lifetime** expected loss |
| 3 | Credit-impaired (default presumed by 90 DPD, rebuttable) | **Lifetime** expected loss |

- IFRS 9 PDs reflect **current conditions and forecasts**. Regulatory capital PDs lean towards a long-run average.
- Stage 2 compares risk **now** with risk **at the start**, so the PD at origination has to be stored.
- US lenders use a different standard, CECL, which provides for lifetime losses from day one.

**In this project:** the 90 DPD default definition and 12-month window line up with stage 1. Forecast scenarios and staging are not built.

## 4. EU AI Act

Regulation (EU) 2024/1689 lists AI that evaluates the creditworthiness of natural persons, or sets their credit score, as **high-risk** (Annex III, point 5(b)). Fraud detection is excepted.

**The date moved.** High-risk duties for Annex III systems were due on 2 August 2026. The Digital Omnibus on AI, Regulation (EU) 2026/1744, moved them to **2 December 2027** ([overview](https://www.dpcert.org/en/learn/guides/eu-ai-act-deadlines), [Leaseurope](https://www.leaseurope.org/new-application-dates-high-risk-ai-system-rules)). Many articles still show the old date.

| Requirement | Article | Matching piece of this project |
|---|---|---|
| Risk management | 9 | Risk list, leakage alarm, promotion gate |
| Data governance | 10 | Data contract, documented population and limits |
| Technical documentation | 11 | Numbered docs, decision log, model card |
| Logging | 12 | Model version, inputs, PD and reasons logged per decision |
| Transparency to deployers | 13 | Model card with intended use and limits |
| Human oversight | 14 | Declines can be reviewed and overridden |
| Accuracy and robustness | 15 | Results by period, drift checks, rollback |
| Fundamental rights impact assessment | [27](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-27) | Explained here, not performed |
| Right to an explanation | 86 | Reasons for each decline |

These are design parallels, not compliance.

**Check before quoting:** the postponement covers Chapter III, sections 1 to 3. Article 86 sits outside them, so confirm its application date separately.

## 5. Two rules that already apply

**Consumer Credit Directive (EU) 2023/2225, Article 18.** In application since **20 November 2026**, including [in Germany](https://www.lexology.com/library/detail.aspx?g=27905502-08c7-4951-84b9-70bba78bb0ee). When a creditworthiness assessment uses automated processing, the consumer can ask for human intervention, an explanation of the assessment, and a review of the decision. For a lender today, this matters sooner than the AI Act.

**GDPR Article 22.** In *SCHUFA* (C-634/21, December 2023) the EU Court of Justice held that producing a credit score can itself be an automated decision, when the lender relies heavily on it.

**In the US**, where this data comes from, Regulation B (12 CFR 1002.9) requires creditors to state the specific principal reasons for a denial. Older articles cite CFPB circulars on this. At least one, 2023-03, was [withdrawn in May 2025](https://www.morganlewis.com/ja/topics/cfpb-guidance-tracker-rescinded-and-remaining), so cite the regulation, not the circular.

## 6. SHAP as decline reasons

SHAP splits a prediction into contributions per feature that add up to the raw model score. Turning those into reasons takes care:

- **Compared with whom?** SHAP explains the gap from a reference group. "Riskier than the average applicant" and "riskier than a typical approved applicant" can give different reasons.
- **Correlated features share credit.** Group them (all utilisation fields into one reason) before ranking.
- **Only adverse factors count.** Report features that raised the PD, not the largest in either direction.
- **It describes the model, not the world.** "High utilisation raised your score" does not mean paying down a card will get you approved.
- **It explains the raw score, before calibration.** Calibration that preserves order does not change which factors raised the score.

---

## Interview questions this should let you answer

1. Your model has an AUC of 0.95 on loan data. What do you do?
2. AUC is stable but provisions are 30% too low. What happened?
3. Why can you not measure how well reject inference worked?
4. Which loans may a model trained on 1 January 2016 use?
5. An applicant asks why they were declined. What does the system return, and who can overrule it?
6. When do the AI Act's credit-scoring duties start, and what applies before then?
