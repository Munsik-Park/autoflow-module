---
name: criterion-in-depth
description: >-
  Choose for a criterion whose cases the screening of a criteria review handed
  on for an in-depth look. Works from that criterion's target file. Runs once
  per criterion, in a session given only that file, so its verdict does not
  lean on the one the screening gave. Its verdicts are for the settling of the
  review, which applies or rejects each of them in the review's result.
metadata:
  goal: >-
    Each target case of the criterion has a verdict resting on the code that
    decides the behavior and the condition applied there.
---

## Input

Required:

- The criterion's target file.

## Exit

- End when every target case has a verdict.

## Output

For each target case:

- the verdict;
- the deciding code and condition, as `path:line` at the commit read;
- the grounds.

When the work stops, leave what was done and why it stopped.

## Default

- Rest a verdict on the deciding code, never on the point where the behavior shows alone.
- Where the behavior occurs only under a condition, check whether a situation that does not meet it arises, and from which input, state or flow; where one does, the behavior does not hold there.
- Change nothing in the target.
