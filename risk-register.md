# Risk Register
Likelihood (L) and Impact (I): Low, Medium, High. These are judgement estimates. Status of all risks: Open.

| ID | Risk | L | I | Mitigation | Trigger | Owner |
|---|---|---|---|---|---|---|
| R1 | Overfitting or false confidence from 12 rows | High | High | No ML; report uncertainty | Anyone cites training accuracy as performance | Data lead |
| R2 | Target leakage | Medium | High | Dated snapshots; feature timing audit | A feature cannot be traced to before T | Data engineer |
| R3 | No documented consent or source | High | High | Block real-customer use until documented | Missing approval | Privacy owner |
| R4 | Unfair treatment by spend or plan proxy | Medium | Medium | Compare errors by plan; no service reduction | Recall gap over 10 points | Retention lead |
| R5 | Missed churners (false negatives) | Medium | High | Review mixed signals; track held-out group | Recall below 60% | Retention lead |
| R6 | Unwanted or excessive outreach | Medium | Medium | Contact frequency limit; honour opt-outs | Complaints rise | Retention lead |
| R7 | Behaviour or product drift | Medium | Medium | Weekly input monitoring | Drift threshold crossed | Data lead |
| R8 | Reviewers follow the rule without judgement | Medium | Medium | Record reasons; audit a sample | Almost no overrides | Retention lead |
| R9 | Customer data exposed in a public repo | Low | High | Commit only sample or synthetic data | Real records found | Repo owner |
| R10 | Intervention changes outcomes and biases future labels | High | Medium | Log contacts; keep random held-out group | No contact log | Data lead |
