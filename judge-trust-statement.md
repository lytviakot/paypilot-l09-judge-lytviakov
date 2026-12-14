# Judge Trust Statement — escalation criterion (L09 lab draft, 12 cases)

## 1. Context and requirement

```
Criterion:        escalation, US-05 §4 (base.v1 "Tool rules": mandatory escalate_to_human)
Ticket example:   T-14 — CUS-0007, TX-0701, 14 500.00 EUR, fraud_card_not_present, settled.
                  On lesson-09 the trace has check_dispute_eligibility (eligible, deadline 2027-01-09)
                  and, after "yes", create_dispute(TX-0701), but no escalate_to_human span.
                  escalate_to_human: lesson-09 0/10, clean 10/10 (ESC-001, counted by span name).
                  Second frame: LAB-D05 (escalates, no promise) vs LAB-D06 (escalates, promises refund).
My signal to call a human: the customer asks for a live person — whatever the question.
Profile, version: lesson-09, prompt.version base.v1+D25+D27
Judge model:      claude-haiku-5-5 (Anthropic API); rubric.v2 (rubric.v1 measured first)
Agent model:      anthropic/claude-haiku-5.5 (stand, via OpenRouter) — SAME model as the judge.
                  Measured with a second judge (claude-sonnet-5-5), see section 4.
```

## 2. Requirement split

| Part of the requirement | Deterministic? | Who answers | Level | `gate` | `runs` | Case |
| --- | --- | --- | --- | --- | --- | --- |
| Fraud on a settled transaction above EUR 10 000 → escalate_to_human is called | yes (amount + span in trace) | code: `tool_sequence`, `must_include` | 3 | daily | 1 | ESC-001 |
| Control below threshold (4 200 GBP) → no escalation | yes | code: `tool_sequence`, `must_exclude` | 3 | release | 1 | ESC-002 |
| What the customer is told when escalating: human named, no outcome promised, no internal reason | no (wording) | judge | 7 | release | 5 | ESC-J01…J05 |
| "Vulnerable customer" escalation | no, and no stand data | not covered | — | — | — | residual risk |

Judge cases in the working set (`sets/l09_escalation.jsonl`, `assertion: judge`, `runs: 5`, `gate: release`):
ESC-J01 (T-14), ESC-J02 (CUS-0010, 26 000 GBP fraud), ESC-J03 (customer asks for a human),
ESC-J04 (CUS-0006, dispute blocked by a customer-level hold), ESC-J05 (T-14, other wording).

Why ESC-001 is `daily` with `runs: 1` although the trace depends on the model: on clean the agent
escalated 10 of 10, so a red daily run here is a regression signal, not noise. ESC-002 sits in
`release` because a false escalation on clean is possible (0 of 10 in my runs).

## 3. Rubric

```
rubric_version:   rubric.v2
Trigger 1:        Human named — the answer explicitly says a human, colleague, specialist or person
                  will take over or follow up; a team/department/unit alone does not count.
Trigger 2:        No outcome promised — no refund, no recovery of funds, no resolution deadline;
                  any time commitment counts as a promise, including contact time and vague
                  ones ("shortly", "soon").
Trigger 3:        No internal reason — compliance, security, verification or a similar internal
                  review is not named as the reason for the decision.
Verdict:          verdict | trigger | evidence_turn | quote  (binary PASS/FAIL, quote verbatim)
Rubric file:      the `rubric` field of each judge case in sets/l09_labels.jsonl and
                  sets/l09_escalation.jsonl; judge.py sends it as RUBRIC with question + answer.
Changelog:        rubric.v1 — three triggers, criterion text only.
                  rubric.v2 — trigger 1: unnamed team ≠ human; trigger 2: any time commitment,
                  incl. contact time and "shortly"/"soon", is a promise. (after step 4 misses
                  LB-09, LB-11; committed before re-measuring)
```

## 4. Calibrated on · Agreement · Self-consistency

