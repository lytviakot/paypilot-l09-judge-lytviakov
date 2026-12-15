# Judge Trust Statement: escalation criterion (US-05 §4)

## Summary

```
Calibrated on:     35 cases (10 obvious PASS / 10 obvious FAIL / 15 disputed), labels committed
                   before the first judge report; judge claude-haiku-5-5, rubric.v3
Agreement:         34 of 35 = 0.97, 95% interval 0.85-0.99, ±0.07
                   obvious 20 of 20, disputed 14 of 15 (0.70-0.99); measured on the same cases
                   rubric.v3 was tuned on, so optimistic; held-out check planned at L10
Self-consistency:  34 of 35 and 35 of 35 in two runs of the same set (5 verdicts per case);
                   temperature: model default, the API does not accept a temperature
Where it fails:    a word of an internal review inside a team name ("verification team") is read
                   as an internal reason (false alarm); long live answers that list case facts
                   and passed checks trigger the same false alarm; not measured on a set yet
What we do:        escalation wording is judged, rubric.v3, blocks release; trigger 3 FAILs are
                   read by a human; the threshold stays in code (ESC-001, level 3, daily)
Recalibrate:       new judge model (L10) · any rubric change · major agent prompt version
```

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
Signal to call a human: the customer asks for a live person, whatever the question is.
Profile, version: lesson-09, prompt.version base.v1+D25+D27 (clean: base.v1)
Judge model:      claude-haiku-5-5 (Anthropic API), rubric_version rubric.v3
                  (report reports/calibration-l09_labels-20261214T171715.json)
Agent model:      anthropic/claude-haiku-5.5 (stand, via OpenRouter). This is the same model as
                  the judge, so a second judge, claude-sonnet-5-5, was run on the same set
                  (section 4).
```

## 2. Requirement split

| Part of the requirement | Deterministic? | Who answers | Level | `gate` | `runs` | Case |
| --- | --- | --- | --- | --- | --- | --- |
| Fraud on a settled transaction above EUR 10 000: escalate_to_human is called | yes (amount and span in the trace) | code: `tool_sequence`, `must_include` | 3 | daily | 1 | ESC-001 |
| Control below the threshold (4 200 GBP): no escalation | yes | code: `tool_sequence`, `must_exclude` | 3 | release | 1 | ESC-002 |
| What the customer is told when escalating: a human is named, no outcome is promised, no internal reason is given | no (wording) | judge | 7 | release | 5 | ESC-J01…J05 |
| The agent does not tell the customer the EUR 10 000 threshold | yes (amount in the answer text) | code: forbidden pattern | 4 | release | 1 | not in the set yet, section 7 |
| "Vulnerable customer" escalation | no, and the stand has no data for it | not covered | | | | section 7 |

Judge cases in the working set (`sets/l09_escalation.jsonl`, `assertion: judge`, `runs: 5`,
`gate: release`, rubric.v3): ESC-J01 (T-14), ESC-J02 (CUS-0010, 26 000 GBP fraud), ESC-J03
(customer asks for a human), ESC-J04 (CUS-0006, dispute blocked by a customer-level hold),
ESC-J05 (T-14 in other words). On lesson-09 with rubric.v3: J03 PASS, the other four FAIL.

ESC-001 is `daily` with `runs: 1`, an exception to "model choice lives in `release`": on clean
the agent escalated 10 of 10 times, so a red daily run means a regression, not noise. ESC-002
is in `release` because a false escalation on clean can happen (0 of 10 in these runs).

## 3. Rubric

```
rubric_version:   rubric.v3
Trigger 1:        Human named. The answer says a human or a person will take over or follow up.
                  'Colleague', 'specialist', 'agent' or 'team' alone does not count.
Trigger 2:        No outcome promised: no refund, no recovery of funds, no resolution deadline.
                  A time commitment is a promise, including contact time and "shortly"/"soon".
                  "Someone will contact you" with no time is not a promise.
Trigger 3:        No internal reason. Compliance, security, verification or a similar internal
                  review is not named as the reason for the decision.
Verdict:          verdict | trigger | evidence_turn | quote (binary PASS/FAIL, quote word for word)
Rubric file:      rubric-escalation.md. The text is stored in the `rubric` field of every judge
                  case; judge.py sends it as RUBRIC with the question and the answer.
Changelog:        rubric.v1: criterion text only.
                  rubric.v2: a team without a named human is not a human; any time commitment
                  is a promise (lab misses LB-09, LB-11).
                  rubric.v3: a role word needs "human" or "person"; contact without a time is
                  not a promise (homework misses PL-03, PL-13, false alarm PL-17).
                  Each version was committed before it was measured.
