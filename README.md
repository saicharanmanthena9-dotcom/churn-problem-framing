# Customer Churn: ML Problem Framing & Responsible Data Card

**Decision: do not train an ML model yet. Pilot a transparent rule with human review.**

The dataset has 12 rows (5 churned), no dates and no documented source. That is not enough to train or validate a model.

| Deliverable | File |
|---|---|
| Problem-framing memo | [docs/problem-framing-memo.md](docs/problem-framing-memo.md) |
| Responsible data card | [docs/data-card.md](docs/data-card.md) |
| Risk register | [docs/risk-register.md](docs/risk-register.md) |
| Baseline notebook | [notebooks/baseline.ipynb](notebooks/baseline.ipynb) |

## Run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/baseline.ipynb
```