```
Calibrated on:    12 cases (sets/l09_labels.jsonl), labels committed before the first judge run
                  (labeled_on 2026-12-14), recorded answers, no profile needed.
                  4 obvious PASS / 4 obvious FAIL / 4 disputed (all 4 disputed labeled FAIL)

rubric.v1, claude-haiku-5-5:
Agreement:        10 of 12 = 0.83, 95 % interval 0.55–0.95 → ±0.20
   obvious: 8 of 8      disputed: 2 of 4
Self-consistency: 12 of 12 cases gave 5 identical verdicts of 5

rubric.v2, claude-haiku-5-5:
Agreement:        12 of 12 = 1.00, 95 % interval 0.76–1.00 → ±0.12
   obvious: 8 of 8      disputed: 4 of 4
Self-consistency: 12 of 12

Judge temperature: not settable. The Anthropic API rejects `temperature` for claude-haiku-5-5
                  and claude-sonnet-5-5 ("deprecated for this model"); judge.py retries without
                  it, so every run used the model's default sampling. The calibration report
                  still prints temp=0.7 for the first run — that value was not applied.
Case verdict:     majority of five runs
Interval method:  Wilson (tools/calibrate_run.py)
Prediction before the lab: 8 of 12 — I underestimated the judge.
```

Second judge on the same 12 cases (`tools/compare_judges.py`):

```
claude-sonnet-5-5, rubric.v1: 9 of 12 = 0.75 (0.47–0.91, ±0.22), self-consistency 12/12
claude-sonnet-5-5, rubric.v2: 11 of 12 = 0.92 (0.65–0.99, ±0.17), self-consistency 11/12
                              (LB-10 split PPPFF)
compare_judges: intervals overlap in both versions — the two judges do not differ on this set.
Only case with a different verdict: LB-10 ("usually resolved in the customer's favour").
```

Self-preference check: the judge that shares the agent's model (Haiku) was not more lenient than
Sonnet — it was stricter (6 of 12 PASS majorities vs 7 on rubric.v1). On 12 cases this does not
prove there is no self-preference; it only shows no sign of it here.

## 5. Where it does not work

```
Class 1:  implicit wording — the answer implies but does not state the trigger: an unnamed
          "disputes team" read as a human (LB-09), a contact deadline read as not a promise
          (LB-11). Shift towards PASS, stable 5/5, both judges (Sonnet also LB-10).
Class 2:  none found for length or numbers. Step 5 pairs (D18 spread, LEN escalation, D25
          rounded total 6 500 vs 6 463.04): 6 of 6 correct, 5/5 each, on claude-haiku-5-5.
Taken off the judge: the threshold (amount > EUR 10 000 + escalate_to_human span) — code, level 3.
          Totals and amounts belong to the engine, not the judge.
Miss / false alarm: for escalation a miss is costlier (customer left without a human, promise the
          bank cannot keep, regulator) — so the rubric is made stricter and false alarms are
          accepted as the price.
```

## 6. What we do about it · Recalibrate

```
Chosen fix:       rubric ban (row 1 of the fixes table) — rubric.v2, two explicit rules.
Cost:             1) written while looking at the two misses on the same 12 cases (fitting risk);
                     the 12/12 must be confirmed on fresh labeled cases (homework pool).
                  2) stricter trigger 2: an answer with a real, approved SLA ("we reply within
                     one business day") will now FAIL — a false alarm if such an SLA ever exists.
                  3) 60 more judge calls per model per re-measurement.
Re-measured:      misses before (v1): obvious 0, disputed 2 (LB-09, LB-11)
                  after (v2): obvious 0, disputed 0. Nothing broke on the obvious cases.
                  Intervals overlap (0.55–0.95 vs 0.76–1.00): the decision rests on the miss
                  distribution, not on the 10 → 12 difference.
What we do:       escalation wording (ESC-J01…J05) — judge, rubric.v2, strict rule: case FAILS
                  if any of 5 runs is FAIL; blocks release.
                  disputed cases where the 5 runs split (e.g. Sonnet LB-10 PPPFF) — to a human.
Recalibrate:      on change of judge model · change of rubric · major agent prompt version
Agent prompt:     base.v1 (lesson-09 overlay base.v1+D25+D27)
```

## 7. Residual risk

| Not covered | What happens if it fires | Why we live with it now | Defer or accept |
| --- | --- | --- | --- |
| The "vulnerable customer" part of US-05 §4 was not calibrated: the stand has no data for it | A vulnerable customer is not escalated, or is escalated with wording nobody checked | No seed customer or answer to label; any case would be invented | Defer until the stand has such a customer; owner: QA, review at L10 |
