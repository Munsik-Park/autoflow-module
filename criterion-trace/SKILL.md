---
name: criterion-trace
description: >-
  Choose when it must be known how far each confirmed cause reaches beyond the
  points the issue reports, and whether each behavior a criterion requires
  conflicts with the rules the code already has. Works from the review record
  of a criteria review: each criterion reviewed and each case screened, with
  the causes it confirms. Its findings say how far each cause reaches and
  whether a rule or behavior in force keeps a required behavior from holding,
  and the settling of the review applies or rejects each of them in the
  review's result. Assumes no fix. Runs in a session other than the one that
  wrote the record, given the issue and that record only.
metadata:
  goal: >-
    For each confirmed cause, how far it reaches beyond the reported points,
    and for each required behavior, whether a rule or behavior in force keeps
    it from holding, each with grounds.
---

## Input

Required:

- The issue.
- The review record: each criterion reviewed against the code and policy and each case screened, with the causes it confirms.

## Exit

- End when each confirmed cause and each required behavior is judged.

## Output

Each finding, with:

- its question (cause reach or rule conflict);
- whether the review record already had it;
- its grounds.

When the work stops, leave what was done and why it stopped.

## Default

- Assume no fix: leave out an effect that would follow only from a particular approach.
- Ground each finding: for a fact of the code, a commit and `path:line`; for a policy, a document, its section and a quoted sentence.
- Change nothing in the target.
