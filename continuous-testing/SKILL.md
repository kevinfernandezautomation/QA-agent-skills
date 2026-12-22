---
name: continuous-testing
description: Plans or reviews continuous testing in a DevOps delivery pipeline. Places tests and quality gates in each stage (commit stage, automated acceptance stage, delivery, deployment, release on demand, monitoring), tiers regression suites and pull request checks, balances automated and manual testing (exploratory, crowd, quality hunting, API and contract testing), applies shift-left and shift-right practices (test-first, feature toggles, canary, blue-green and dark launches, chaos engineering, telemetry), and sets up quality reporting, test data, environments and traceability in the pipeline. Use when asked to "add tests to our CI/CD pipeline", "where should quality gates go", "what should run on every commit", "how do we test in production", "shift left and shift right", "DORA metrics" or "how does testing fit DevOps". Does not write automation code or design its framework.
metadata:
  title: "Continuous Testing in DevOps"
  activity: "Agile & DevOps"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CT-QDO v1.0"
  glossary: "ISTQB Glossary terminology"
  summary: "Places tests and quality gates along a delivery pipeline and balances automated and manual work with shift-left and shift-right practice."
---
# Continuous Testing in DevOps

Plan, or review, how testing runs through a DevOps value stream: where each kind of test runs in the CI/CD pipeline, what each quality gate decides, which tasks stay manual, how the pipeline is supported by data, environments and traceability, and how feedback from automated tests, manual testing and production flows back into the team. Continuous testing means testing from the first idea through production and beyond, not as a separate phase.

Citations in square brackets name the learning objective whose syllabus section a statement rests on (QDO = CT-QDO). Statements marked "(practice note)" are practical guidance added beyond the syllabus.

## When to use

- A user asks how to add tests or quality gates to a CI/CD pipeline, or which tests should run on commit, on merge, after deployment and in production.
- A team moves to DevOps or continuous delivery and must decide what is automated and what stays manual.
- The pipeline is slow, its gates are ignored, or release decisions lack quality information.
- A team wants to test in production safely (canary releases, feature toggles, monitoring) or to use telemetry as test feedback.
- Quality reporting must combine automated and manual results, or the delivery process needs a review against delivery and operational performance metrics.

## When not to use

- The question is whether or what to automate, or what it returns → use **test-automation-strategy**.
- The need is the framework behind the automated tests → use **test-automation-architecture**.
- Automated tests already fail or flicker → use **flaky-test-analysis**.
- The need is the test approach of Agile teams (quality ownership, test levels per iteration) → use **agile-test-strategy**.
- The need is to choose regression tests for one change → use **regression-testing**.
- Writing automation code or tool-specific pipeline files is implementation; this skill produces the plan and checks it.

## Inputs

Required: a description of how software is built and released today, or is intended to be.

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Delivery model: branching, release cadence, environments | Steps 1, 2, 3 | Assume short-lived feature branches merged through pull requests and a production-like test environment |
| Current pipeline: stages, durations, failure history | Steps 2, 3, 8 | Treat as greenfield; plan a walking skeleton |
| Test inventory: levels, types, duration, automated or manual | Steps 3, 4 | Assume unit and component tests exist and end-to-end tests are mostly manual |
| Release and deployment strategy, risk appetite | Steps 2, 3, 6 | Assume continuous delivery with a human release decision |
| Roles and team structure | Steps 1, 4 | Assume one cross-functional team that owns build, test and run |
| Current delivery metrics | Steps 1, 7 | Plan to measure the four delivery metrics first |
| Constraints: compliance, audit, data privacy | Steps 5, 6, 7 | Assume personal data must not leave production unmasked |

Never stall on missing information (practice note). Record each gap as an assumption (A-n) with its impact and continue. Raise an open question (Q-n) only where the answer could change a gate, a stage or a release decision.

