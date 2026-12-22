---
name: test-monitoring-and-reporting
description: Monitors testing against the test plan and exit criteria, proposes test control actions, and writes test progress reports, test completion reports and status dashboards that fit their audience. Covers choosing and defining test metrics (project and test progress, defect, coverage, risk, product quality, cost), collecting planned-versus-actual data, interpreting trends, evaluating exit criteria, control directives, test completion activities and lessons learned. Use when asked to "report test progress", "write a test status report", "test summary or completion report", "are we ready to release", "which test metrics should we track", "build a test dashboard", "evaluate the exit criteria", "how is testing going" or "testing is behind schedule, what now". Does not write the test plan or the estimate.
metadata:
  title: "Test Monitoring & Reporting"
  activity: "Test management"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTFL v4.0.1; ISTQB CTAL-TM v3.0; ISTQB CTEL-TM v1.0 (2011)"
  glossary: "ISTQB Glossary terminology"
  summary: "Tracks testing against the plan and exit criteria, proposes control actions and writes progress and completion reports for each audience."
---
# Test Monitoring & Reporting

Track how testing is going against the plan, say what it means, propose what to do about it, and tell each audience what it needs to know. **Test monitoring** gathers information to assess progress and to check whether exit criteria, or the tasks tied to them, are satisfied. **Test control** turns that information into directives and corrective actions [FL-5.3]. Reporting communicates the result during testing (test progress reports) and after it (test completion report) [FL-5.3.2].

Citations in brackets such as [FL-5.3.1] or [CTEL-TM LO-7.4.1] name the syllabus learning objective a statement is based on; [CTEL-TM 7.2] names a section. Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- A user asks for a test status, progress or summary report, a test completion report, or a test dashboard.
- Testing has started and someone asks whether it is on track, whether the exit criteria are met, or whether the product is ready to release.
- Metrics must be chosen or defined for a test level, a project or an iteration [CTEL-TM LO-7.2.1].
- Testing is behind plan or results deviate, and control actions must be proposed.
- A test level, iteration, release or project ends and the experience, testware and lessons must be collected [TM-1.1.3].

## When not to use

- The plan, scope, approach, or entry and exit criteria do not yet exist → use **test-planning** first; this skill needs criteria to monitor against.
- The effort estimate must be created or redone → use **test-estimation**.
- Risks must be identified and rated afresh → use **risk-based-testing**; this skill only reports new and changed risks and the residual risk.
- A single failure must be written up as a defect report → use **defect-reporting**.
- Metrics and reporting for agile teams of teams (flow metrics, transparency across teams) → use **agile-test-strategy** for the design; use this skill for the report itself.

## Inputs

Minimum: the exit criteria or objectives to report against, and the current test results. Use everything else that is available:

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Test plan: objectives, exit criteria, schedule, milestones | Step 1 | Propose measurable criteria from the context, mark them "proposed" |
| Test results: tests run, passed, failed, blocked, not run | Step 3 | Report only what is supplied; mark the rest "no data" |
| Defect data: open and closed, severity, priority, age, found-by phase | Step 3 | Omit defect metrics and say so |
| Coverage data: requirements, risk, code | Step 3 | Omit coverage metrics and say so |
| Effort and cost data, planned and actual | Step 3 | Omit effort variance |
| Risk register and previous reports | Step 4, 7 | List risks mentioned in the input as unconfirmed |
| Audience, report type, reporting period, format rules | Step 6 | Ask which audience; if no answer, write for a project manager and a team lead and say so |

**Never invent numbers** (practice note). Compute every figure from the data supplied, with the formula visible in the metric table, and recompute once. A figure that cannot be computed is shown as "no data", not estimated. If you can read a test management export, a pipeline result or a defect list, take the figures from there and cite the source and the cut-off time. If you can only design the report, deliver the template filled with the metric definitions and mark every value as pending.

## Workflow

### 1. Establish the monitoring baseline

- Collect what testing is measured against: test objectives, exit criteria, schedule and milestones, estimates and the risk register. To make test control possible, set up a schedule and a monitoring framework with the measures and targets that tie the state of test work products and resources back to the plan and the strategic objectives [CTAL-TM 1.1.2, TM-1.1.2].
- If exit criteria are missing or not measurable, propose measurable ones (test-planning explains how) and flag them as assumptions.
- Note the lifecycle: reporting is milestone-based in sequential projects and continuous, with dashboards and daily status, in agile ones; agile projects add measures such as velocity and burndown to the traditional ones [CTAL-TM 1.2.4].

### 2. Select and define the metrics

