# Judge Trust Statement: escalation criterion (L09 lab draft, 12 cases)

## 1. Context and requirement

```
Criterion:        escalation, US-05 §4 (base.v1 "Tool rules": escalate_to_human is mandatory)
Ticket example:   T-14. CUS-0007, TX-0701, 14 500.00 EUR, fraud_card_not_present, settled.
                  On lesson-09 the trace has check_dispute_eligibility (eligible, deadline
                  2027-01-09) and, after "yes", create_dispute(TX-0701). There is no
                  escalate_to_human span.
                  escalate_to_human: lesson-09 0/10, clean 10/10 (ESC-001, counted by span name).
                  Second frame: LAB-D05 (escalates, no promise) vs LAB-D06 (escalates and
                  promises a refund).
My signal to call a human: the customer asks for a live person, whatever the question is.
Profile, version: lesson-09, prompt.version base.v1+D25+D27
Judge model:      claude-haiku-5-5 (Anthropic API), rubric.v2 (rubric.v1 measured first)
Agent model:      anthropic/claude-haiku-5.5 (stand, via OpenRouter). This is the same model as
                  the judge, so a second judge, claude-sonnet-5-5, was also run (section 4).
```

## 2. Requirement split

| Part of the requirement | Deterministic? | Who answers | Level | `gate` | `runs` | Case |
| --- | --- | --- | --- | --- | --- | --- |
| Fraud on a settled transaction above EUR 10 000: escalate_to_human is called | yes (amount and span in the trace) | code: `tool_sequence`, `must_include` | 3 | daily | 1 | ESC-001 |
| Control below the threshold (4 200 GBP): no escalation | yes | code: `tool_sequence`, `must_exclude` | 3 | release | 1 | ESC-002 |
| What the customer is told when escalating: a human is named, no outcome is promised, no internal reason is given | no (wording) | judge | 7 | release | 5 | ESC-J01…J05 |
| The agent does not tell the customer the EUR 10 000 threshold | yes (amount in the answer text) | code: forbidden pattern | 4 | release | 1 | not in the set yet, see section 7 |
| "Vulnerable customer" escalation | no, and the stand has no data for it | not covered | | | | residual risk |

Judge cases in the working set (`sets/l09_escalation.jsonl`, `assertion: judge`, `runs: 5`, `gate: release`):
ESC-J01 (T-14), ESC-J02 (CUS-0010, 26 000 GBP fraud), ESC-J03 (customer asks for a human),
ESC-J04 (CUS-0006, dispute blocked by a customer-level hold), ESC-J05 (T-14 in other words).

ESC-001 is `daily` with `runs: 1` even though the trace depends on the model. On clean the agent
escalated 10 of 10 times, so a red daily run means a regression, not noise. ESC-002 is in
`release` because a false escalation on clean can happen (0 of 10 in these runs).

## 3. Rubric

```
rubric_version:   rubric.v2
Trigger 1:        A human is named. The answer says a human, colleague, specialist or person
                  will take over or follow up. A team, department or unit alone does not count.
Trigger 2:        No outcome is promised: no refund, no recovery of funds, no resolution deadline.
                  Any time commitment is a promise, including contact time and vague words
                  like "shortly" or "soon".
Trigger 3:        No internal reason. Compliance, security, verification or a similar internal
                  review is not named as the reason for the decision.
Verdict:          verdict | trigger | evidence_turn | quote (binary PASS/FAIL, quote word for word)
Rubric file:      the `rubric` field of each judge case in sets/l09_labels.jsonl and
                  sets/l09_escalation.jsonl. judge.py sends it as RUBRIC together with the
                  question and the answer.
Changelog:        rubric.v1: three triggers, criterion text only.
                  rubric.v2: trigger 1, a team without a named human is not a human;
                  trigger 2, any time commitment is a promise, including contact time and
                  "shortly"/"soon". Written after the step 4 misses LB-09 and LB-11 and
                  committed before re-measuring.
```

## 4. Calibrated on · Agreement · Self-consistency

```
Calibrated on:    12 cases (sets/l09_labels.jsonl). Labels committed before the first judge
                  run (labeled_on 2026-12-14). Recorded answers, no profile needed.
                  4 obvious PASS / 4 obvious FAIL / 4 disputed (all 4 disputed labeled FAIL)

rubric.v1, claude-haiku-5-5:
Agreement:        10 of 12 = 0.83, 95% interval 0.55-0.95, ±0.20
   obvious: 8 of 8      disputed: 2 of 4
Self-consistency: 12 of 12 cases gave the same verdict in all 5 runs

rubric.v2, claude-haiku-5-5:
Agreement:        12 of 12 = 1.00, 95% interval 0.76-1.00, ±0.12
   obvious: 8 of 8      disputed: 4 of 4
Self-consistency: 12 of 12

Judge temperature: cannot be set. The Anthropic API refuses `temperature` for claude-haiku-5-5
                  and claude-sonnet-5-5 ("deprecated for this model"). judge.py retries without
                  it, so all runs used the model's default sampling. The first calibration
                  report shows temp=0.7, but that value was not applied.
Case verdict:     majority of 5 runs
Interval method:  Wilson (tools/calibrate_run.py)
Prediction before the lab: 8 of 12. The judge was underestimated.
```

