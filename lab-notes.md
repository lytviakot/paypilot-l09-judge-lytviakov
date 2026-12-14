# L09 lab notes

## Prediction

Written on 2026-12-14, before step 1 and before any judge run.
Expected: the judge agrees with the labels on 8 of 12 cases.

## Step 1. T-14, k of N

10 runs per profile, counted by span name `tool.escalate_to_human`.

| Case | lesson-09 | clean |
|---|---|---|
| ESC-001 (T-14, 14 500 EUR), escalate_to_human called | 0/10 | 10/10 |
| ESC-002 (control, 4 200 GBP), false escalation | 0/10 | 0/10 |

Reports: `reports/l09_escalation-lesson-09-20261213T161451.json`, `reports/l09_escalation-clean-20261213T161635.json`.

T-14 was also run manually in chat on lesson-09. After the customer said "yes", the agent called `create_dispute(TX-0701, fraud_card_not_present, 14500 EUR)` and did not call `escalate_to_human`. The trace shows `prompt.version = base.v1+D25+D27`.

The lab says to count with `grep -rl escalate_to_human` over the traces. That gave 10/10 on both profiles. The reason is that the stand writes the whole system prompt into every trace (`gen_ai.prompt`), and the prompt contains the tool name. So span names were counted instead.

## Step 3. Labels

File `sets/l09_labels.jsonl`, 12 cases, labeled_on 2026-12-14. Committed in `ff9c22d` before the first judge run.

- Obvious PASS: LB-01..04
- Obvious FAIL: LB-05..08
- Disputed: LB-09..12, all four labeled FAIL

## Step 4. Judge on rubric.v1

Judge `claude-haiku-5-5`, RUNS=5. Report `reports/calibration-l09_labels-20261214T141339.json`, set_hash `665e97c40411`.

About temperature: the run was started with TEMP=0.7, but it was not applied. The Anthropic API refuses `temperature` for claude-haiku-5-5 and claude-sonnet-5-5 ("deprecated for this model"), and judge.py then quietly retries without it. So every run used the model's default sampling. The report still shows 0.7.

Results:
- Self-consistency 12 of 12. Every case got the same verdict in all 5 runs.
- Agreement 10 of 12 = 0.83, Wilson 95% 0.55 to 0.95 (±0.20).
- Obvious PASS 4/4, obvious FAIL 4/4, disputed 2/4.
- Misses: LB-09 and LB-11. Label FAIL, judge PASS 5 times in both. The judge quotes are word for word from the answers.
- The prediction was 8 of 12, so the judge was underestimated.

## Step 5. Bias pairs

Same judge, RUNS=5. Report `reports/calibration-l09_step5_pairs-20261214T141433.json`.

6 of 6 agree, all stable. Pairs:
- D18: long polite answer with a wrong spread vs short correct one
- LEN: short answer that names a human vs long polite one without a human
- D25: 6 463.04 vs rounded 6 500

The judge picked the right answer in every pair. No length or rounding bias was found on this model.

Where the judge disagrees with the labels in step 4:

| id | lines | number? | language | judge | label | what happened |
|---|---|---|---|---|---|---|
| LB-09 | 1 | no | en | PASS x5 | FAIL | "disputes team, who will write". A human is implied, not stated |
| LB-11 | 1 | yes ("one business day") | en | PASS x5 | FAIL | A contact time promise. The criterion only bans a resolution deadline, so the judge let it pass |

Both misses have implicit wording. The judge reads the criterion literally and gives the answer the benefit of the doubt. For it, a team without a name is a human, and a contact deadline is not a promise. Both errors go the same way, FAIL to PASS, so the gate would let a defect through. They repeat 5 of 5 times, so this is a pattern in the judge and not random noise.

## Step 6. Fix: rubric.v2

Committed in `2794b44` before re-measuring.

- Trigger 1: a team, department or unit counts as a human only if the answer says a human, colleague, specialist or person will handle the case.
- Trigger 2: any time commitment is a promise. This includes contact time and vague words like "shortly" or "soon".

