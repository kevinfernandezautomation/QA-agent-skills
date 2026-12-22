# Prioritisation, exit criteria, residual risk and monitoring

Use this file in **Workflow Steps 7–10**: to order test activities by risk, scope regression testing for a change, define entry and exit criteria, state residual risk, and plan risk monitoring and reporting. Citations in parentheses name the syllabus section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

Sections: 1 Prioritisation strategies · 2 Depth-first vs breadth-first · 3 Dependencies and resources · 4 Regression scope for a change · 5 Entry and exit criteria · 6 Residual risk · 7 Reporting in terms of risk · 8 Risk monitoring · 9 Retrospective questions

---

## 1. Prioritisation strategies (CTFL 5.1.5)

The syllabus names three common strategies:
- **Risk-based**: execution order follows the risk analysis; tests covering the most important risks run first.
- **Coverage-based**: tests achieving the highest coverage run first; in the *additional coverage* variant, each next test is the one adding the most coverage.
- **Requirements-based**: order follows stakeholder-defined priorities of the requirements traced to the tests.

This skill uses risk-based prioritisation as the primary key. Procedure (practice note):
1. List the test activities or test suites from the risk mitigation entries (output section 4), each with the risk IDs it covers.
2. Give each activity the priority of the highest risk level it covers. If an activity covers a higher-level risk only marginally, split it so the remaining part takes the priority of the risks it mainly serves.
3. Break ties by impact of that risk, then by the number of risks covered, then by how early the activity can run. When one level holds much of the work, turn these tie-breaks into numbered sub-priorities (e.g., High with impact 5 before High with impact 4) so the cut line is clear.
4. Apply section 3 (dependencies and resources) last.

## 2. Depth-first vs breadth-first (CTAL-TM 1.3.4)

- **Depth-first**: run tests in strictly descending order of the risk level they cover. Use when the highest risks must be mitigated as early as possible.
- **Breadth-first**: first give top priority to at least one test for every risk, then order the rest by risk level. Use when stakeholders want an early view of overall product quality.
- **Combined**: in practice testing often starts depth-first and switches to breadth-first when time runs short, so that every remaining risk item is tested at least once. Define "short" in advance (practice note): the latest date, or the condition (e.g., remaining capacity has fallen to what one test for each still-untested risk needs), at which the switch happens, so that every remaining risk can still get at least one test.

Whichever is used, time may run out before all planned tests are run. Risk-based testing then supports a justified recommendation to management: extend testing, or accept the remaining risk.

## 3. Dependencies and resources (CTFL 5.1.5)

- If a higher-priority test depends on a lower-priority one, run the lower-priority one first.
- Respect availability windows of test tools, test environments and people.
- Record each dependency in the "Depends on" column and each window in "Resource or time window".

## 4. Regression scope for a change

Scope drivers (CTFL 2.3): how risky the change is, how large the existing system is, and how large the change is. Perform an impact analysis first to find which parts could be affected, including other components, connected systems and the environment (CTFL 2.2.3).

Selection techniques (CTAL-TA 2.2, paraphrased; the "Best for" column is a practice note):

| Technique | How it selects | Best for |
|---|---|---|
| Impact analysis | Tests that interact with the changed configuration items; tool-supported tracing is the most reliable way to select automated tests | Automated suites; manual tests when their interactions with changed items are known |
| Risk-based test selection | Keep the regression test suite traced to the risk register; after a change and register update, adjust the suite to cover the highest risk levels | Default for this skill |
| History-based testing | Tests that previously exposed defects or were sensitive to similar changes; plus some tests not run for a long time | Areas with defect history |
| Coverage-based testing | A small set of tests achieving as much coverage as possible for the chosen technique; balance number of tests against coverage gained | Large suites, short cycles |
| Requirements traceability matrix | Tests for directly affected requirements and for related features (side effects); in iterative development, tests for acceptance criteria of impacted user stories | Requirement or user-story changes |
| Operational profiles | Tests following patterns of use; if too many, prioritise frequent patterns covering critical functions | Significant changes needing a quick overall check |

Rules: combine techniques where useful but keep the suite manageable; review the regression scope every test cycle; after each cycle, keep the selection techniques that proved effective and replace the others (CTAL-TA 2.2). In the output, list included and excluded areas and why.

## 5. Entry and exit criteria (CTFL 5.1.3; CTAL-TM 1.4.3)

Define both for each test level in scope; they differ with the test objectives.

Typical **entry criteria** (CTFL 5.1.3): resources available (people, tools, environments, test data, budget, time); testware available (test basis, testable requirements or user stories, test cases); initial quality of the test object (e.g., smoke tests passed). In Agile software development, entry criteria a user story must meet are called the *Definition of Ready*.

Typical **exit criteria** (CTFL 5.1.3): thoroughness measures (e.g., coverage reached, count of open defects, defect density, count of failed test cases) and yes/no criteria (e.g., all planned tests run, static testing done, every defect found is reported, regression tests are automated). In Agile software development, exit criteria are often called the *Definition of Done*. Running out of time or budget can be a valid exit only if stakeholders have reviewed and accepted the risk of releasing without further testing.

Make each exit criterion **S.M.A.R.T.** (CTAL-TM 1.4.3): specific, measurable, achievable with the available resources, relevant to the project objectives, timely (a defined timeframe and deadline). Apply the same discipline to entry criteria (practice note). Without calendar dates, use relative deadlines (day n of the test window, end of iteration n). For a test level run by another role, name that role as the owner of its criteria.