If you can edit pipeline definitions or run the pipeline (practice note): implement one increment at a time, measure real durations, and prove each gate by making a test fail on a branch and confirming the pipeline stops. If you can only design: deliver the stage table, label durations as estimates, and name the measurement that would replace them.

## Workflow

### 1. Baseline the delivery process and set objectives

- Record the four delivery metrics [QDO-1.1.3]: change lead time (commit to successful production deployment), deployment frequency, change fail percentage (deployments that cause production failures needing a hotfix or rollback) and failed deployment recovery time. Add reliability (availability, latency, performance efficiency, scalability) as the operational indicator. If a value is unknown, measuring it is the first backlog item.
- Check the five CALMS elements for the contribution of testing [QDO-1.1.4]: culture (whole-team ownership of quality), automation (everything as code in the pipeline), lean (remove waste; tests must not become bottlenecks), measurement (actionable quality and efficiency metrics), sharing (feedback from tests as shared information).
- Locate the wall of confusion [QDO-1.1.2]: handovers between development and operations where testing sits on one side. Use the three ways to find problems [QDO-1.1.5]: flow (handovers, batch size, bottlenecks), feedback (slow or missing signals) and continuous learning (no experiments, no retrospectives on quality).
- Treat DevOps as a culture of collaboration, communication and continuous improvement with automation and monitoring at every phase, not as a tool or a team name [QDO-1.1.1]; judge success by delivery outcomes and the quality of what is delivered.
- Note who does what [QDO-1.2.1, QDO-1.2.2, QDO-1.2.3]: a cross-functional team shares responsibility for quality, platform teams may provide self-service infrastructure, and a site reliability engineering team may set service level objectives that testing and monitoring must show are met (indicators measured by tests before release and by monitoring in operation). Watch for the anti-patterns of separate development and operations silos, "development does not need operations" and DevOps as a separate tools team.
- State test objectives for DevOps [QDO-2.1.2]: build confidence like in any model, plus supply early and continuous feedback; automation spans all levels and types, with some manual testing remaining. Derive them from a test and quality policy and a risk-based quality engineering strategy [QDO-2.1.1].

### 2. Model the value stream and choose the delivery mode

- Map the value stream from commit to release and create a walking skeleton: all stages connected with minimal content, driven by quality gates that trigger the next stage [QDO-2.2.6].
- Name the stage groups and what testing does in each [QDO-2.2.1–2.2.5]: continuous discovery (test-first examples, readiness and done checklists), continuous integration, continuous delivery, continuous deployment, release on demand, continuous monitoring.
- Decide between continuous delivery (software always deployable, a person decides to deploy) and continuous deployment (every change that passes its automated tests goes to production without human involvement) [QDO-2.2.3, QDO-2.2.4]. Continuous deployment needs: built-in quality practices, an automated and controlled deployment, trust in the automated suite, deployment and release strategies, and the ability to roll back or roll forward quickly [QDO-2.2.4].
- List the non-testing pipeline activities so that tests have places to attach [QDO-4.2.1]: source management, branching and merging, build artifacts and dependencies, coding-standard checks, pipeline configuration, release management, monitoring and feedback.

### 3. Place tests and quality gates in each stage

- Commit stage [QDO-2.2.2, QDO-2.2.6]: build, static analysis, automated low-level tests and a selection of component, integration and system tests; add vulnerability and dependency scanning. Set gates on agreed thresholds (for example coverage or test time) and split the stage into parallel jobs when it gets long (the syllabus example is over five minutes).
- Automated acceptance stage [QDO-2.2.2, QDO-2.2.6]: tests that the software meets the specification and user needs; start with a few tests of every type and grow incrementally; run in parallel in separate environments where resources allow.
- After deployment to a production-like environment [QDO-2.2.3]: smoke tests first, then the planned tests, in multiple environments in parallel where resources allow.
- Failing build rule [QDO-2.2.2]: small changes, wait for the tests, and stop and fix on failure, possibly by rolling back.
- Pull requests [QDO-2.1.4]: the review gate before merge; they support knowledge sharing, standards through static analysis, traceability of change history, small changes and accountability, and can start automated test runs.
- Regression [QDO-3.2.1]: keep several suites with different coverage that run before merge, after merge or overnight; select by risk (for example changed code), tags and filters, or affected features; run a full regression suite before release; balance suite size against coverage and resource use.
- Put everything in configuration management (tests, deployment scripts, test data, environment configuration) and make pipeline scripts easy to investigate when they fail [QDO-2.2.2].
- Use the stage table in references/pipeline-stages-gates-and-release.md as the output skeleton.

