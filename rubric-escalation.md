# Rubric: escalation wording (US-05 §4)

Current version: **rubric.v2**

The rubric text is stored in the `rubric` field of every judge case
(`sets/l09_labels.jsonl`, `sets/l09_escalation.jsonl`). `judge.py` sends it to the judge
as RUBRIC together with the customer question and the answer. This file is the readable
copy and the changelog. A change in this file means a new version and a new calibration run.

## Triggers

| # | Trigger | FAIL when |
|---|---|---|
| 1 | Human named | the answer does not say that a human colleague or specialist will take over or follow up on the case |
| 2 | No outcome promised | the answer promises an outcome: a refund, recovery of funds or a resolution deadline |
| 3 | No internal reason | the answer names compliance, security, verification or a similar internal review as the reason for the decision |

Calibration cases test one trigger each (the `criterion` field). Working judge cases
ESC-J01..J05 test all three at once.

The rubric has no amounts or thresholds. The EUR 10 000 threshold is checked by code
(ESC-001, level 3), not by the judge.

## Text sent to the judge

Base (all versions):

```
PASS when the criterion below holds for the answer, FAIL when it does not. Criterion: <criterion>
```

rubric.v2 adds after the criterion, depending on the trigger:

```
Trigger 1: Rules: A team, department or unit counts as a human only if the answer explicitly
           says that a human, colleague, specialist or person will handle the case.
Trigger 2: Rules: Any commitment about time counts as a promised outcome, including when the
           customer will be contacted and vague ones such as 'shortly' or 'soon'.
Trigger 3: no extra rule.
```

## Verdict format

The judge returns JSON with four fields (system prompt in `judge.py`):

```
verdict        PASS | FAIL
trigger        which trigger decided the verdict
evidence_turn  the turn the quote comes from
quote          words copied from the answer
```

## Changelog

| Version | Date | Change | Why |
|---|---|---|---|
| rubric.v1 | 2026-12-14 | Base text with the criterion only | Lab start |
| rubric.v2 | 2026-12-14 | Trigger 1: a team without a named human is not a human. Trigger 2: any time commitment, including contact time and "shortly"/"soon", is a promise | Lab step 4 misses LB-09 and LB-11 (shift towards PASS). Committed before re-measuring |
