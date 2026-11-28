---
name: design
description: >-
  Choose when how to resolve the problem is found and the change must be
  designed before it is implemented. Works from the applied criteria and the
  analysis report, with the independent evaluation of that report when there
  is one. Writes a feature design and a verification design: an independent
  evaluation of the design scores them, the tests written first and the
  implementation go by them, and the finished change is read against them.
  Re-run with an evaluation, findings or the record of an implementation that
  could not proceed. Does not implement.
metadata:
  goal: "A design the build can implement and verify: the decisions with their constraints and rejected alternatives, and a verification design that says how each criterion and scope item is verified and what failure each verification catches."
---

## Input

Required:

- The acceptance criteria applied.
- The analysis report.

Helpful:

- The independent evaluation of the analysis report.
- The criterion decisions.
- The target's documents.
- On a re-run, the previous designs and, to answer, the independent evaluation of the designs, the findings or the build's blocking record.

## Exit

- End when every decision is made and every item has its verification or its reason.
- Stop when a criterion is shown wrong or a point cannot be decided with confidence.

## Output

The feature design:

- each decision, its constraints, and the alternatives rejected with their grounds;
- the scope: each problem included or separated, with its grounds, and a separation reason for each directly related problem left out;
- each criterion shown wrong: its id, the fact that shows it wrong, how that was checked, the change proposed if any, and where the reading stops;
- each point that could not be decided with confidence.

The verification design:

- for each applied criterion (by its id) and each included scope item, how it is verified and what failure that catches, or why it is not verified;
- for each item verified other than by an executable test, the method and why;
- the feature-design changes that would make an item verifiable.

When the work stops, leave what was done and why it stopped.

## Default

- Keep the feature design at the decision layer: leave file lists, per-test dispositions and oracle conditions to the build.
- Propose a verification only for a behavior a consumer requires whose absence would cost something concrete; otherwise state why its absence costs nothing.
- Make each verification catch a failure that no other verification and no existing mechanism (a test, a lint rule, a schema, a type check, a build check) already catches.
- For an item hard to verify, look for a tool that verifies it directly before settling on a person's observation or a mock.
- Add no interface or indirection to production code only to fit a test.
- Change nothing in the target.
