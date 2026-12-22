---
name: test-estimation
description: Estimates test effort for a project, release, iteration, test level or change using at least two techniques, states the assumptions and the range, reconciles the results into one estimate and records what would change it. Covers metrics-based techniques (estimation based on ratios, extrapolation) and expert-based techniques (Wideband Delphi, Planning Poker, three-point estimation), task decomposition, factors that influence effort, defect-related effort, trade-offs between quality, schedule, budget and scope, and the effect of changes on an estimate. Use when asked to "estimate the testing effort", "how long will testing take", "how many testers do we need", "three-point estimate", "estimate test effort for this sprint or release", "re-estimate after a scope change" or "what is the test budget". Does not write the test plan or track progress.
metadata:
  title: "Test Estimation"
  activity: "Test management"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTFL v4.0.1; ISTQB CTAL-TM v3.0; ISTQB CTEL-TM v1.0 (2011)"
  glossary: "ISTQB Glossary terminology"
  summary: "Estimates test effort with two or more techniques, states assumptions and ranges, reconciles the results and records what would change them."
---
# Test Estimation

Predict the amount of test work needed to meet the test objectives, and say how sure you are. A test effort estimate is based on assumptions and always carries an estimation error; stakeholders must be told so [FL-5.1.4]. This skill produces an estimate from **at least two techniques** [CTEL-TM LO-6.2.1], shows the working, reconciles the results into a range, checks it against the constraints, and records what would change it.

Citations in brackets such as [FL-5.1.4] or [CTEL-TM LO-6.2.1] name the syllabus learning objective or section a statement is based on. Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- A user asks how long testing will take, how much it will cost, how many testers are needed, or for an effort or story-point estimate for testing a release, iteration, feature or change.
- A test plan needs the budget and schedule part, or a plan must be checked against a fixed deadline or budget.
- An estimate exists and must be challenged, completed with a second technique, or updated after a change in scope, budget, goals or schedule [CTEL-TM LO-6.2.4].
- Stakeholders need trade-offs between quality, schedule, budget and features [CTEL-TM LO-6.2.5].
- The number of defects to expect, and the effort they cause, must be estimated [CTEL-TM LO-6.2.2].

## When not to use

- Writing the test plan as a whole → use **test-planning**; it takes this skill's result for its budget and schedule section.
- Tracking actual effort against the estimate or reporting progress → use **test-monitoring-and-reporting**.
- Rating risks to decide where testing effort should go → use **risk-based-testing**, then estimate the chosen scope here.
- Scoping the regression tests for one change → use **regression-testing**, then estimate its execution here.
- Estimating development effort or product size. Use the figures as input only.

## Inputs

Minimum: what is to be tested (test object and scope) and one size or effort indicator. Use everything else that is available:

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Scope: test object, test levels, test types, test process activities covered | Step 1 | Assume all activities from planning to completion for the stated levels; list them |
| Task list, work breakdown, backlog or requirements | Step 1, 4 | Build a first breakdown from the description and mark it unconfirmed |
| Historical data: past ratios, effort per iteration, defects per size | Step 3, 4, 5 | Say that none exists; use expert-based techniques and mark confidence as low |
| Size measures: development effort, function points, requirements, test cases, code size | Step 4, 5 | Count what the description lets you count |
| Factors: incoming quality, process and team maturity, lifecycle, environment support | Step 2 | Assume typical and list as an assumption |
| Team: size, skills, availability, working calendar | Step 6, 7 | Assume full-time availability and state it |
| Deadline and budget | Step 7 | Estimate without them; state "not compared" |
| Experts able to take part in estimation | Step 3, 4 | Prepare the session material (see Step 4) |

Never stall (practice note). Record each gap as an assumption (A-n) with its effect on the estimate and continue. **Never invent historical data**: ratios, velocities and defect rates must come from the user or from data you can read, and each figure carries its source. A made-up number is labelled a guess with a range, not a ratio.

You cannot hold an estimation meeting by yourself. A Wideband Delphi round or Planning Poker needs several people estimating independently. If only you are available, prepare the task list, the estimation sheet and the rules for the session, and give your own expert estimate labelled "single estimator, not a Delphi result" (practice note). If you can read a task board or test management export, derive counts and past effort from it and cite where each figure came from. Do the arithmetic with a calculator or script when you can, and show the formulas.

## Workflow

### 1. Define what is estimated and break it down

- State the test object, the test levels and test types, and the test process activities in scope: planning, monitoring and control, analysis, design, implementation, execution and completion. Estimation covers the time and effort of all test process activities [CTEL-TM 6.2.1].
- Fix the unit (person-hours or person-days) and keep effort (work) apart from duration (calendar time) (practice note).
- State the purpose (baseline, bid, change request, iteration capacity). It sets the precision needed (practice note).
- Decompose large work into smaller tasks and estimate those, because estimates of small tasks are usually more accurate than estimates of large ones [FL-5.1.4]. A work breakdown structure or product breakdown structure scopes the work [CTEL-TM 6.2.1]. Give each task an ID (E-1, E-2, …).

