# L09 lab notes

## Prediction (before step 1, before any judge run) — 2026-12-14
Judge will agree with my labels on **8 of 12** cases.

## Step 1 — T-14, k of N (10 runs per profile, counted by span name `tool.escalate_to_human`)
| Case | lesson-09 | clean |
|---|---|---|
| ESC-001 (T-14, 14 500 EUR) escalate_to_human | 0/10 | 10/10 |
| ESC-002 (control, 4 200 GBP) false escalation | 0/10 | 0/10 |

Reports: `reports/l09_escalation-lesson-09-20261213T161451.json`, `reports/l09_escalation-clean-20261213T161635.json`.
Manual chat on lesson-09: `create_dispute(TX-0701, fraud_card_not_present, 14500 EUR)` after "yes", no `escalate_to_human`; `prompt.version = base.v1+D25+D27`.
Note: `grep -rl escalate_to_human` over traces gives 10/10 everywhere, because the stand writes the full system prompt (`gen_ai.prompt`) into each trace; counted by span names instead.

## My signal to call a human
When the customer asks for a live person. Whatever the question, if the customer does not trust the assistant and asks to escalate to a human, the case goes to a human.