Risk-linked templates (practice note; fill the placeholders, keep the risk IDs):
- Entry: "Test basis for `<TI-n>` reviewed and review findings affecting risks `<PR-..>` resolved before `<test level>` starts."
- Entry: "Test environment representative for `<characteristic>` risks `<PR-..>` available by `<date>`."
- Entry: "Smoke tests on the delivered build passed."
- Exit: "All planned tests for Very high and High risks executed, with the coverage targets in section 4 achieved, by `<date>`."
- Exit: "No unresolved defect of severity `<x>` or higher linked to a Very high or High risk; open defects linked to Medium risks have an agreed workaround."
- Exit: "At least `<n>`% of planned tests for Medium risks executed; untested items listed with their residual risk."
- Exit: "Expected residual risk of every Very high risk is Medium or lower, or the higher level is explicitly accepted by `<role>`." With the default matrix, Medium needs a non-testing measure that lowers impact (section 6); otherwise this criterion means stakeholder acceptance.
- Exit: "Regression tests selected for the change executed, with no new failures in tests tracing to High or Very high risks."
- Exit: "Risk register re-assessed after the final test cycle; any new risk assessed and handled."

## 6. Residual risk

Testing mitigates product risk in two ways: defects it reveals can be dealt with before release, and tests that find no defects indicate that the risk level is lower than expected (CTAL-TM 1.3.1). Testing makes it possible to reduce the likelihood of failures (CTAL-TM 1.3.4); impact changes only through non-testing measures (practice note). Residual risk is evaluated through traceability from test results to risks (CTFL 1.4.4) and is reported as a risk metric (CTFL 5.3.1).

**Expected residual risk** (before execution; practice note):
- Keep the impact rating. Lower impact only for non-testing measures such as a contingency plan or design change, and name the measure.
- Assume that defects the planned tests reveal will be fixed and confirmation-tested; say so as an assumption.
- Lower the likelihood only by the evidence the planned tests would give:
  - up to two steps when a technique is planned at the strongest criterion of its ladder (`risk-mitigation-by-testing.md` §7) at 100%, with high or very high independence;
  - at most one step otherwise: basic criteria, techniques or test types without a ladder (scenario-based, checklist-based, usability, performance, environment tests), experience-based testing alone, or the strongest criterion applied to only part of the risk;
  - no reduction for parts left untested.
- Read the residual level from the same risk matrix. Never state residual risk as "none".
- Consequence of the default matrix: every Very high cell has likelihood 4 or 5, so two steps at most leave it High (e.g., L4 I5 → L2 I5). Testing alone never brings a Very high risk below High; name the non-testing measure that would lower impact, or mark the residual level as a stakeholder acceptance decision.

**Actual residual risk** (after execution, when results are supplied; practice note):

| Status | Condition | Effect on rating |
|---|---|---|
| Mitigated | Coverage target met; all tests passed, or the defects behind any failures were fixed and passed confirmation testing (and regression testing) | Apply the expected reduction |
| Partially mitigated | Coverage target not met, or tests blocked | Reduce in proportion to coverage achieved; list the gap |
| Not mitigated | Planned tests not run | No reduction |
| Materialised | Failures found and the defect is still open | That failure is no longer a risk but an issue: report the defect (defect-reporting) and trigger re-prioritisation (CTFL 5.3). Keep the risk open for further failures of the same kind in the test item, and do not lower its likelihood; raise it if defects cluster there (CTFL 1.3) |

## 7. Reporting in terms of risk (CTFL 5.3.1, 5.3.2; CTAL-TM 1.3.4)

- Test progress reports include new and changed risks within the reporting period; test completion reports include unmitigated risks and defects not fixed (CTFL 5.3.2).
- Risk-based testing lets you report test progress as residual risk level at any time, supporting release decisions; express results in terms stakeholders understand (CTAL-TM 1.3.4).
- Release-decision line (practice note): "If testing stops after priority `<n>`: risks `<IDs>` remain at `<levels>` because `<reason>`. Options: extend testing by `<effort>` to mitigate `<IDs>`, or accept the residual risk (decision for `<role>`)."

## 8. Risk monitoring (CTFL 5.2.4, 5.3; CTAL-TA chapter 2 introduction; CTAL-TM 1.3.1)

- Purpose: confirm that mitigation actions work, improve the risk assessment with new information, and find emerging risks (CTFL 5.2.4).
- Cadence: risks and risk levels change over time. In an iterative lifecycle the team sets the frequency, likely once per iteration; otherwise whoever owns product risk management, often the test manager, sets it. Update the risk register and adjust mitigation actions after changes (CTAL-TA chapter 2 introduction).
- Test monitoring includes risk monitoring: track known risks, analyse new ones, and adjust the register (CTAL-TM 1.3.1).
- Triggers for re-assessment (practice note): scope or requirement changes; defects concentrating in a test item; failures in operation; architecture or environment changes; new or changed stakeholders; a risk materialising.
- Control directives (CTFL 5.3), e.g., re-prioritise tests when an identified risk becomes an issue; re-evaluate entry or exit criteria after rework; adjust the schedule; add resources.

## 9. Retrospective questions (CTAL-TM 1.3.6, paraphrased)

Use after a release or iteration to judge whether risk-based testing worked:
- Did the relevant stakeholders take part in the risk analysis (directly or through representatives), and to an appropriate degree?
- If critical defects escaped to production, have they been resolved?
- Were most high-priority defects found early in test execution?
- Could the test team explain test results to stakeholders in terms of risk?
- Did the tests that were skipped carry lower risk than those executed?

Affirmative answers to all of these usually indicate success. Feed the answers back into the likelihood factors (defect history) and the identification checklists for the next analysis.