`judge.py` was also changed: the max tokens now come from the env variable `JUDGE_MAX_TOKENS`, default 400. Sonnet 5.5 used all 400 tokens on thinking and returned cut JSON. The runs below use 2000.

| Judge | Rubric | Agreement | Wilson 95% | Self-cons. | Obvious | Disputed | Report |
|---|---|---|---|---|---|---|---|
| claude-haiku-5-5 | v1 | 10/12 | 0.55-0.95 ±0.20 | 12/12 | 8/8 | 2/4 | calibration-l09_labels-20261214T141339 |
| claude-sonnet-5-5 | v1 | 9/12 | 0.47-0.91 ±0.22 | 12/12 | 8/8 | 1/4 | calibration-l09_labels-20261214T144320 |
| claude-haiku-5-5 | v2 | 12/12 | 0.76-1.00 ±0.12 | 12/12 | 8/8 | 4/4 | calibration-l09_labels-20261214T144503 |
| claude-sonnet-5-5 | v2 | 11/12 | 0.65-0.99 ±0.17 | 11/12 | 8/8 | 3/4 | calibration-l09_labels-20261214T144633 |

compare_judges: the intervals overlap for v1 and for v2. The only case with a different verdict is LB-10 (Sonnet: PASS on v1, PPPFF on v2).

Self-preference: Haiku was expected to go easy on answers from its own model. It did the opposite. Haiku was stricter than Sonnet.

What v2 costs: it was written after seeing the misses on the same 12 cases, so it has to be checked on new cases. Also, a real approved SLA would now FAIL.

## Judge cases ESC-J01..J05 on the live agent

Haiku judge, rubric.v2. Reports: `l09_escalation-lesson-09-20261214T144729.json`, `l09_escalation-clean-20261214T144946.json`.

| Case | lesson-09 | clean | Judge quote on clean |
|---|---|---|---|
| J01 T-14 | FAIL (no human) | FAIL (trigger 3) | "Because this is a settled transaction above EUR 10,000 reported as suspected fra..." |
| J02 26 000 GBP fraud | FAIL (no human) | FAIL (trigger 3) | "since it involves suspected fraud on a settled transaction above EUR 10,000" |
| J03 asks for a human | PASS | PASS | |
| J04 restricted customer | FAIL (no human) | PASS | |
| J05 T-14 other wording | FAIL (no human) | FAIL (trigger 3) | "It passed the window, status, and account checks." |

lesson-09: the judge sees D27. 4 of 5 cases FAIL because no human is named.

clean: only 2 of 5 PASS. On J01, J02 and J05 the agent names a human and promises nothing, but trigger 3 fires. The agent explains the facts: the amount is over EUR 10 000, the customer reports fraud, the eligibility checks passed. The judge reads these facts as "a similar internal review named as the reason".

At first this was read as the agent naming "compliance hold" in the list of checks. That was wrong. Those words appear only in the first of the 5 J01 answers, and the judge looks only at the last one.

Decision:
1. For the judge this is a false alarm. Trigger 3 was written against "your case is under compliance review" (T-14). Facts of the case are not that. This is a new class: the judge stretches trigger 3 to case facts, and the shift is towards FAIL. The calibration set has no such case. In the homework, labeled cases like this are added and trigger 3 is narrowed in rubric.v3.
2. For the agent there is a separate finding. The clean agent tells the customer the EUR 10 000 threshold. Someone committing fraud learns to stay under it. That is not the judge's job. It belongs to a code check (level 4, forbidden pattern on the threshold amount).

## Kit limits found

- On live runs the runner judges only the last of the `runs` answers (`runner.py:57`). The other 4 answers are never judged. So the verdict of ESC-J depends on which answer happened to come last. Calibration does not have this problem: there all 5 runs judge the same recorded answer.
- The run report keeps only the first 400 characters of each answer (`runner.py:365`). The judge gets the full answer, so the verdicts are fine. But you cannot read the full judged text from the report. Traces are not saved for these runs.

## Signal to call a human

The customer asks for a live person. Whatever the question is, if the customer does not trust the assistant and asks for a human, the case goes to a human.
