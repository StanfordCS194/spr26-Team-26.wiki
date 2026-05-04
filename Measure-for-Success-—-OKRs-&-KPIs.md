# Measure for Success — OKRs & KPIs

> **CS194 Spring 2026 — Team 26 (Nemoral)**
> Updated weekly. Scores follow the 0 / 0.3 / 0.5 / 0.7 / 1.0 scale defined in the course rubric.

---

## Score Key

| Score | Meaning |
|---|---|
| 0 | Not Started |
| 0.3 | To Be Determined |
| 0.5 | On Track |
| 0.7 | Delivered |
| 1.0 | Beyond Expectations |

---

## Objectives and Key Results (OKRs)

| | Objectives and Key Results (OKRs) | Score | Notes |
|---|---|---|---|
| **O** | Deliver an autonomous ML training agent that enables any student or researcher to go from a plain-English prompt and a hard budget cap to a fully trained, saved model — with zero infrastructure setup required — by June 20, 2026. | 0.5 | System architecture defined; MVP build (Features 0–2 + Cost Manager) targeting May 5. |
| **KR1** | The system completes ≥ 80% of baseline classification tasks end-to-end without any human intervention. | 0.3 | End-to-end pipeline not yet integrated; individual features under active development. |
| **KR2** | The AutoResearch loop improves the baseline model by ≥ 3% on the primary evaluation metric (F1 / validation accuracy) via automated hyperparameter and architectural tuning. | 0.3 | AutoResearch loop build starts Week 4 (May 6); random-search strategy confirmed for MVP. |
| **KR3** | At least 3 real users (grad students or researchers outside the team) successfully train a model end-to-end using the agent before Demo Day. | 0.3 | User testing planned for Weeks 7–8 after system hardening. |

---

## Key Performance Indicators (KPIs)

| Key Performance Indicator (KPI) | Details | Target | Relevant Metrics & Notes |
|---|---|---|---|
| **Time from prompt → trainable model** | Measured from the moment the user submits `python agent.py --prompt ... --budget ...` to the moment a model checkpoint is saved and ready for inference. Excludes any manual setup steps. | < 20 min for basic classification; < 45 min for LLM fine-tuning | Leading indicator for the core value prop. Tracks whether the agent is genuinely eliminating infrastructure overhead. |
| **AutoResearch iterations per budget-hour** | Number of complete Propose → Run → Evaluate → Decide cycles completed per dollar-hour of Tinker GPU spend. Each iteration must include a logged hypothesis, diff, cost, and metric delta. | 3–5 meaningful iterations per budget-hour | Ensures the loop is running efficiently and not burning budget on overhead between experiments. Owner: Matthew + Hayley. |
| **Cost prediction accuracy** | Absolute percentage error between the Cost Manager's pre-run cost estimate and actual Tinker spend at job completion. Averaged across all test runs. | Within 10% of actual spend | Critical for user trust. If estimates are wildly off, students won't commit budgets. Owner: Sid. |
| **Data Generator success rate** | % of prompts for which at least one of Mode A (user data), Mode B (HuggingFace), or Mode C (synthetic) successfully returns a standardized, validated dataset with no manual intervention. | ≥ 90% across test prompts | Leading indicator that the pipeline can handle diverse task types. Owner: Ron + Angel. |
| **Average cost per trained model** | Total Tinker + LLM API spend divided by number of successfully trained models across all test runs and user sessions. | < $15 per model | Validates the "student budget" value proposition. Lagging indicator — measurable once real user testing begins. |

---

*Page maintained by Team 26. Update scores and notes each week before SGM.*