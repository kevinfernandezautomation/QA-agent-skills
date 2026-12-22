---
name: test-planning
description: Writes or reviews a test plan for a project, release, iteration, test level or test type. Covers the context of testing, test scope and test objectives, assumptions and constraints, stakeholders and communication, a risk register summary, the test approach (test levels, test types, test techniques, test deliverables, independence of testing, test data and test environment requirements), entry criteria and exit criteria, test case prioritization, budget and schedule, metrics to collect, and deviations from the test policy and test strategy. Use when asked to "write a test plan", "review our test plan", "plan the testing", "define the test approach", "what is in and out of scope", "entry and exit criteria", "definition of ready and done for testing" or "plan testing for this release or sprint". Estimation, detailed risk rating and progress reporting are handed to related skills.
metadata:
  title: "Test Planning"
  activity: "Test management"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTFL v4.0.1; ISTQB CTAL-TM v3.0"
  glossary: "ISTQB Glossary terminology"
  summary: "Writes or reviews a test plan: scope, objectives, approach, levels and types, entry and exit criteria, risks, schedule and communication."
---
# Test Planning

Produce or review a **test plan** that tells stakeholders what will be tested, why, how, by whom, when and with which resources, and when testing is done. A test plan documents the means and the schedule for reaching the test objectives and shows that testing follows the test policy and test strategy, or explains where it deviates [FL-5.1.1]. Preparing it is also a thinking exercise: it forces the risks, schedule, people, tools, costs and effort of the test project to be faced early [FL-5.1.1].

Citations in brackets such as [FL-5.1.1] or [TM-1.4.2] name the syllabus learning objective a statement is based on; [CTAL-TM 1.2] names a section. Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- A user asks for a test plan: a master test plan, a plan for one test level or test type, a release plan or an iteration plan.
- An existing test plan must be reviewed, completed or brought up to date after a change in scope, schedule, risks, team or environment.
- Scope, test objectives, a test approach, entry criteria and exit criteria, or a Definition of Ready and Definition of Done for testing are needed.
- A tester is asked to contribute to release or iteration planning [FL-5.1.2].
- A project needs a decision on which test levels, test types and automation it should use, and why.

## When not to use

- A complete, rated product and project risk register is the main need → use **risk-based-testing**. This skill records the top risks and the plan's response to them.
- Effort or duration figures are needed → use **test-estimation**. This skill records its result.
- The need is to track progress, evaluate exit criteria or write status and completion reports → use **test-monitoring-and-reporting**.
- The need is a strategy for agile teams or teams of teams (quality ownership, quadrant mix, scaling) → use **agile-test-strategy**.
- Scope of regression testing for one change → use **regression-testing**. Test conditions or test cases → use **test-analysis** or **test-design**.
- Writing the organisation's test policy or organisational test strategy is out of scope. A test manager applies those documents to the project and records deviations [CTAL-TM 1.2].

## Inputs

Minimum: a description of the test object (what is built or changed) and the goal of the project. Use everything else that is available:

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Test policy and organisational test strategy | Step 1, 4 | Assume none; say so in section 4.4 |
| Software development lifecycle (SDLC) model | Step 1, 4 | Infer from the description (sprints, releases, phases); else state "unknown" |
| Test basis: requirements, user stories, designs, backlog | Step 1, 6 | Plan from the description; list the missing test basis as a risk |
| Stakeholders, roles, team size and skills | Step 2, 7 | Use role names only, no named people |
| Known risks, incident or defect history | Step 3 | Derive risks from the context and mark them unconfirmed |
| Constraints: deadline, budget, tools, environments, regulations | Step 2, 5, 7 | Leave the value open and raise a question |
| Existing test plan or templates | All | Use the organisation's template when one exists; otherwise the output format below |
| Earlier estimates and actuals | Step 7 | Hand over to test-estimation |

Never stall (practice note). Record each gap as an assumption (A-n) with its impact and continue with the most plausible reading. Never invent facts about the product, people or dates. If you can read a repository, pipeline configuration, issue tracker export or earlier reports, use them to ground the context and cite where each fact came from. If you only have the user's description, mark everything not stated as an assumption. A plan is a proposal for stakeholder agreement, not a decision.

## Workflow

### 1. Fix the plan type and the context of testing

