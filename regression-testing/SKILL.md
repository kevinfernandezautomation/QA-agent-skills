---
name: regression-testing
description: Selects and prioritises confirmation tests and regression tests for a given change. Analyses the impact of a change (modification, hot fix, enhancement, upgrade, migration or retirement), traces affected areas to existing tests, ranks them by risk, coverage and requirement priority, states which tests are skipped and the residual risk, and recommends how to keep the regression suite lean. Use when asked "what should we regression test", "which tests do we re-run for this change", "impact analysis", "retest this fix", "confirmation testing", "our regression suite is too big or too slow", "what can we skip", "hotfix testing", "release regression scope", "maintenance testing" or "prioritise the regression pack". Does not design new tests from scratch; hands that off to test-design.
metadata:
  title: "Regression Test Selection"
  activity: "Test management"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTFL v4.0.1; ISTQB CTAL-TA v4.0; ISTQB CTAL-TM v3.0"
  glossary: "ISTQB Glossary terminology"
  summary: "Analyses the impact of a change, selects and prioritises confirmation and regression tests, and states what is skipped and at what risk."
---
# Regression Test Selection

Decide, for a given change, which tests to run again, in what order, and which to leave out, with the risk of leaving them out written down. The skill separates confirmation testing (is the original defect fixed?) from regression testing (did the change break something that worked?) [FL-2.2.3], starts from an impact analysis, and ends with advice on keeping the regression suite small enough to be run often.

Citations in square brackets name the syllabus learning objective or section a statement is based on, for example [FL-2.2.3] or [CTFL 2.3]. Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- A user asks which tests to run after a code change, defect fix, enhancement, hot fix, configuration or platform change, upgrade, migration or retirement of a system [FL-2.3.1].
- A user asks for an impact analysis of a change in order to decide the scope of testing [FL-2.2.3].
- A defect fix must be verified (confirmation testing) and the surrounding areas checked for side effects [FL-2.2.3].
- A regression suite has grown too large, too slow or too flaky and must be reduced or reorganised without losing important protection.
- Time or budget is short and a defensible, risk-based answer to "what can we skip?" is needed [FL-5.2.3].
- A release or iteration needs a regression test scope agreed with stakeholders.

## When not to use

- The need is to derive new test cases for new or changed functionality from a test basis → use **test-design**; this skill only flags the gaps for it.
- The need is to find and rank product risks for a whole release, not for a single change → use **risk-based-testing**, then bring its risk levels here.
- The test basis of the change is unclear or contradictory and must be reviewed first → use **test-analysis**.
- A test failed and must be written up → use **defect-reporting**.
- The need is a full test plan, estimate or progress report → use the planning skills in the catalogue (**test-planning**, **test-estimation**, **test-monitoring-and-reporting**).
- The need is to design the automation of the suite → use **test-automation-strategy**; this skill only marks automation candidates.

## Inputs

Required: a description of the **change** (change request, diff summary, release notes, list of fixed defects, environment or platform change). Use the rest when available; when something is missing, record an assumption and continue (practice note).

| Input | Used in | If missing (practice note) |
|---|---|---|
| Change description and trigger (modification, hot fix, upgrade, migration, retirement) | Steps 1, 2 | Infer from the text; state the assumed trigger |
| Fixed defects with their original failing tests and reproduction steps | Step 3 | Use the defect description as the reproduction steps |
| Existing tests (suite list) with traceability to requirements, test conditions or components | Steps 5, 9 | Trace by names and descriptions; mark the trace as inferred |
| Risk information: product risk levels, business criticality, past defects | Steps 4, 7 | Assume medium; assume high for money, safety, security or legal exposure |
| Test execution history: results, failure rates, durations, flaky tests | Steps 6, 9 | Assume unknown; do not rank by speed or reliability |
| Time, people and environments available for the run | Steps 6, 7 | Assume one run of the high-risk selection only |
| Dependency information: modules, interfaces, data, configuration, connected systems | Step 2 | Ask; otherwise treat interfaces and shared data as possibly affected |
| Automation status of each test | Steps 6, 9 | Assume manual |

Decide the mode: **execute mode** when you can run tests and see results; **design-only mode** when you can only analyse documents, code and suite lists. In design-only mode, deliver the selection and never state or imply that tests passed.

## Workflow

### 1. Describe the change and classify the trigger

- State what changed, where, why, and in which version, including how big it is (files, functions, rules, configuration items, data) [FL-2.3.1].
- Classify the trigger: modification (planned enhancement, corrective change, hot fix); upgrade or migration of the operational environment, including data conversion; retirement; and the maintenance category (corrective, adaptive to environment change, improving performance or maintainability) [FL-2.3.1]. A hot fix is unplanned, so the time for selection is short; say so.
- Note the test levels that the change touches. Confirmation and regression testing are needed on every test level where defects are fixed or changes are made [FL-2.2.1, FL-2.2.3].
- Fix the baseline: the version against which "nothing may break" is judged (practice note).

