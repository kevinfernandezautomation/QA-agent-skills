# Metrics, interpretation and control actions

Use this file in **Workflow Steps 2 to 5** to choose and define metrics, to read them together, to give exit criteria a status, and to pick control actions. Citations in brackets name the syllabus learning objective or section a statement is based on. Formulas not marked as syllabus definitions are practice notes. Content marked "(practice note)" goes beyond the syllabi.

Sections: 1 Metric catalogue · 2 Metric definition card · 3 Reading metrics together · 4 Status of an exit criterion · 5 Control actions · 6 Pitfalls

---

## 1. Metric catalogue (FL-5.3.1)

Common test metrics fall into these groups [FL-5.3.1]. Give every ratio with numerator and denominator, for example "62 / 80 = 78 %".

| Group | Metric and formula | Reads as |
|---|---|---|
| Project progress | Task completion = completed tasks / planned tasks. Resource usage = effort used / effort planned. Effort variance = (actual − planned) / planned | Is work finishing at the planned pace and cost? |
| Test progress | Implementation progress = test cases implemented / planned. Execution progress = test cases run / planned. Pass rate = passed / run. Not run and blocked counts. Test execution time. Environment preparation progress | How much of the planned testing is done, and what does it show? |
| Product quality | Availability, response time, mean time to failure, measured by the relevant tests | Does the product meet its quality targets? |
| Defect | Defects found and fixed by priority or severity. Defect density = defects / size unit (lines of code, function points or requirements). Defect detection percentage (DDP) = defects found by testing / (defects found by testing + defects found afterwards) × 100 | How many defects, how serious, how well does testing find them? |
| Risk | Residual risk level; risk coverage = risks whose planned tests were run / all risks | Which risks are mitigated, which remain? |
| Coverage | Requirements coverage = requirements with at least one executed test / all requirements. Code coverage as defined by the criterion used. Acceptance criteria coverage | How thorough is testing against the test basis? |
| Cost | Cost of testing against budget; organisational cost of quality | Is testing within budget, and is it worth it? |

Additional data tracked in the expert syllabus [CTEL-TM 7.2], useful as sub-measures:

- Test cases designed, planned against actual.
- Defects by status, by severity or priority, by area, trend, convergence, resolution turnaround, re-open rate and rejection rate.
- Test execution by status, automated against manual, execution rate, convergence, planned against actual, number of test passes.
- Coverage of code, requirements and risks.
- Management measures: resource hours, set-up time, downtime incurred, planned against actual.

Metrics that serve planning, monitoring and control are risk coverage, test case development and execution status, defect discovery trends, and planned against actual hours [CTEL-TM 7.5.1]. Agile projects add iteration-tracking measures such as velocity and burndown [CTAL-TM 1.2.4].

Choosing for a level (practice note): component level: code coverage, automated test pass rate, defects found per build; system level: requirements and risk coverage, execution progress, open defects by severity; acceptance: acceptance criteria met, open blocking defects, sign-off status.

## 2. Metric definition card (practice note)

```markdown
- Name:
- Question it answers / decision it supports:
- Formula (numerator / denominator, unit):
- Data source and cut-off time:
- Frequency:
- Target or threshold (and who set it):
- Owner:
- Known distortions (what makes it misleading):
```

Keep the definition unchanged during the project. If it must change, restate earlier values with the new definition, or mark the break in the trend.

## 3. Reading metrics together (CTEL-TM LO-7.5.2, patterns are practice notes)

A single figure rarely tells the story. Check these combinations, then look for qualitative explanations before concluding.

| Pattern | Possible reading | Check next |
|---|---|---|
| High pass rate, low execution progress | Early, easy tests ran first; the picture is incomplete | Which tests are not run, and what risk do they carry? |
| Low pass rate, high execution progress | Quality problem in the test object or a faulty environment or test data | Failure causes; defects found per area |
| Fewer new defects per week while fewer tests run | Less testing, not better quality | Execution rate; blocked tests |
| Fewer new defects while execution and coverage rise | Defect discovery converging | Defect find trend over several periods; risk coverage |
| Open defects rise, closures flat | Fixing capacity is the bottleneck | Age of open defects; planned fix dates |
| Many blocked tests | Dependency on a defect, environment or data | Which blockers, how long, who owns them |
| High coverage, many defects found late | Weak coverage criterion or incomplete test basis | Defect origin; missing test conditions |
| High reopen rate | Fixes are unreliable; retest effort will exceed plan | Reopen causes; configuration management |
| Effort used above plan with progress below plan | Estimate or productivity problem | Re-estimation with test-estimation |
| Rising change volume late in the project | Regression risk and rework | Change count and complexity; regression scope |

Always add context: a number has meaning only against its target, its trend and the risk of the area it measures. Point-in-time information gives a snapshot; trends reveal schedule, resource and quality problems [CTEL-TM 7.2].

## 4. Status of an exit criterion (practice note)

| Status | Rule |
|---|---|
| Met | The measure reaches the threshold at the cut-off time |
| On track | Not yet met, but the remaining work divided by the current rate fits the time left |
| At risk | The projection exceeds the time left by up to about 25 %, or an open dependency can break it |
| Not met | The projection exceeds the time left by more, or the measure moves the wrong way |
| Not measurable | No data or no definition; this needs an action to make it measurable |

Illustration: 40 test cases remain, 8 are run per day, 4 days are left. 40 / 8 = 5 days > 4 days, 25 % over, so "at risk".

Summary status: "on track" only if every criterion is met or on track; "at risk" if any criterion is at risk or not measurable; "off track" if any criterion that blocks release is not met. Do not let one favourable number override an unfavourable criterion.

## 5. Control actions (FL-5.3, examples extended as practice notes)

Control directives respond to deviations from the plan. The syllabus examples are: reprioritise tests when an identified risk becomes an issue; re-evaluate whether a test item meets entry or exit criteria after rework; adjust the schedule when the test environment arrives late; add resources where and when needed [FL-5.3].

| Deviation | Candidate actions |
|---|---|
| Behind schedule because of a late test environment or build | Adjust the schedule; run what can run on another environment; escalate the environment issue |
| A risk became an issue | Reprioritise tests towards the risk; add exploratory or targeted tests; re-rate related risks |
| Rework changed a test item | Re-check entry and exit criteria; run confirmation and regression tests |
| Defect backlog growing | Agree fix priorities; add fixing capacity; stop testing areas known to be blocked |
| Testers short of capacity | Add resources; reduce scope by risk level; automate repeated checks |
| Scope change | Re-estimate; revise the plan and criteria; communicate the effect |
| Many blocked tests | Remove the blocker first; re-order execution |
| Exit criteria will not be met in time | Present options: extend, accept residual risk, cut scope, add resources |

Each action carries owner, due date and a measure that will show whether it worked (practice note).

## 6. Pitfalls (practice note)

- Counting test cases as if they were equal in size or value.
- "Percent complete" without saying of what.
- Averages that hide a bad area; show breakdowns by area or risk.
- Measures that people can improve without improving quality (closing defects as invalid, splitting tests).
- Comparing teams by metrics; use metrics to help a team understand its own results.
- Too many metrics: if nobody acts on one, remove it.
- Changing definitions between reports.
- Reporting only good news or only bad news.