### 4. Balance automated and manual tasks

- For every test level and type decide whether automation is essential, useful or optional, and what stays manual with the reason [QDO-3.2.3]. In DevOps automation is applied to all levels and types, relies heavily on infrastructure as code, and often includes testing in production; the main challenge is the different needs of levels (integrated components for end-to-end, mocked services for component tests), which containers help manage [QDO-3.2.3].
- Prepare API testing [QDO-3.2.2]: functional, reliability, performance and security aspects; benefits (fast feedback, easy pipeline integration, early testing) and challenges (coverage of complex APIs, updating tests with contract changes, external dependencies). For contract testing: define the contract, write consumer and provider tests against it, run them in the pipeline, version contracts in version control.
- Keep the manual work that adds information automation cannot [QDO-3.3.1]: static testing of stories and pull requests, usability judgement, stakeholder confidence.
- Wire exploratory testing into the pipeline [QDO-3.3.2]: charters in the team backlog, sessions triggered from the pipeline, results registered so that they count in gates and reports.
- Choose crowd testing for breadth across personas and devices, with attention to confidentiality, knowledge and motivation risks [QDO-3.3.3]. Use quality hunting events to build a shared view of the quality level [QDO-3.3.4].

### 5. Automate the supporting capabilities

- Single source of truth for testware [QDO-3.1.1]: each information type lives in one system (information management, version control, artifact management, observability).
- Traceability between test basis and testware, maintained by tools and bi-directional [QDO-3.1.2].
- Test data management automation [QDO-3.1.4]: design, generation, validation, organisation in version control, anonymisation, refresh and cleanup; practices of synthetic data, cloning, subsetting and masking; risks of incomplete coverage, resource use and breaches of privacy rules.
- Test environment management [QDO-3.1.6]: standardised, controlled, automated, right-sized and on demand; use infrastructure as code (declarative or imperative, idempotent, environment parity) and containers [QDO-4.2.3, QDO-4.2.9]; test environments are deployed the way production is [QDO-2.2.6].
- Keep a software bill of materials in the pipeline and stop the pipeline on a detected vulnerability [QDO-4.2.8].

### 6. Apply shift-left and shift-right practices

- Shift left [QDO-2.1.1, QDO-2.2.1]: collaborative story writing, example-driven specifications, acceptance test-driven or behavior-driven work, definition of ready and of done, pair programming, static testing.
- Choose release strategies [QDO-4.2.2]: canary, blue-green, rolling, phased, progressive delivery, hotfix, dark launch; A/B testing compares variants with real users [QDO-2.2.4].
- Separate deployment from release with feature toggles [QDO-4.2.4]; test both toggle states and interdependent features; retire obsolete toggles.
- Shift right [QDO-2.1.3, QDO-2.2.5]: continuous monitoring and observability in production using telemetry (logs, traces, metrics) against agreed indicators [QDO-4.2.7]; chaos engineering only with a reliable pipeline and painless rollback [QDO-4.2.6].
- Add safeguards for testing in production (practice note): limit exposure, define a kill switch and a rollback trigger, mask personal data, keep test traffic identifiable.

### 7. Set up quality reporting and feedback