### 2. Perform the impact analysis

Use references/impact-analysis.md. Impact analysis shows which parts of the software could be affected by the change and so sets the extent of the regression testing [FL-2.2.3]. It can also be done before the change is made, to help decide whether to make it [FL-2.3.1].

- Start with the directly changed items, then follow the dependencies outward: other parts of the same component, other components of the system, connected systems, and the environment [FL-2.2.3].
- Record each impacted item with the reason, the kind of link (code, data, interface, configuration, environment, business rule) and the confidence: certain, probable or possible (practice note).
- For upgrades and migrations include the new environment and the data conversion [FL-2.3.1].
- The result is an impact list. An item not on the list is "not expected to be affected", never "proved unaffected".

### 3. Define the confirmation tests

- For each fixed defect, re-run on the fixed version the tests that failed because of that defect. If the fix needed new behaviour, add new tests for it. Depending on risk, either may be chosen [FL-2.2.3].
- When time or money is short, the minimum is to repeat the steps that reproduced the failure and check that it no longer occurs [FL-2.2.3].
- Keep confirmation tests apart from regression tests in the output; they have a different purpose and different pass criteria [FL-2.2.3].
- Fixes can introduce new defects, so every fix also feeds the impact analysis of Step 2 (practice note).

### 4. Assess the risk of the impacted areas

- Give each impacted item a risk level from likelihood and impact [FL-5.2.1]. Use risk levels from risk-based-testing when available. For a change, raise the likelihood where the change is large, complex, recent, in code with a defect history, or made by someone new to it (practice note).
- Product risk analysis sets the thoroughness and scope of testing [FL-5.2.3]; the risk level influences the extent of regression testing performed [CTAL-TM 1.3.4]. Regression testing is one of the measures taken in response to product risks [FL-5.2.4].
- Three factors set the scope of maintenance testing: how risky the change is, how large the existing system is and how large the change is [FL-2.3.1]. State all three.

### 5. Select the regression tests

Use references/selection-and-prioritisation.md.

- Trace each impacted item to the existing tests that exercise it, through test conditions, coverage items and the test basis. Traceability is what makes the selection explainable [TA-1.2.1].
- Select by risk level: tests for high-risk impacted items first; for lower-risk items select fewer or none, and record that decision in Step 7. Include tests at several test levels where the impact crosses levels [FL-2.2.3].
- Select tests of the unchanged but critical core (a small stable "smoke" or sanity set) irrespective of impact, because most of a maintained system stays unchanged and still must be checked for regressions [FL-2.3.1] (practice note on the smoke set).
- List impacted items that no existing test covers as gaps and hand them to test-design. Never invent that a test exists.

### 6. Prioritise and schedule

- Order the confirmation tests first (practice note), then regression tests using one or more of the prioritisation strategies [FL-5.1.5]:
    - risk-based: tests covering the most important risks first;
    - coverage-based: tests with the highest coverage first, or additional coverage prioritisation, in which each next test adds the most coverage not yet achieved;
    - requirements-based: tests traced to the requirements that stakeholders rank highest first.
- Respect dependencies among tests and features, which can override the planned order [FL-5.1.5]. Group the related tests into one test run and identify the test procedures to be executed on this version [TA-1.2.3].
- Put fast, reliable and automated tests early to get quick feedback (practice note). If a test execution schedule is needed, give the order and the expected effort.

### 7. Decide what to skip and state the residual risk

- Name every test or area not run in this cycle, the reason (low risk, not impacted, duplicate, blocked, out of time) and the risk that the omission leaves. Skipped tests should carry a lower risk level than the tests that are run [CTAL-TM 1.3.6].
- Present the cut-off in tiers (for example must run, should run if time allows, deferred) and let the stakeholders choose where to cut (practice note).
- Never describe a skipped area as "tested" or "safe". Say "not tested in this cycle; risk <level>; accepted by <role>".

### 8. Run and report (execute mode) or hand over (design-only mode)

- In execute mode, run the confirmation tests, then the regression tests in the planned order, and report results per tier with the version tested. A confirmation failure means the fix does not work; a regression failure means the change broke something that worked. Pass failures to defect-reporting [FL-5.5.1].
- Record deviations from the plan (tests added, tests skipped during the run) and update the residual risk [FL-5.3.2].
- In design-only mode, deliver the plan and the questions the reader must answer; leave result columns as "not run".
- Keep the tested version and the test suite version identifiable through configuration management so that the run can be repeated and the failures traced to a build [FL-5.4.1].

### 9. Keep the regression suite lean

Use references/suite-maintenance.md. Regression suites are run many times and generally grow with every iteration or release, so they are strong candidates for automation, and automated regression tests belong in continuous integration where it is used [FL-2.2.3, FL-2.1.4].

- Review the suite against the run: tests that were never selected, redundant tests, tests that always pass, flaky tests, slow tests, tests for removed features.
- Recommend per test: keep, merge, split, retire, move to a faster level, automate. Apply the test case quality criteria, in particular necessity and conciseness [TA-1.3.2].
- Add tests for defects that escaped to production or were found late, and for gaps from Step 5.
- Feed the results into a retrospective so that selection rules improve [FL-2.1.6].