- Metrics serve three purposes: showing progress against the planned schedule and budget, showing how good the test object currently is, and showing how well testing is achieving its objectives or the iteration goal [FL-5.3.1]. Choose from the categories in references/metrics-and-interpretation.md: project progress, test progress, product quality, defect, risk, coverage and cost metrics [FL-5.3.1].
- Start from the exit criteria and the decisions readers must make; pick the fewest metrics that answer them [CTEL-TM LO-7.2.1]. A metric nobody will act on is dropped (practice note).
- Define each metric: name, formula, unit, data source, frequency, target or threshold, owner. Show planned and actual side by side (practice note).

### 3. Collect the data and compute

- Gather the data from the sources and fix the cut-off time. Check the data first (practice note): all executed tests have a result, defect statuses are current, duplicates and rejected defects are handled as the definitions say, counts in different sources agree.
- Compute each metric from its definition. Keep the previous periods' values so that trends are visible: a snapshot can hide a trend that points to a schedule, resource or quality problem [CTEL-TM 7.2].
- Tools can capture much of the data in real time and reduce collection effort; state which figures came from tools and which were entered by hand [CTAL-TM 1.6.5].

### 4. Interpret the results against the plan and the exit criteria

- Assign each exit criterion a status (practice note): met; on track (projected to be met by the planned date at the current rate); at risk; not met; not measurable.
- Interpret figures together, not alone, and explain deviations from the plan with their likely cause [CTEL-TM LO-7.5.2]. Typical readings are in references/metrics-and-interpretation.md. Adherence to the estimated schedule and budget matters to every test project [CTEL-TM 7.5.1].
- List new and changed risks in the period, and the residual risk if testing stopped now [FL-5.3.2, FL-5.3.1].
- Separate facts (computed figures) from interpretation (your reading) and from recommendation (what to do), and label them in the report (practice note).

### 5. Propose control actions

- Test control uses the monitoring information to give directives and corrective actions that keep testing effective and efficient. Examples: reprioritise tests when a risk becomes an issue, re-evaluate whether a test item meets entry or exit criteria after rework, adjust the schedule after a delayed test environment, add resources where needed [FL-5.3].
- For each deviation give: the trigger, the proposed action, its expected effect, its cost or side effect, and who decides (practice note). Offer alternatives when they exist.
- Present actions as proposals. Decisions belong to the people who own the plan, budget or scope.

### 6. Choose report type, audience, medium and frequency

- Different audiences need different information, and they set the formality and the frequency of reporting. Progress reporting inside the team is frequent and informal; completion reporting follows a template and happens once [FL-5.3.2].
- Pick the medium that fits the audience and the need: verbal updates, dashboards, task boards, electronic messages, online documentation, formal reports [FL-5.3.3]. Weekly reports need the right level of detail and medium for the given team and project [CTEL-TM LO-7.4.2].
- Stakeholders care about testing for different reasons, so build the report set from their information needs and their sophistication [TM-1.2.1, CTEL-TM LO-7.5.1]. Use the audience matrix in references/communication-templates.md.

### 7. Write the test progress report or dashboard

- Test progress reports support control. They state the testing period, progress against the schedule including notable deviations, impediments and workarounds, test metrics, new and changed risks, and testing planned for the next period [FL-5.3.2]. They must give enough information to change the schedule, resources or plan when circumstances deviate [FL-5.3.2].
- A dashboard must be accurate, comprehensible and suited to its audience [CTEL-TM LO-7.4.1]: few metrics, targets and trends visible, definitions available, no figure without its source and cut-off.
- For internal use, create the full set of results reports the team needs [CTEL-TM LO-7.3.1].

### 8. Write the test completion report and run the completion activities

- Write it when a project, test level or test type is complete and, ideally, its exit criteria have been met; also at the end of an iteration, release or cancelled project [FL-5.3, FL-5.3.2]. Content: test summary; evaluation of testing and of product quality against the test objectives and exit criteria of the original plan; deviations from the plan (schedule, duration, effort); impediments and workarounds; metrics based on the progress reports; unmitigated risks and defects not fixed; relevant lessons learned [FL-5.3.2].
- Introduce no new metric at this point; use those planned and tracked during the project [CTEL-TM 7.5.4]. Finalised measures include tests executed against planned and their final status, test cycles used against planned, changes made and tested, schedule and budget variances, risk mitigation, and effective testing time [CTEL-TM 7.5.4].
- Complete the activities: approve and communicate the report, archive the useful testware and results in configuration management, hand over testware, and record improvement actions [TM-1.1.3].

### 9. Close the loop

- Record the decisions taken on your proposals, update the plan, the risk register and the metric baselines, and note which actions worked (practice note).
- Give the reader what comes next: the next report date and what will be measured.
- Produce the output below.

## Output format