- Decide what the plan covers: the whole project, one test level, one test type, a release or an iteration [TM-1.2.5, TM-1.2.6]. One output covers one plan type.
- Understand the context first and organise the planning around it [TM-1.1.1]: the test policy and organisational test strategy, the scope of testing, the test item, the product type, the industry and its regulations, and the SDLC [CTAL-TM 1.2].
- Record the test basis, the **test scope** (in and out, each with a reason) and the **test objectives**. Write each objective so that its achievement can be checked (see Step 5).
- When reviewing an existing plan, read it in full, then apply references/test-plan-review-checklist.md and continue with the steps below only for the parts that are missing or weak.

### 2. Record stakeholders, assumptions, constraints and communication

- List stakeholders with role, responsibility, relevance to testing and any hiring or training needs [FL-5.1.1]. Stakeholders differ in what they want from testing, and their knowledge of the domain, technology and project limits should shape scope and priorities [TM-1.2.1, TM-1.2.2].
- Keep assumptions (taken as true without confirmation) apart from constraints (fixed limits such as budget, deadline, tools, environments, people) [FL-5.1.1]. For each assumption name the consequence if it is false (practice note).
- Define communication: forms and frequency, owners, and document templates [FL-5.1.1]. Details of the reports themselves come from test-monitoring-and-reporting.

### 3. Summarise the risks and the plan's response

- Keep two lists: **product risks** (quality problems in the test object) and **project risks** (threats to the test project itself, such as late environments or staff shortage) [FL-5.2.2]. The risk level combines likelihood and impact [FL-5.2.1].
- For the top product risks, let the risk level set the thoroughness and scope of testing: the extent of testing, the test levels and test types, the techniques and coverage, the effort and the order of testing all follow from it [FL-5.2.3]. Name the response for each: testers with suitable experience, reviews and static analysis, test techniques and coverage levels, test types for the affected quality characteristics, dynamic testing including regression testing [FL-5.2.4].
- For each project risk record an owner and a contingency (practice note). Risks that testing cannot control, for example a late delivery, belong in the plan as assumptions or risks, not as promises.
- If the full register is not available, call risk-based-testing and import its result; otherwise list the top five risks with an unconfirmed level and mark them as such.

### 4. Choose the test approach

- Analyse the organisational test strategy together with the project context: domain and its regulations, technology and architecture, available testers and their skills, tool and licence limits, the SDLC [TM-1.4.2]. Experience-based testing needs testers with domain knowledge; mobile products need a limited, chosen set of devices; tool use can be limited by licences [CTAL-TM 1.4.2].
- Select the test approach (the typical choices are described in references/approach-and-criteria.md) and state the reason for each choice [TM-1.4.1, TM-1.4.2]. Combine approaches only with a stated split of where each applies.
- Assign **test levels** and **test types** with the testing quadrants and the test pyramid as aids [FL-5.1.6, FL-5.1.7]. Compare what is managed at each level and for each type [TM-1.2.5, TM-1.2.6]. Note how the SDLC changes the plan: iterative and hybrid models plan per release and iteration, and monitoring and metrics differ [TM-1.2.3, TM-1.2.4].
- State per level the test techniques (families only; test-design chooses them in detail), test deliverables, independence of testing, metrics to collect, test data requirements and test environment requirements [FL-5.1.1].
- Record **deviations** from the test policy and test strategy, each with its reason [FL-5.1.1].
- State what the executing agent or team can do. If tests are to be run by tools or by an AI agent, name which activities they perform and which need a human (practice note).

### 5. Define test objectives, entry criteria and exit criteria

- Make each test objective and each exit criterion SMART: specific, measurable, achievable, relevant, time-bound [TM-1.4.3]. Replace "good quality" by a measure and a threshold.
- **Entry criteria** are the preconditions for starting an activity. Cover availability of resources (people, tools, environments, test data, budget, time), availability of testware (test basis, testable requirements or user stories, test cases) and the initial quality of the test object, for example a passed smoke test [FL-5.1.3].
- **Exit criteria** define what must be achieved to declare an activity complete. Mix measures of thoroughness (coverage achieved, unresolved defects, defect density, failed test cases) with yes/no criteria (planned tests run, static testing done, all defects reported) [FL-5.1.3]. Running out of time or budget can also end testing, but then report the residual risk (see test-monitoring-and-reporting).
- Define entry and exit criteria per test level; they differ with the test objectives [FL-5.1.3]. In agile teams the entry criteria for a user story are the Definition of Ready and the exit criteria are the Definition of Done [FL-5.1.3].
- Give each criterion a measure, threshold, data source and owner (practice note).

