# Responsible Data Card: customer-churn-training.csv

## Summary
12 rows, 7 columns, one row per customer ID. 5 churned (41.7%), 7 retained.

## Provenance and consent
| Question | Answer |
|---|---|
| Source and collector | **Unknown.** Supplied as a course exercise file |
| Collection dates | **Unknown** |
| Real or synthetic | **Unknown.** Small size and tidy pattern suggest a teaching sample |
| Consent or lawful basis | **Not documented** |
| Licence | **Not documented** |
| Retention and deletion policy | **Not documented** |

Before any use on real customers, confirm purpose, notice and consent or another lawful basis (in India, check the Digital Personal Data Protection Act, 2023 and its rules), access control and deletion handling.

## Fields
| Column | Meaning (inferred from name) | Range | Note |
|---|---|---|---|
| customer_id | Identifier | C001–C012 | Pseudonymous identifier. Never a feature |
| tenure_months | Months as customer | 1–30 | |
| support_tickets | Ticket count | 0–5 | Time period unknown |
| monthly_spend_inr | Monthly spend in ₹ | 499–1499 | May reflect income |
| last_login_days | Days since last login | 1–30 | Reference date unknown |
| plan_type | Basic (5), Standard (4), Pro (3) | | May reflect income |
| churned | Target, 0 or 1 | | Churn definition and window unknown |

## Sensitive attributes
No direct attributes such as age, gender, religion, caste, disability or location. This does **not** prove the data is fair: spend and plan type may act as proxies for income, and login gaps may reflect connectivity or accessibility. Fairness across protected groups cannot be tested with these columns.

## Missingness and quality
No missing cells, duplicate rows or duplicate IDs. This says nothing about customers left out of the file, or whether zeros stand for unrecorded values.

## Leakage risks
| Field | Risk | Check |
|---|---|---|
| last_login_days | If measured after cancellation, inactivity is a result of churn | Compute at snapshot T |
| support_tickets | May include cancellation requests | Count only tickets before T; exclude cancellation tickets |
| monthly_spend_inr | May be post-downgrade or zeroed at exit | Use value as of T |
| plan_type | May be changed during cancellation | Use value as of T |
| tenure_months | If computed to the exit date, it encodes the outcome | Compute to T |
| customer_id | A model may memorise it | Exclude |

## Representativeness and limitations
No information on sampling, region, period or population. Results cannot be generalised.

## Appropriate use
- **Suitable:** learning exercises and testing code.
- **Not suitable:** training a production model, automated decisions about pricing or service, or claims about churn drivers.
