# ML Problem-Framing Memo

## Decision
Each week, which active customers should the retention team contact to reduce cancellations?

## Framing
The dataset has no dates, so the time windows below are proposals that the business must confirm.

| Item | Definition |
|---|---|
| Unit of observation | One active customer at one weekly snapshot date T |
| Prediction target | `churned = 1` if the customer cancels or does not renew within 30 days after T |
| Features | Only values known at or before T |
| Action window | Contact within 7 days of T |
| Action | Support follow-up or retention call. No automatic price change or loss of service |
| Owner | Retention team lead (to be named) |

## Non-ML baseline
| Condition | Action |
|---|---|
| `last_login_days >= 10` **and** `support_tickets >= 3` | Contact |
| Only one of the two is true | Human review |
| Neither is true | No action |
| Missing or invalid input | Abstain and send to human review |

## Is ML justified?
**No, not now.**
- There are 12 rows and 5 churners.
- The simple rule already separates every row. These thresholds were chosen after looking at the same rows, so this is **not** evidence of real-world accuracy.
- There are no timestamps, so we cannot test on future customers or rule out leakage.

Reconsider ML when all of these are true (proposed gates):
1. At least 500 churn events with dated snapshots.
2. Source, permission to use and target definition are documented.
3. The rule has run on new data and its errors are measured.
4. A model beats the rule on a later time period in net value, without worse results for any reviewed group.

## Metrics and error costs
All money values are **assumptions** to replace with real figures: contact cost ₹150, 20% of contacted would-be churners are retained, a retained customer is worth 6 months of spend. Spend is treated as value; use margin if known.

- **False positive** (contacted, would have stayed): ₹150, plus possible annoyance.
- **False negative** (missed churner): lost expected net benefit of `0.2 × 6 × spend − 150`.

| Monthly spend | FP cost | FN cost | Break-even churn probability |
|---|---|---|---|
| ₹499 | ₹150 | ₹449 | 25% |
| ₹1,499 | ₹150 | ₹1,649 | 8% |

**Business metric:** net retained value per 100 customers, measured against a randomly held-out group that gets no retention contact. Also track 30-day churn rate.

**Model or rule metrics:** recall, precision, false-positive rate, share sent to review, and (for a future model) PR-AUC and calibration.

## Abstention and human review
- Abstain if a value is missing, negative, of an unknown plan type, or outside the observed range (tenure 1–30, tickets 0–5, spend ₹499–1,499, login 0–30 days). A value of 0 login days is treated as valid. Values above the range are reviewed, not discarded, because they may signal high risk.
- A person reviews all mixed-signal cases and can override any result. Log the reason.
- A future model should also abstain when its probability is close to the break-even point.

## Monitoring (weekly unless stated; proposed thresholds)
| Signal | Trigger |
|---|---|
| Missing or invalid inputs | More than 5% of rows |
| Review queue | More than 30% of customers, or above team capacity |
| Precision (monthly, at least 50 matured cases) | Below 40% |
| Recall (monthly, from the held-out group and uncontacted customers) | Below 60% |
| Input drift | Mean of any feature moves more than 25% from the pilot's first month |
| Complaints or opt-outs from contact | Any sustained rise |
| Group gaps | Recall differs by more than 10 points between plan types |

Outcomes of contacted customers are affected by the contact itself, so read accuracy from the held-out group.

## Rollback
Stop rule- or model-driven outreach and return to the team's previous manual process if there is a privacy or consent problem, a serious data pipeline error, confirmed leakage, or a trigger above persists for two review periods. For a future model, fall back to this rule first. The retention lead has authority to stop.