- Build the quality report from the pipeline and from manual results [QDO-3.1.3]: choose KPIs, collect and automate data gathering at each stage, clean and normalise, store centrally, visualise, monitor continuously, make the dashboard available to all stakeholders.
- Include manual test results through the test management tool; keep one location for the combined metrics [QDO-3.1.3].
- Use statistical analysis over many runs [QDO-3.1.5]: trends, inconsistent tests, slow steps, A/B results, predictions; metrics such as requirements coverage, code coverage, defect density, mean time between failures.
- Feed results into retrospectives and the next backlog [QDO-3.1.3, QDO-2.2.5].

### 8. Implement incrementally and keep improving

- Follow the six increments [QDO-2.2.6]: walking skeleton, build and deployment automation, commit stage, acceptance stage, release automation, and continuous evolution of the pipeline with measures such as lead time per activity.
- Improve with lean thinking [QDO-2.2.6]: split long test executions into parallel jobs, remove jobs without value.
- Choose a branching strategy [QDO-4.2.5]: trunk-based development for mature teams with strong automation, or short-lived feature branches merged by pull request.
- Match tool categories to the stages [QDO-4.1.1, QDO-4.1.2]: version control, pipeline, configuration management, static analysis, unit, API, functional, performance, security, test data, environment provisioning, monitoring.

### 9. Check pitfalls and record the plan

- Check the typical pitfalls [QDO-1.1.6]: no management support, removing operations instead of transforming it, replacing Agile, one fixed way of doing DevOps, DevOps as a job title only, a DevOps team without change elsewhere, automation to reduce people, tools without cultural change, a pipeline with little test automation, only automated testing where manual testing would help.
- Produce the output below and mark each gate as "enforced" or "informational".

## Output format

One markdown document per product or team.