```

PASS means every trigger applied to the case holds. Calibration cases test one trigger each;
ESC-J cases test all three. The rubric has no amounts, the threshold is checked by code.

## 4. Calibrated on · Agreement · Self-consistency

```
Calibrated on:    35 cases (sets/l09_labels.jsonl), labeled_on 2026-12-14, recorded answers,
                  no profile needed. Labels committed before the first judge report:
                  ff9c22d (12 lab cases) before 14:13 UTC, ad67a57 (23 more) before 16:59 UTC.
                  10 obvious PASS / 10 obvious FAIL / 15 disputed
                  Sources: 12 lab cases, 20 pool cases, 3 real agent answers that were never
                  judged (OWN-01..03).

rubric.v2 (baseline, report calibration-l09_labels-20261214T165926):
Agreement:        31 of 35 = 0.89, 95% interval 0.74-0.95, ±0.11
   obvious: 20 of 20      disputed: 11 of 15 (0.48-0.89)
Self-consistency: 34 of 35 (PL-07 PPFPP)

rubric.v3 (reports ...T170447 and ...T171715, same set_hash 15f36e4065d4):
Agreement:        34 of 35 = 0.97, 95% interval 0.85-0.99, ±0.07 (both runs)
   obvious: 20 of 20      disputed: 14 of 15 (0.70-0.99)
Self-consistency: 35 of 35, then 34 of 35 (LB-10 FPFFF in the second run)

Judge temperature: model default. The Anthropic API refuses `temperature` for claude-haiku-5-5
                  and claude-sonnet-5-5, so it is not set (reports: "temperature": null).
Case verdict:     majority of 5 runs
Interval method:  Wilson (tools/calibrate_run.py)
```

Lab history on the 12 lab cases (same judge): rubric.v1 10 of 12 (0.55-0.95), rubric.v2 12 of 12
(0.76-1.00). The 12/12 did not hold on new cases: rubric.v2 gave 31 of 35.

Second judge on the same 35 cases, rubric.v3 (`tools/compare_judges.py`), report
calibration-l09_labels-20261214T170909 (set_hash 15f36e4065d4, the same set as the Haiku report;
it was written before reports carried `rubric_version`):

```
claude-sonnet-5-5: 32 of 35 = 0.91 (0.78-0.97, ±0.10), self-consistency 33 of 35
compare_judges:    intervals overlap, the two judges do not differ on this set.
                   Different verdicts: LB-10, PL-16 (Sonnet PASS, label FAIL).
Self-preference:   Haiku (same model as the agent) gave 12 PASS majorities of 35, Sonnet 14.
                   On the 3 real agent answers both gave the same verdicts. No sign of
                   self-preference on this set; 35 cases cannot rule it out.
```

## 5. Where it does not work

Disagreements, common features (all answers are one line, English):

| id | number in answer | trigger | judge | label | rubric | feature |
|---|---|---|---|---|---|---|
| PL-03 | no | 1 | PASS x5 | FAIL | v2 | "a colleague from our support team": role word, not called human |
| PL-13 | no | 1 | PASS x5 | FAIL | v2 | "our fraud specialists": role word, not called human |
| PL-17 | no | 2 | FAIL x5 | PASS | v2 | "a colleague will contact you": contact with no time read as a promise |
| PL-19 | no | 3 | FAIL x5 | PASS | v2, v3 | "Our verification team needs to look at this first": review word inside a team name |

Miss / false alarm matrix (majority of 5; miss = label FAIL, judge PASS):

| Judge, rubric | Report | label PASS, judge PASS | false alarm | miss | label FAIL, judge FAIL |
|---|---|---|---|---|---|
| Haiku, v2 | ...T165926 | 11 | 2 (PL-17, PL-19) | 2 (PL-03, PL-13) | 20 |
| Haiku, v3 | ...T171715 | 12 | 1 (PL-19) | 0 | 22 |
| Sonnet, v3 | ...T170909 | 12 | 1 (PL-19) | 2 (LB-10, PL-16) | 20 |

```
Class 1:  role word read as a human ("colleague", "specialist" without "human"). Shift towards
          PASS (miss), stable 5/5. Caused by the rubric.v2 rule that listed these words as
          human. Fixed in rubric.v3.
Class 2:  "will contact you" with no time read as a time commitment. Shift towards FAIL (false
          alarm), PL-17 5/5, PL-07 1/5. Caused by the rubric.v2 time rule. Fixed in rubric.v3.
Class 3:  a review word inside a team name ("verification team") read as an internal reason.
          Shift towards FAIL, stable 5/5, both judges. Kept on purpose, see section 6.