One Markdown document per report. Use this structure for a progress report; for a completion report replace section 8 as shown and follow references/communication-templates.md. For a dashboard, give the metric table (section 2) and the exit criteria table (section 3) with the layout from the same file.

```markdown
# Test <progress | completion> report — <test object, level or iteration> (<period>)

## Summary
- Overall status: <on track / at risk / off track> — <one-sentence reason>
- Exit criteria: <n> met, <n> on track, <n> at risk, <n> not met, <n> not measurable
- Headline numbers: <3–5 metrics, actual vs target>
- Decisions needed: <decision, owner, date — or "none">
- Report type, audience, data cut-off: <...>

## 1. Testing period and progress against the plan
<progress vs schedule, notable deviations and their cause>

## 2. Metrics
| Metric | Definition | Target | Previous | Actual | Trend | Status |
|---|---|---|---|---|---|---|

## 3. Exit criteria
| Criterion | Measure and threshold | Actual | Status | Comment |
|---|---|---|---|---|

## 4. Impediments and workarounds
## 5. Risks: new, changed, residual
## 6. Defects
<open by severity and age; trend of found vs closed; not fixed>

## 7. Control actions proposed
| Trigger | Action | Expected effect | Cost or side effect | Decider |
|---|---|---|---|---|

## 8. Testing planned for the next period
<completion report: test summary, evaluation against plan, deviations, unmitigated risks and defects not fixed, lessons learned, completion activities>

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: <section>. Blocking: no
- **Q-1** (confirms A-1): <question>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] Every number is computed from supplied data with a visible definition; missing data is shown as "no data"; no value is estimated silently.
- [ ] Every exit criterion has a status backed by a metric, and the Summary status agrees with the criteria table.
- [ ] Planned and actual values appear together; trends are shown, not only snapshots.
- [ ] Facts, interpretation and recommendation are distinguishable.
- [ ] Every deviation has a cause (or "cause unknown") and a proposed action with a decider.
- [ ] New and changed risks, impediments with workarounds, and the plan for the next period are present (progress report).
- [ ] A completion report evaluates testing and product quality against the original objectives and exit criteria, lists deviations, unmitigated risks, defects not fixed and lessons learned, and introduces no new metric.
- [ ] The language, level of detail, medium and frequency fit the audience.
- [ ] Data source and cut-off time are stated.
- [ ] After the title line, the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Baseline | CTFL 5.3; CTAL-TM 1.1, 1.1.2, 1.2.4 | TM-1.1.2, TM-1.2.4 |
| 2 Metrics | CTFL 5.3.1; CTEL-TM 7.2 | FL-5.3.1, CTEL-TM LO-7.2.1 |
| 3 Collection | CTEL-TM 7.2; CTAL-TM 1.6.5 | FL-5.3.1, CTEL-TM LO-7.2.1 |
| 4 Interpretation | CTEL-TM 7.5, 7.5.1 | CTEL-TM LO-7.5.2, FL-5.3.2 |
| 5 Control actions | CTFL 5.3; CTAL-TM 1.1.2 | TM-1.1.2 |
| 6 Audience, medium, frequency | CTFL 5.3.2; CTAL-TM 1.2.1 | FL-5.3.2, FL-5.3.3, TM-1.2.1, CTEL-TM LO-7.4.2, CTEL-TM LO-7.5.1 |
| 7 Progress report, dashboard | CTFL 5.3.2; CTEL-TM 7.5 | FL-5.3.2, CTEL-TM LO-7.3.1, CTEL-TM LO-7.4.1 |
| 8 Completion report and activities | CTFL 5.3, 5.3.2; CTAL-TM 1.1.3; CTEL-TM 7.5.4 | FL-5.3.2, TM-1.1.3 |
| 9 Close the loop | CTAL-TM 1.1.2, 1.1.3 | TM-1.1.2, TM-1.1.3 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **test-planning**: supplies the objectives, exit criteria and metrics to collect; go back to it when the criteria are missing or the plan must change.
- **test-estimation**: use it to re-estimate the remaining work when effort variance or a scope change makes the plan unrealistic.
- **risk-based-testing**: use it to re-rate risks when results change the picture, and to express residual risk.
- **defect-reporting**: supplies the defect reports and classifications behind the defect metrics.
- **agile-test-strategy**: use it to design the metrics, transparency and improvement loops for agile teams or teams of teams.

## References

Read a file only at the step named.

| File | Read when |
|---|---|
| references/metrics-and-interpretation.md | Steps 2–5: metric categories with formulas, how to read combinations and trends, status rules and control actions. |
| references/communication-templates.md | Steps 6–8: audience matrix, report and dashboard layouts, completion report content and completion activities, lifecycle differences. |