### 6. Plan prioritisation and execution order

- Choose how test cases will be ordered, per level if they differ [FL-5.1.5]:
    - risk-based: order follows the risk analysis, highest risks first;
    - coverage-based: highest coverage first, or additional coverage (each next test adds the most new coverage);
    - requirements-based: order follows stakeholder priorities of the traced requirements.
- Record dependencies and resource windows that force a different order (practice note), and state what is dropped first if time runs short and who decides.
- In iterative lifecycles, state what the tester contributes at release and iteration planning [FL-5.1.2]: helping make user stories and acceptance criteria testable, taking part in product and project risk analysis, estimating test effort and shaping the approach at release level; analysing stories for risk and testability, splitting them into test tasks and identifying functional and non-functional test needs at iteration level.

### 7. Set budget, schedule and resources

- Obtain effort figures from test-estimation (ratios, extrapolation, Wideband Delphi, three-point estimation [FL-5.1.4]) and record the estimate with its range and assumptions. Do not make up numbers here.
- Build a schedule from the milestones of the SDLC: when each entry criterion must be met, when each test activity runs, and when test completion happens (at the end of a test level, an iteration, a release or the project) [FL-5.3].
- Plan resources: people and skills, tools, test environments, test data. Where the available time or budget is less than the estimate, record that as a project risk with options (reduce scope by risk level, add resources, accept a lower exit level, move the date) instead of silently shrinking the estimate (practice note).
- Describe how testware is identified and version-controlled so that test results can be tied to test item versions [FL-5.4.1].

### 8. Plan monitoring, control and reporting

- List the metrics to collect and the exit criterion or objective each one serves: progress, product quality, defect, risk, coverage and cost metrics [FL-5.3.1]. A metric with no decision behind it is dropped (practice note).
- Name report types, audiences, frequency and formality, and the control actions that can be expected, such as reprioritising tests when a risk becomes an issue, adjusting the schedule after an environment delay, or adding resources [FL-5.3, FL-5.3.2].
- Say when and how the plan itself is updated (practice note): at milestones and whenever scope, risks or estimates change materially.

### 9. Review the plan for consistency and release it

- Check the chain objectives → exit criteria → metrics → risks → approach → estimate: each exit criterion has a metric and each product risk has a response (see the checks below).
- Gain agreement from the stakeholders who must approve the plan and communicate the agreed version where the team can find it (practice note).
- Produce the output below. Keep the plan as short as the context allows; omit a section only with the note "not applicable" and a reason.

## Output format

One Markdown document per plan. For a review of an existing plan, give the Summary, the findings table from references/test-plan-review-checklist.md and the assumptions section. If the organisation has its own plan template or follows the ISO/IEC/IEEE 29119-3 templates [FL-5.1.1], keep its headings and fill them from this structure.

