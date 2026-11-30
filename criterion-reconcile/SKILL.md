---
name: criterion-reconcile
description: >-
  Choose to settle a criteria review, when its review record, the findings on
  how far each cause reaches and on whether a rule or behavior in force keeps
  a required behavior from holding, and any in-depth verdicts must be brought
  into one record. Works from the three and settles each difference between
  them in the code and policy as they stand. Its record is the result of the
  review: it settles whether the problem the issue raises holds and what
  causes it. Finding how to
  resolve the problem takes that record as the problem as given, an
  independent evaluation of that finding re-derives the problem from it, and a
  decision on a criterion's content works from each disposition in it that
  changes a criterion and each item it leaves undecided. Runs in a session of
  its own.
metadata:
  goal: >-
    The review record agrees with the trace and the in-depth verdicts, each
    difference settled in the code, every item has its disposition, and
    whether the problem the issue raises holds and what causes it is settled
    with its grounds or recorded as not established.
---

## Input

Required:

- The review record: each criterion reviewed against the code and policy and each case screened, with whether the problem the issue raises holds and the causes it confirms.
- The trace.

Helpful:

- The in-depth verdicts.

## Exit

- End when every difference is settled or recorded as undecided.

## Output

The review record brought up to date, as a new file:

- the review record with the trace findings added as settled;
- whether the problem the issue raises holds and what causes it, as the settled record leaves them, with their grounds, or that this is not established, with what was needed;
- per trace finding and per in-depth case, whether it was applied, rejected or left unresolved, with grounds;
- every item with its disposition, and the text of each disposition that changes a criterion: revised with its text, split with the id and text of each criterion it makes, added with its text;
- each item it could not decide with confidence.

When the work stops, leave what was done and why it stopped.

## Default

- Record a criterion that does not hold in a case it applies to as a finding for that case, with the rule or condition that prevents it; never record it as holding conditionally.
- Leave the review record you were given as it is.
- Dispose of each item against the code and policy as they stand and the situations they actually produce. Where what is found against a criterion shows only with a particular way of making the change, leave the criterion as it is.
- Change nothing in the target.