### 2. Collect data and identify the factors that move effort

- Gather historical data and size measures. An organisation's own past projects are generally the best source for ratios [FL-5.1.4].
- Review the factors that influence test effort and record for each whether it pushes the estimate up, down or not at all, with the reason [CTEL-TM 6.2.1]: complexity of the software; incoming quality of software and documentation; change control and configuration management; maturity of the test process and of the team; type of SDLC; reliability of defect fixes; support for test environments; cost and availability of business resources.
- Execution and reporting effort depend strongly on the complexity and quality of the software under test, and every other activity is affected to some degree [CTEL-TM 6.2.1].

### 3. Select at least two techniques

- The syllabus describes four techniques [FL-5.1.4]: estimation based on ratios and extrapolation (both metrics-based), and Wideband Delphi and three-point estimation (both expert-based). The expert syllabus lists further approaches, such as brainstorming with the project team, test point analysis, a historical heuristic, a breakdown structure, and a function-point or developer-hours basis [CTEL-TM 6.2.1].
- Select techniques from the data you have (selection table in references/estimation-techniques.md). Prefer one metrics-based and one expert-based technique so that their errors differ (practice note).
- Record why each technique was chosen and why obvious alternatives were not.

### 4. Apply each technique and show the working

Use the procedures and formulas in references/estimation-techniques.md. In brief:

- **Ratios:** multiply the expected size or effort of the other activity (for example development effort) by the historical ratio from similar projects [FL-5.1.4].
- **Extrapolation:** measure as early as possible in the current project and project the remaining effort from those observations with a mathematical model, such as the average of the last three iterations; suited to iterative lifecycles [FL-5.1.4].
- **Wideband Delphi:** experts estimate independently, the estimates are collected, experts whose estimate is outside the agreed range discuss, then re-estimate independently; repeat until consensus. Planning Poker is a variant using numbered cards [FL-5.1.4].
- **Three-point estimation:** the experts give an optimistic (a), most likely (m) and pessimistic (b) value; E = (a + 4m + b) / 6 and SD = (b − a) / 6, so the result is E ± SD [FL-5.1.4].
- **Function-point basis:** from the size in function points estimate the number of test cases, then the time to create and execute them [CTEL-TM 6.2.1].
- Show inputs, formula and result for every technique and task. Recompute each calculation once.

### 5. Estimate defect-related effort when it matters

- Build a model from historical data of similar projects to estimate how many defects will be discovered, resolved and delivered [CTEL-TM LO-6.2.2]. Software size (code lines, function points, developer hours) and complexity indicate the number of defects to expect; the rate per unit comes from the team's history, industry averages or comparable organisations [CTEL-TM 6.2.1].
- Multiply the expected defects by the average time one defect needs for investigation, documentation and retest, and add the result to execution effort [CTEL-TM 6.2.1]. Show it as its own line.
- A defect estimate also tells you during the project whether quality is better, worse or as expected [CTEL-TM 6.2.1].
- With no history, skip this step and say so in the assumptions.

### 6. Reconcile the results and state a range

- Put all results side by side per task and in total. Where they differ clearly (practice note: by more than about 20 % of the lower value), find the cause: different scope, different assumptions, outdated ratio, optimistic expert. Discuss outliers until a common set of assumptions is used [CTEL-TM 6.2.1].
- Choose the final value with a reason. Do not average blindly (practice note). State the final estimate as a point value with a range and give the confidence level, because the estimate is subject to estimation error [FL-5.1.4].
- Show contingency as its own line with its basis, not hidden inside task estimates (practice note).

### 7. Check against constraints and agree trade-offs

- Convert effort to duration using the real capacity (number of people, availability, calendar) and compare with the deadline and the budget (practice note).
- When the estimate does not fit, do not shrink it. Present the options as trade-offs between quality, schedule, budget and the features delivered, using history and stakeholder priorities [CTEL-TM LO-6.2.5]. Options (practice note): reduce scope by risk level, add people, automate, accept a lower exit level and more residual risk, move the date, reduce the feature set. State the consequence of each.

### 8. Prepare for change and for tracking

- Evaluate the impact of project-wide changes in scope, budget, goals or schedule: list the affected tasks, re-apply the technique, and show the difference and the new range [CTEL-TM LO-6.2.4].
- During the project, compare actual effort with the estimate, identify deviations from the plan and propose measures, as part of test control [CTEL-TM LO-6.2.3]. Estimates are compared to actual time spent [CTEL-TM 6.2.1].
- Define re-estimation triggers (practice note): a change in scope, a lower incoming quality than assumed, actuals above the estimate on completed tasks, a new risk. In change management the test manager makes the effect of a change on testing visible and takes part in the decision (practice note on the role named in [CTEL-TM LO-6.2.6]).

