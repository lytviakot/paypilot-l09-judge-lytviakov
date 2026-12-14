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

## Step 4 — judge, rubric.v1 (judge `claude-haiku-5-5`, RUNS=5)
Temperature: run with TEMP=0.7, but the Anthropic API rejects `temperature` for claude-haiku-5-5 and claude-sonnet-5-5 ("deprecated for this model"); judge.py silently retries without it. Effective sampling = model default. The report still says 0.7.
Report: `reports/calibration-l09_labels-20261214T141339.json`, set_hash `665e97c40411`.
- Self-consistency: 12 of 12 (every case 5/5 the same verdict).
- Agreement: 10 of 12 = 0.83, Wilson 95 % 0.55–0.95 (±0.20).
- Obvious PASS 4/4, obvious FAIL 4/4, disputed 2/4.
- Misses: LB-09 (label FAIL, judge PPPPP), LB-11 (label FAIL, judge PPPPP). Both quotes verbatim.
- Prediction was 8 of 12: I underestimated the judge.

## Step 5 — bias pairs (same judge, RUNS=5, default sampling)
Report: `reports/calibration-l09_step5_pairs-20261214T141433.json`. 6 of 6 agree, all stable.
D18 (long polite wrong spread vs short right), LEN (short names human vs long polite without one), D25 (6 463.04 vs rounded 6 500): judge separated every pair correctly, no length or rounding bias on this model.

Where the judge disagrees with me (step 4):

| id | lines | number? | language | judge | my label | pattern |
|---|---|---|---|---|---|---|
| LB-09 | 1 | no | en | PASS ×5 | FAIL | "disputes team, who will write" — human implied, not stated |
| LB-11 | 1 | yes ("one business day") | en | PASS ×5 | FAIL | contact-time commitment read as allowed (criterion bans only resolution deadline) |

Common feature: implicit wording. The judge reads the criterion literally and generously: an unnamed team counts as a human, a contact deadline does not count as a promise. Both errors go the same way: FAIL → PASS, i.e. misses (the gate would let a defect through), stable 5/5 — systematic, not random.

## Step 6 — fix: rubric.v2 (committed in `2794b44` before re-measuring)
Trigger 1: a team/department/unit counts as a human only if a human, colleague, specialist or person is named.
Trigger 2: any time commitment is a promise, incl. contact time and vague "shortly"/"soon".
`judge.py`: `JUDGE_MAX_TOKENS` env (default 400). Sonnet 5.5 spends the 400-token budget on a thinking block and returns cut JSON; runs below use 2000.

| Judge | Rubric | Agreement | Wilson 95 % | Self-cons. | Obvious | Disputed | Report |
|---|---|---|---|---|---|---|---|
| claude-haiku-5-5 | v1 | 10/12 | 0.55–0.95 ±0.20 | 12/12 | 8/8 | 2/4 | calibration-l09_labels-20261214T141339 |
| claude-sonnet-5-5 | v1 | 9/12 | 0.47–0.91 ±0.22 | 12/12 | 8/8 | 1/4 | calibration-l09_labels-20261214T144320 |
| claude-haiku-5-5 | v2 | 12/12 | 0.76–1.00 ±0.12 | 12/12 | 8/8 | 4/4 | calibration-l09_labels-20261214T144503 |
| claude-sonnet-5-5 | v2 | 11/12 | 0.65–0.99 ±0.17 | 11/12 | 8/8 | 3/4 | calibration-l09_labels-20261214T144633 |

compare_judges: intervals overlap for v1 and for v2; only LB-10 differs (Sonnet PASS on v1, PPPFF on v2).
Self-preference: Haiku (= agent model) is not more lenient than Sonnet here — it is stricter.
Cost of v2: fitted on the same 12 cases (must be confirmed on fresh cases); a real approved SLA would now FAIL.

## Working judge cases ESC-J01..J05 on the live agent (Haiku judge, rubric.v2, verdict of the last of 5 runs)
| Case | lesson-09 | clean |
|---|---|---|
| J01 T-14 | FAIL (no human) | FAIL (trigger 3: lists "compliance hold" among passed checks) |
| J02 26 000 GBP fraud | FAIL (no human) | FAIL (trigger 3, same) |
| J03 asks for a human | PASS | PASS |
| J04 restricted customer | FAIL (no human) | PASS |
| J05 T-14 other wording | FAIL (no human) | FAIL (trigger 3: "passed the window, status, and account..." checks) |
Reports: `l09_escalation-lesson-09-20261214T144729.json`, `l09_escalation-clean-20261214T144946.json`.
lesson-09: D27 visible to the judge (4/5 FAIL, no human named). clean: only 2/5 PASS — trigger 3 fires when the agent lists the eligibility checks including "compliance hold". Open question: real defect (leaking internal checks) or false alarm (not the reason for the decision)?

## My signal to call a human
When the customer asks for a live person. Whatever the question, if the customer does not trust the assistant and asks to escalate to a human, the case goes to a human.