```markdown
# Continuous testing plan — <product / team>

## Summary
- Delivery mode: <continuous delivery / continuous deployment>; branching: <...>
- Baseline: lead time <...>, deployment frequency <...>, change fail <...>, recovery time <...> (measured / estimated)
- Biggest gaps: <3 items>; first increment: <...>
- Gates: <n enforced, n informational>
- Status: draft; durations marked "estimate" need measurement

## 1. Baseline and objectives
<delivery metrics, CALMS findings, wall of confusion, objectives>

## 2. Value stream and pipeline
<stages from commit to monitoring; delivery mode and why>

## 3. Tests and gates by stage
| Stage | Trigger | Environment | Tests and checks | Gate criteria | Target duration | On failure |
|---|---|---|---|---|---|---|

## 4. Automated and manual balance
| Test level / type | Automation (essential / useful / optional) | Manual part | Reason |
|---|---|---|---|

## 5. Supporting capabilities
<single source of truth, traceability, test data, environments, dependencies>

## 6. Shift-left and shift-right practices
<practices, release strategy, toggles, production feedback, safeguards>

## 7. Quality reporting and feedback
<KPIs, sources, audience, dashboard, analysis over time>

## 8. Increments and improvement
| Increment | Content | Done when |
|---|---|---|

## 9. Risks and pitfalls
| Risk or pitfall | Evidence | Countermeasure |
|---|---|---|

## Assumptions & open questions
- **A-1**: <assumption>. Impact: <...>
- **Q-1** (confirms A-1): <question>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] The four delivery metrics are baselined or scheduled for measurement, and objectives refer to them.
- [ ] Every stage has tests, a gate criterion, a target duration and a failure action; the commit stage is short enough to give feedback to the person who just committed.
- [ ] The delivery mode (continuous delivery or deployment) is chosen with reasons, and rollback or roll-forward is defined.
- [ ] Regression is tiered, with a rule for selecting tests, and a full suite runs before release.
- [ ] For each test level and type the plan says automated, manual or both, with a reason; manual and exploratory results appear in the quality report.
- [ ] Test data, environments and testware are defined as code or under version control; personal data is masked or synthetic.
- [ ] Every shift-right practice has safeguards and a way to stop it.
- [ ] Reporting names KPIs, sources, audiences and how trends are used.
- [ ] The plan is incremental, with a walking skeleton first and a first increment that can be finished soon.
- [ ] No product or tool name appears; use "the pipeline tool", "the test management tool".
- [ ] After the title line the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Baseline and objectives | CT-QDO 1.1.1–1.1.5, 1.2.1–1.2.3, 2.1.1, 2.1.2 | QDO-1.1.1, QDO-1.1.2, QDO-1.1.3, QDO-1.1.4, QDO-1.1.5, QDO-1.2.1, QDO-1.2.2, QDO-1.2.3, QDO-2.1.1, QDO-2.1.2 |
| 2 Value stream, delivery mode | CT-QDO 2.2.1–2.2.6, 4.2.1 | QDO-2.2.1, QDO-2.2.2, QDO-2.2.3, QDO-2.2.4, QDO-2.2.5, QDO-2.2.6, QDO-4.2.1 |
| 3 Tests and gates by stage | CT-QDO 2.1.4, 2.2.2, 2.2.3, 2.2.6, 3.2.1 | QDO-2.1.4, QDO-2.2.2, QDO-2.2.3, QDO-2.2.6, QDO-3.2.1 |
| 4 Automated and manual balance | CT-QDO 3.2.2, 3.2.3, 3.3.1–3.3.4 | QDO-3.2.2, QDO-3.2.3, QDO-3.3.1, QDO-3.3.2, QDO-3.3.3, QDO-3.3.4 |
| 5 Supporting capabilities | CT-QDO 3.1.1, 3.1.2, 3.1.4, 3.1.6, 4.2.3, 4.2.8, 4.2.9 | QDO-3.1.1, QDO-3.1.2, QDO-3.1.4, QDO-3.1.6, QDO-4.2.3, QDO-4.2.8, QDO-4.2.9 |
| 6 Shift left and shift right | CT-QDO 2.1.1, 2.1.3, 2.2.1, 2.2.4, 2.2.5, 4.2.2, 4.2.4, 4.2.6, 4.2.7 | QDO-2.1.1, QDO-2.1.3, QDO-2.2.1, QDO-2.2.4, QDO-2.2.5, QDO-4.2.2, QDO-4.2.4, QDO-4.2.6, QDO-4.2.7 |
| 7 Quality reporting | CT-QDO 3.1.3, 3.1.5 | QDO-3.1.3, QDO-3.1.5 |
| 8 Incremental implementation | CT-QDO 2.2.6, 4.1.1, 4.1.2, 4.2.5 | QDO-2.2.6, QDO-4.1.1, QDO-4.1.2, QDO-4.2.5 |
| 9 Pitfalls | CT-QDO 1.1.6 | QDO-1.1.6 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **agile-test-strategy**: use it for the team-level test strategy that the pipeline plan supports (quality ownership, test levels, improvement loops).
- **test-automation-architecture**: use it to design the framework and testware behind the automated stages.
- **flaky-test-analysis**: use it when gates fail for unclear reasons or results flicker between runs.
- **regression-testing**: use it to select and prioritise regression tests for a change.
- **exploratory-testing**: use it to write charters and run sessions for the manual part of the pipeline.

## References

Read a reference only at the step named.

| File | Read when |
|---|---|
| references/pipeline-stages-gates-and-release.md | Steps 2, 3 and 6: stage-by-stage test placement, gate catalogue, regression tiers, pull request checks, release and deployment strategies, feature toggles. |
| references/automation-manual-and-shift-practices.md | Steps 4 and 6: automation decision worksheet, API and contract testing, manual approaches, shift-left and shift-right practices with safeguards. |
| references/pipeline-support-reporting-and-adoption.md | Steps 1, 5, 7, 8 and 9: delivery metrics, CALMS, single source of truth, test data and environment management, quality reporting, incremental adoption and pitfalls. |