```markdown
# Test plan — <test object, release or iteration> (<plan type>)

## Summary
- Plan type and period: <master / level / type / release / iteration>; <dates or iteration range>
- Test object and version: <...>
- Scope: <n> items in, <n> out; test objectives: <n>
- Approach: <approach choices>; levels <list>; types <list>
- Top risks: <R-IDs and levels>
- Criteria: <n> entry, <n> exit (<n> measurable, <n> yes/no)
- Effort and schedule: <estimate with range, source>; milestones <list>
- Deviations from test policy and test strategy: <none / n>
- Status: draft for stakeholder agreement; <n> assumptions; <n> open questions (<n> blocking)

## 1. Context, scope and objectives
- Test item(s), test basis, SDLC, test policy and test strategy used, regulations
- Scope table: item | in / out | reason
- Test objectives: TO-1 <specific, measurable objective with date or milestone>

## 2. Stakeholders, assumptions, constraints, communication
- Stakeholders: role | responsibility | relevance to testing | training or hiring need
- Assumptions (A-n) and constraints (K-n)
- Communication: form | audience | frequency | owner

## 3. Risks
| ID | Type | Risk | Likelihood | Impact | Level | Response in this plan | Owner |
|---|---|---|---|---|---|---|---|

## 4. Test approach
- 4.1 Approach and why it fits the context
- 4.2 Table: test level | test types (quadrant) | technique families | automation | who tests | independence
- 4.3 Test deliverables, test data, test environments, tools, metrics to collect
- 4.4 Deviations from the test policy and test strategy, with reasons

## 5. Entry and exit criteria
| Level or activity | Entry criteria | Exit criteria | Measure and threshold | Source and owner |
|---|---|---|---|---|

## 6. Prioritisation and execution order
- Strategy per level, dependencies, what is cut first and who decides

## 7. Budget, schedule and resources
- Estimate (range, assumptions, source), milestones, resources, testware identification

## 8. Monitoring, control and reporting
- Metric | serves criterion or objective | source | frequency
- Report types and audiences; expected control actions; plan update triggers

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: <section>. Blocking: no
- **Q-1** (confirms A-1): <question>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] The plan type is stated and the plan covers one plan type; scope lists what is out as well as what is in.
- [ ] Every test objective and every exit criterion has a measure, a threshold and a date or milestone; none says only "good quality" or "enough testing".
- [ ] Entry and exit criteria exist for every test level or activity in the plan, and exit criteria mix measures of thoroughness with yes/no criteria.
- [ ] Product risks and project risks are kept apart; every top product risk has a response in the approach; every project risk has an owner.
- [ ] The approach states its reasons, derived from the context factors, and every deviation from the test policy and test strategy is listed with a reason.
- [ ] Test levels and test types are assigned, and test data, test environment and independence of testing are addressed.
- [ ] Effort figures come from an estimation, show a range and assumptions, and the schedule fits the milestones; any gap between available and estimated time is a recorded risk.
- [ ] Every metric serves an exit criterion or a stated decision; report audiences and frequency are named.
- [ ] No fact about the product, people or dates is invented; every gap is an assumption with an impact.
- [ ] After the title line, the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Plan type and context | CTFL 5.1.1; CTAL-TM 1.1.1, 1.2 | FL-5.1.1, TM-1.1.1, TM-1.2.5, TM-1.2.6 |
| 2 Stakeholders, assumptions, communication | CTFL 5.1.1; CTAL-TM 1.2 | FL-5.1.1, TM-1.2.1, TM-1.2.2 |
| 3 Risks | CTFL 5.2.1–5.2.4 | FL-5.2.1, FL-5.2.2, FL-5.2.3, FL-5.2.4 |
| 4 Test approach, levels, types | CTFL 5.1.1, 5.1.6, 5.1.7; CTAL-TM 1.2.3–1.2.6, 1.4.1, 1.4.2 | FL-5.1.1, FL-5.1.6, FL-5.1.7, TM-1.2.3, TM-1.2.4, TM-1.2.5, TM-1.2.6, TM-1.4.1, TM-1.4.2 |
| 5 Objectives, entry and exit criteria | CTFL 5.1.3; CTAL-TM 1.4.3 | FL-5.1.3, TM-1.4.3 |
| 6 Prioritisation, iteration and release planning | CTFL 5.1.2, 5.1.5 | FL-5.1.2, FL-5.1.5 |
| 7 Budget, schedule, resources | CTFL 5.1.4, 5.3, 5.4.1 | FL-5.1.4, FL-5.4.1 |
| 8 Monitoring, control, reporting | CTFL 5.3, 5.3.1, 5.3.2; CTAL-TM 1.1.2 | FL-5.3.1, FL-5.3.2, TM-1.1.2 |
| 9 Review and release of the plan | CTAL-TM 1.1.1 | TM-1.1.1 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **risk-based-testing**: use it before or during Step 3 for a full, rated risk register and for risk-based mitigation choices; import its result into section 3.
- **test-estimation**: use it for Step 7 to produce an effort estimate with ranges from at least two techniques.
- **test-monitoring-and-reporting**: use it once testing starts, to track the plan's metrics and exit criteria and to write progress and completion reports.
- **agile-test-strategy**: use it instead when the need is the strategy for agile teams or teams of teams, not a plan for one project or iteration.
- **regression-testing**: use it to scope regression testing for a change when this plan mentions regression-averse choices.

## References

Read a file only at the step named.

| File | Read when |
|---|---|
| references/test-plan-content.md | Steps 1, 2, 4, 7, 8: what each plan section must contain, and how plan content changes with test level, test type and lifecycle. |
| references/approach-and-criteria.md | Steps 4–6: approach choices, context factors, quadrants and pyramid, SMART objectives, and catalogues of entry and exit criteria. |
| references/test-plan-review-checklist.md | Step 1 (reviewing an existing plan) and Step 9 (final check): review questions with severity. |
