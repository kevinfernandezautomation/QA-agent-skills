# Keeping the regression suite lean

Read at Step 9 of the workflow. Citations: [FL-2.2.3] regression testing and automation, [FL-2.1.4] DevOps and continuous integration, [FL-2.1.6] retrospectives, [TA-1.3.2] quality criteria for test cases, [FL-5.1.6] test pyramid. Statements marked "(practice note)" go beyond the syllabi.

## 1. Why the suite needs care

A regression suite is executed again and again and normally gets bigger with each iteration or release. This makes it a good candidate for automation, which should begin early, and automated regression tests are good practice wherever continuous integration is used [FL-2.2.3]. Growth without pruning makes the suite slow, which tempts teams to skip it. Regression tests also exist on several test levels [FL-2.2.3], so the suite should be reviewed per level.

## 2. Review questions per test (practice note)

For each test in the suite, answer:

| Question | If the answer is no (or yes for the negative ones) |
|---|---|
| Does it trace to a current requirement, test condition or risk? | Retire it, or trace it |
| Is it necessary: does it exercise something no other test exercises? | Merge or remove (necessity, [TA-1.3.2]) |
| Is it concise: one clear objective, few coverage items? | Split a large test; failures in a big test block later steps (conciseness, [TA-1.3.2]) |
| Is it correct and understandable: expected result matches current behaviour? | Update or repair |
| Does it fail without a defect (flaky, environment-dependent, data-dependent)? | Fix the cause or quarantine it with an owner and a date |
| Has it found no defect for a long time and does it cover a low-risk area? | Move to a less frequent run; retire if the feature is stable and covered elsewhere |
| Is it slow compared with its value? | Move it to a lower test level or a faster form; run it less often |
| Is it repeated every run and stable? | Automate it (automation candidate) |

## 3. Decisions per test

| Decision | When |
|---|---|
| Keep | Valuable, current, reliable |
| Merge | Several tests with the same objective and coverage items |
| Split | One test with several unrelated objectives or a long chain of steps |
| Move down a level | A behaviour that can be checked closer to the code with less cost (the test pyramid favours more tests at lower levels [FL-5.1.6]) |
| Automate | Stable, repeated, objective expected results, high run frequency |
| Quarantine | Unreliable; excluded from the gating run until fixed |
| Retire | Obsolete feature, duplicate, no trace, no value |

Do not retire a test only because it has not failed; a regression test is meant to stay quiet while nothing breaks. Judge it by risk and by whether other tests cover the same behaviour (practice note).

## 4. Add what is missing

- Tests for defects that reached production or were found late, so the same regression cannot return unnoticed.
- Tests for the gaps recorded in Step 5 of the workflow.
- Tests for newly added features, once stable, after the new feature's first cycles.

Hand the design of new tests to test-design and the automation approach to test-automation-strategy.

## 5. Suite health counts (practice note)

Use plain counts, and state the period and the suite version; do not set targets that are not agreed.

| Count | Definition |
|---|---|
| Suite size | Number of regression tests, by test level and by automated or manual |
| Run duration | Elapsed time of one complete run of the gating set |
| Selected share | Tests selected for this change ÷ suite size |
| Flaky tests | Tests that gave different results on the same version without a change |
| Regression failures | Failures caused by real regressions in the period |
| Escaped regressions | Regressions found after release that the suite should have caught |
| Tests with no trace | Tests that trace to no current requirement, condition or risk |

Escaped regressions are the most telling count: each one needs a cause (not in the impact list, no test, test not selected, test unreliable) and a corrective action (practice note).

## 6. Review rhythm and records

- Review the suite at every release and after every escaped regression; take the findings to the retrospective to improve the process [FL-2.1.6].
- Keep the suite under configuration management so each run can be tied to a suite version and a software version [FL-5.4.1].
- Record every decision with a reason, so the next reviewer does not re-argue it.

Template:

| Test | Level | Decision | Reason | Owner | Date |
|---|---|---|---|---|---|
| T-21 | system | Merge into T-20 | Same objective and coverage items; T-21 adds no new item | team | |