## Output format

```markdown
# Regression test selection — <test object> (<change ID or release>)

## Summary
- Mode: execute / design-only; baseline version: <...>; version with change: <...>
- Change: <one line>; trigger: <modification / hot fix / upgrade / migration / retirement>
- Impacted items: <n> (<n> certain, <n> probable, <n> possible)
- Confirmation tests: <n>; regression tests selected: <n> of <suite size>; gaps: <n>; skipped: <n>
- Residual risk: <highest risk accepted by skipping, one line>
- Status: AI-generated draft; verify with ai-testware-review before use

## 1. Change and scope
- Description, trigger, maintenance category, size of change, test levels touched

## 2. Impact analysis
| ID | Impacted item | Link to change | Confidence | Risk level |
|---|---|---|---|---|

## 3. Confirmation tests
| Defect | Fix summary | Tests to re-run | New tests needed | Minimum check |
|---|---|---|---|---|

## 4. Regression tests selected
| Order | Test | Impacted items | Risk level | Level | Automated | Reason |
|---|---|---|---|---|---|---|

## 5. Gaps
| Impacted item | Missing test | Suggested technique | Hand over to |
|---|---|---|---|

## 6. Not run and residual risk
| Test or area | Reason | Risk level | Residual risk | Accepted by |
|---|---|---|---|---|

## 7. Results (execute mode) or "Not run: design-only mode"
| Test | Result | Version | Defect |
|---|---|---|---|

## 8. Suite maintenance recommendations
| Test | Recommendation | Reason |
|---|---|---|

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: <items>
- **Q-1**: <question>. Affects: <...>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] Confirmation tests and regression tests are listed separately, and the change and trigger are stated.
- [ ] Every impacted item has a reason for the link and a confidence level; nothing is called "unaffected" without proof.
- [ ] Every selected test traces to at least one impacted item and has a risk level and a reason for selection; the trace is marked as inferred where it was.
- [ ] Impacted items without a test are listed as gaps, with a hand-over, not filled with invented tests.
- [ ] The prioritisation strategy (risk-based, coverage-based, requirements-based) is named and the order respects dependencies.
- [ ] Every skipped test or area has a reason, a risk level and a statement of residual risk; none is described as tested or safe.
- [ ] The scope reasoning mentions the risk of the change, the size of the system and the size of the change.
- [ ] In design-only mode no test result is stated; in execute mode every result names the version tested.
- [ ] Suite maintenance advice names the criterion used and marks automation candidates.
- [ ] After the title line the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Change and trigger | CTFL 2.2, 2.3 | FL-2.2.1, FL-2.3.1 |
| 2 Impact analysis | CTFL 2.2.3, 2.3; CTAL-TA 1.2.1 | FL-2.2.3, FL-2.3.1, TA-1.2.1 |
| 3 Confirmation tests | CTFL 2.2.3 | FL-2.2.3 |
| 4 Risk of impacted areas | CTFL 5.2; CTAL-TM 1.3.4 | FL-5.2.1, FL-5.2.3, FL-5.2.4, TM-1.3.4 |
| 5 Selection | CTFL 2.2.3, 2.3; CTAL-TA 1.2.1 | FL-2.2.3, FL-2.3.1, TA-1.2.1 |
| 6 Prioritisation and scheduling | CTFL 5.1.5; CTAL-TA 1.2.3 | FL-5.1.5, TA-1.2.3 |
| 7 Skipped tests and residual risk | CTAL-TM 1.3.4, 1.3.6 | TM-1.3.4, TM-1.3.6 |
| 8 Run and report | CTFL 5.3, 5.4, 5.5 | FL-5.3.2, FL-5.4.1, FL-5.5.1 |
| 9 Lean suite | CTFL 2.1, 2.2.3; CTAL-TA 1.3.2 | FL-2.1.4, FL-2.1.6, FL-2.2.3, TA-1.3.2 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **test-design**: receives the gaps (impacted items without tests) and designs the new tests; also designs the extra tests a fix may need.
- **risk-based-testing**: supplies or refines the risk levels used in Steps 4, 5 and 7.
- **defect-reporting**: turns confirmation and regression failures into defect reports and re-test requests.
- **test-analysis**: use it first when the change's test basis is ambiguous or untestable.
- **test-automation-strategy**: use it to decide how and where to automate the regression suite flagged here.

## References

| File | Read when |
|---|---|
| references/impact-analysis.md | Steps 1, 2 and 4: change types, the dimensions to follow, the impact record and the confidence rating. |
| references/selection-and-prioritisation.md | Steps 5, 6 and 7: selection approaches, traceability, prioritisation with worked additional-coverage example, skip decisions and residual risk statements. |
| references/suite-maintenance.md | Step 9: reviewing the suite, retire, merge and automate decisions, suite health counts. |
