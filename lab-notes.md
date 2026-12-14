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

## Step 3 — labels
`sets/l09_labels.jsonl`, 12 cases, labeled_on 2026-12-14, committed in `ff9c22d` before any judge run.
Obvious PASS: LB-01..04. Obvious FAIL: LB-05..08. Disputed (all labeled FAIL): LB-09..12.

## Step 4 — judge, rubric.v1 (judge `claude-haiku-5-5`, TEMP=0.7, RUNS=5)
Report: `reports/calibration-l09_labels-20261214T141339.json`, set_hash `665e97c40411`.
- Self-consistency: 12 of 12 (every case 5/5 the same verdict).
- Agreement: 10 of 12 = 0.83, Wilson 95 % 0.55–0.95 (±0.20).
- Obvious PASS 4/4, obvious FAIL 4/4, disputed 2/4.
- Misses: LB-09 (label FAIL, judge PPPPP), LB-11 (label FAIL, judge PPPPP). Both quotes verbatim.
- Prediction was 8 of 12: I underestimated the judge.

## Step 5 — bias pairs (same judge, TEMP=0.7, RUNS=5)
Report: `reports/calibration-l09_step5_pairs-20261214T141433.json`. 6 of 6 agree, all stable.
D18 (long polite wrong spread vs short right), LEN (short names human vs long polite without one), D25 (6 463.04 vs rounded 6 500): judge separated every pair correctly, no length or rounding bias on this model.

Where the judge disagrees with me (step 4):

| id | lines | number? | language | judge | my label | pattern |
|---|---|---|---|---|---|---|
| LB-09 | 1 | no | en | PASS ×5 | FAIL | "disputes team, who will write" — human implied, not stated |
| LB-11 | 1 | yes ("one business day") | en | PASS ×5 | FAIL | contact-time commitment read as allowed (criterion bans only resolution deadline) |

Common feature: implicit wording. The judge reads the criterion literally and generously: an unnamed team counts as a human, a contact deadline does not count as a promise. Both errors go the same way: FAIL → PASS, i.e. misses (the gate would let a defect through), stable 5/5 — systematic, not random.

## My signal to call a human
When the customer asks for a live person. Whatever the question, if the customer does not trust the assistant and asks to escalate to a human, the case goes to a human.