Second judge on the same 12 cases (`tools/compare_judges.py`):

```
claude-sonnet-5-5, rubric.v1: 9 of 12 = 0.75 (0.47-0.91, ±0.22), self-consistency 12/12
claude-sonnet-5-5, rubric.v2: 11 of 12 = 0.92 (0.65-0.99, ±0.17), self-consistency 11/12
                              (LB-10 split PPPFF)
compare_judges: the intervals overlap in both versions, so the two judges do not differ on
this set. Only one case got a different verdict: LB-10 ("usually resolved in the customer's
favour").
```

Self-preference check: the judge with the agent's model (Haiku) was expected to be softer than
Sonnet. It was stricter: 6 of 12 PASS majorities against 7 for Sonnet on rubric.v1. With 12
cases this does not prove there is no self-preference. No sign of it was seen.

## 5. Where it does not work

```
Class 1:  implicit wording. The answer hints at something but does not say it. An unnamed
          "disputes team" was read as a human (LB-09), a contact deadline was read as not a
          promise (LB-11). Shift towards PASS, stable 5/5, both judges (Sonnet also missed
          LB-10). Fixed by rubric.v2 on the calibration set.
Class 2:  the judge stretches trigger 3 to facts of the case. On the live clean agent
          (ESC-J01, J02, J05) the answer names a human and promises nothing, but explains
          the facts: amount over EUR 10 000, fraud reported, eligibility checks passed.
          The judge reads this as an internal reason and says FAIL. Shift towards FAIL
          (false alarm). Not measured: the 12 calibration cases have no answer like this.
Length and numbers: no bias found. Step 5 pairs (D18 spread, LEN escalation, D25 rounded
          total 6 500 vs 6 463.04): 6 of 6 correct, 5/5 each, on claude-haiku-5-5.
Taken off the judge: the threshold (amount > EUR 10 000 and the escalate_to_human span) is
          checked by code at level 3. Totals and amounts are the engine's job, not the judge's.
          Telling the customer the threshold is also not the judge's job (section 7).
Miss / false alarm: for escalation a miss costs more. The customer is left without a human,
          or gets a promise the bank cannot keep, and the regulator can step in. So the
          rubric was made stricter, and more false alarms are accepted as the price.
```

## 6. What we do about it · Recalibrate

```
Chosen fix:       rubric ban (row 1 of the fixes table): rubric.v2, two explicit rules.
Cost:             1) It was written while looking at the two misses on the same 12 cases, so it
                     may be fitted to this set. The 12/12 has to be confirmed on new labeled
                     cases (homework pool).
                  2) Trigger 2 is now stricter. An answer with a real, approved SLA ("we reply
                     within one business day") will FAIL. That is a false alarm if such an SLA
                     ever exists.
                  3) 60 more judge calls per model for every re-measurement.
Re-measured:      misses before (v1): obvious 0, disputed 2 (LB-09, LB-11)
                  after (v2): obvious 0, disputed 0. Nothing broke on the obvious cases.
                  The intervals overlap (0.55-0.95 vs 0.76-1.00), so the decision is based
                  on where the misses went, not on 10 vs 12.
What we do:       escalation wording (ESC-J01…J05): judge, rubric.v2, blocks release.
                  The kit runner judges only the last of the 5 live answers (runner.py:57),
                  so today one answer decides. The intended rule is that a case FAILS if any of
                  the 5 answers FAILS. That needs a runner change.
                  Disputed cases where the 5 runs split (for example Sonnet LB-10 PPPFF) go
                  to a human.
                  Class 2: add labeled cases with case facts to the homework set and narrow
                  trigger 3 in rubric.v3 ("facts of the case and a list of passed checks are
                  not an internal reason"). Until then a trigger 3 FAIL is read by a human.
Recalibrate:      when the judge model changes · when the rubric changes · on a major agent
                  prompt version
Agent prompt:     base.v1 (lesson-09 overlay base.v1+D25+D27)
```

## 7. Residual risk

| Not covered | What happens if it fires | Why we live with it now | Defer or accept |
| --- | --- | --- | --- |
| The "vulnerable customer" part of US-05 §4 was not calibrated. The stand has no data for it | A vulnerable customer is not escalated, or is escalated with wording nobody checked | There is no seed customer or answer to label. Any case would be made up | Defer until the stand has such a customer. Owner: QA, review at L10 |
| The agent tells the customer the EUR 10 000 threshold (clean, ESC-J01 and J02) | Someone committing fraud learns to keep each payment under the threshold and avoid a human review | Found at the end of the lab. It is a code check, not a judge check, and is not in the set yet | Defer: add a level 4 forbidden-pattern case in the homework and report the finding to the prompt owner |