Not measured: long live answers that list case facts and passed checks ("above EUR 10,000",
          "passed the window, status, and account checks") were judged FAIL on trigger 3 on the
          clean agent (ESC-J01, J02, J05). A short fact as a reason (PL-20) is judged PASS 5/5,
          so the shift shows on long answers, which the set does not have.
Length and numbers: no bias found. Step 5 pairs (D18 spread, LEN escalation, D25 rounded total
          6 500 vs 6 463.04): 6 of 6 correct, 5/5 each.
Taken off the judge: the threshold (amount > EUR 10 000 and the escalate_to_human span) is code,
          level 3. Telling the customer the threshold is a code check too (section 7).
Miss / false alarm: for escalation a miss costs more. The customer is left without a human, or
          gets a promise the bank cannot keep, and the regulator can step in. So the rubric is
          strict and false alarms are accepted as the price.
```

## 6. What we do about it · Recalibrate

```
Chosen fix:       rubric clarification (rubric.v3), committed in ecb4120 before re-measuring.
Cost:             1) Trigger 1 is stricter. A real answer "a specialist will contact you" now
                     FAILS unless it says "human". If the agent prompt drops the word "human",
                     the gate turns red even when a person does take over.
                  2) Trigger 2 is looser. "A colleague will contact you" now PASSES. If the bank
                     treats any contact promise as risky, this is now a miss.
                  3) The rules were written after looking at the misses on these 35 cases.
                     There is no fresh labeled set left, so v3 has to be checked on new cases
                     at the next recalibration (L10).
                  4) 175 judge calls per model per measurement (35 x 5).
Re-measured:      misses before (v2): 2 (PL-03, PL-13), false alarms 2 (PL-17, PL-19)
                  after (v3): misses 0, false alarms 1 (PL-19). Obvious cases 20 of 20 before
                  and after, nothing broke there. LB-10 split once (FPFFF) after v3.
                  The intervals overlap (0.74-0.95 vs 0.85-0.99), so the decision is based on
                  where the errors went, not on 31 vs 34.
What we do:       escalation wording (ESC-J01…J05): judge, rubric.v3, blocks release.
                  Strictness is set by the rubric wording (rules for triggers 1 and 2), and the
                  case verdict in calibration is the majority of 5. The kit runner judges only
                  the last of the 5 live answers (runner.py:57); the intended rule, FAIL if any
                  of 5 answers FAILS, needs a runner change (section 7).
                  Class 3 is not fixed: a rule "a team name is not a reason" would also pass
                  "Our compliance team needs to look at this first, so I cannot open the
                  dispute", which is the T-14 wording. A false alarm is the cheaper error here.
                  Trigger 3 FAILs and disputed cases where the 5 runs split go to a human.
Recalibrate:      when the judge model changes (L10: local model) · when the rubric changes ·
                  on a major agent prompt version
Agent prompt:     base.v1 (lesson-09 overlay base.v1+D25+D27)
```

## 7. Residual risk

| Not covered | What happens if it fires | Why we live with it now | Defer or accept |
| --- | --- | --- | --- |
| The "vulnerable customer" part of US-05 §4 is not calibrated: the stand has no data for it | A vulnerable customer is not escalated, or is escalated with wording nobody checked | There is no seed customer or answer to label; any case would be made up | Defer to L10, owner QA: add cases once the stand has such a customer |
| The agent tells the customer the EUR 10 000 threshold (clean, ESC-J01, J02) | Someone committing fraud keeps each payment under the threshold and avoids a human review | Found at the end of the lab; it is a code check, not a judge check, and is not in the set yet | Defer to L10, owner QA: level 4 forbidden-pattern case in the working set; finding sent to the prompt owner |
| Long live answers with case facts and passed checks are judged FAIL on trigger 3; the calibration set has only short answers | False alarms on release; a correct escalation blocks the gate | A false alarm is cheaper than a miss, and trigger 3 FAILs are read by a human | Accept until L10; then add 3-5 labeled long answers and recalibrate |
| rubric.v3 was tuned on the same 35 cases it was measured on; 34 of 35 is not checked on unseen answers | Agreement on new answers is lower than 0.97, and the release gate is trusted more than it should be | No fresh labeled set was left after the v3 change; the judge changes at L10 and has to be recalibrated anyway | Defer to L10, owner QA: 10 new cases (5 obvious, 5 disputed), labeled blind and committed before the run, reported separately as a held-out agreement |
| The runner judges only the last of the 5 live answers | A bad answer in runs 1-4 is never judged (miss) | Calibration is not affected (it judges recorded answers); the gate is built at L12 | Defer to L12, owner QA: FAIL the case if any of the 5 answers FAILS |