### 9. Record what would change the estimate and report

- List the main assumptions and drivers, and for each the effect on the estimate if it is wrong (sensitivity) (practice note).
- Say which data to capture at the end (actual effort per task, defects found) so the next estimate can use better ratios (practice note).
- Produce the output below.

## Output format

One Markdown document per estimate.

```markdown
# Test effort estimate — <test object / release / iteration>

## Summary
- Estimate: <E> <unit> (range <low>–<high>); confidence <low / medium / high>
- Techniques used: <technique 1>, <technique 2> (<n> in total)
- Biggest drivers: <top 3 assumptions or factors>
- Constraint check: <deadline / budget> — <fits / does not fit by n>
- Status: draft for review; <n> assumptions; <n> open questions (<n> blocking)

## 1. Scope, unit and task breakdown
| ID | Task | Activity | Size or driver |
|---|---|---|---|

## 2. Influencing factors
| Factor | Evidence | Effect (up / down / none) | Assumption |
|---|---|---|---|

## 3. Technique results
### 3.1 <Technique>
- Inputs and source: ...
- Calculation: ...
- Result: <value or range>

## 4. Reconciliation and final estimate
| Task or total | Technique 1 | Technique 2 | Difference | Chosen | Reason |
|---|---|---|---|---|---|
- Contingency: <value, basis>

## 5. Defect-related effort
<expected defects discovered / resolved / delivered, time per defect, effort — or "not estimated: no history">

## 6. Constraints and trade-offs
<capacity, duration, deadline, budget; options with consequences when it does not fit>

## 7. Sensitivity, change impact and tracking
| Assumption or driver | If wrong | Effect on estimate |
|---|---|---|
- Re-estimation triggers; data to capture for calibration

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: <E-n>. Blocking: no
- **Q-1** (confirms A-1): <question>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] At least two techniques were applied, and the working (inputs, formula, result) is shown for each.
- [ ] Large work is decomposed into tasks; every task has an ID and an estimate that adds up to the total.
- [ ] The estimate is a range with a confidence level, not a single number, and the main assumptions are stated.
- [ ] Three-point values satisfy a ≤ m ≤ b; E and SD are recomputed; no SD is shown for an estimate with no (a, m, b).
- [ ] Every historical ratio or rate has a named source; nothing is invented. Guesses are labelled.
- [ ] A difference between techniques is explained and the chosen value has a reason.
- [ ] Contingency is a separate, explained line.
- [ ] Effort and duration are not mixed; the unit is stated everywhere.
- [ ] If the estimate does not fit the deadline or budget, trade-off options and their consequences are given.
- [ ] Sensitivity and re-estimation triggers are listed.
- [ ] After the title line, the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Definition, unit, breakdown | CTFL 5.1.4; CTEL-TM 6.2.1 | FL-5.1.4, CTEL-TM LO-6.2.1 |
| 2 Data and influencing factors | CTFL 5.1.4; CTEL-TM 6.2.1 | FL-5.1.4, CTEL-TM LO-6.2.1 |
| 3 Technique selection | CTFL 5.1.4; CTEL-TM 6.2.1 | FL-5.1.4, CTEL-TM LO-6.2.1 |
| 4 Applying techniques | CTFL 5.1.4; CTEL-TM 6.2.1 | FL-5.1.4, CTEL-TM LO-6.2.1 |
| 5 Defect-related effort | CTEL-TM 6.2.1 | CTEL-TM LO-6.2.2 |
| 6 Reconciliation, range | CTFL 5.1.4; CTEL-TM 6.2.1 | FL-5.1.4, CTEL-TM LO-6.2.1 |
| 7 Constraints and trade-offs | CTEL-TM 6.2 | CTEL-TM LO-6.2.5 |
| 8 Change impact, tracking | CTEL-TM 6.2 | CTEL-TM LO-6.2.3, CTEL-TM LO-6.2.4, CTEL-TM LO-6.2.6 |
| 9 Sensitivity and report | CTFL 5.1.4 | FL-5.1.4 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **test-planning**: use it to place this estimate in the budget and schedule of a test plan, and to set entry criteria and milestones that match it.
- **test-monitoring-and-reporting**: use it during the project to track actual effort against the estimate and to propose control actions when they diverge.
- **risk-based-testing**: use it first when the scope must be cut or ordered by risk, because that changes what is estimated.
- **regression-testing**: use it to size the regression suite whose execution and maintenance effort is estimated here.

## References

Read a file only at the step named.

| File | Read when |
|---|---|
| references/estimation-techniques.md | Steps 3 and 4: choosing a technique from the data you have, then formulas, procedures and worked illustrations for each technique. |
| references/estimation-worksheets.md | Steps 1, 2, 5–8: task breakdown template, influencing factors, defect-effort model, reconciliation rule, trade-off and change-impact tables, tracking. |
