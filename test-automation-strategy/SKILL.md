---
name: test-automation-strategy
description: Defines or reviews a test automation strategy, deciding what to automate and why, which tests suit automation, whether the return on investment justifies it, and how to scope, resource, deploy and improve the solution. Covers objectives, success factors, investment criteria, cost of ownership, licensing, roles, the target test distribution with shift left and shift right, lifecycle fit, a time-based ROI model, deployment risks, metrics, and the move from manual testing toward continuous testing. Use when asked "should we automate this", "what should we automate first", "automation ROI", "test automation roadmap", "build or buy a test tool", "why is our automation not paying off", or to review an automation proposal. Does not design the framework; hands that off to test-automation-architecture.
metadata:
  title: "Test Automation Strategy"
  activity: "Test automation"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CT-TAS v1.0; ISTQB CTAL-TAE v2.0"
  glossary: "ISTQB Glossary terminology"
  summary: "Decides what to automate and why, with suitability, ROI, scope, resources, deployment and improvement plans for test automation."
---
# Test Automation Strategy

Decide whether, what and how to automate tests, and record the decision as a strategy that a team can execute and revisit. The strategy fixes objectives and scope, tests the investment case with a simple return-on-investment model, selects the tests worth automating, chooses the solution and resources, and plans deployment, metrics and improvement. It answers "should we, and where do we start?", not "how is the framework built?".

Citations in square brackets name the learning objective whose syllabus section a statement rests on (TAS = CT-TAS, TAE = CTAL-TAE). Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- A user asks whether to automate, what to automate first, how much automation is enough, or what automation will return.
- A team starts test automation, extends it to another product or level, or wants to move manual regression testing into automation.
- Existing automation is slow, costly to maintain or ignored, and its assets and practices need an evaluation.
- A proposal for management needs objectives, costs, benefits and a roadmap.
- An existing automation plan, tool decision or roadmap must be reviewed for gaps.

## When not to use

- The need is the technical design of the framework (layers, interfaces, design patterns, pilot, pipeline integration) → use **test-automation-architecture** after this skill.
- Automated tests already exist and fail or behave unpredictably → use **flaky-test-analysis**.
- The need is to place tests and quality gates along a delivery pipeline → use **continuous-testing**.
- The need is to pick which regression tests to run for a given change → use **regression-testing**.
- Writing the automated scripts or building the tools is implementation and out of scope; this skill stops at the strategy.

## Inputs

Required: a description of the system under test (SUT) or product and what the requester hopes automation will achieve.

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| SUT type, architecture, platforms, interfaces | Steps 2, 4, 8 | Assume a layered system with a UI and service interfaces; say so |
| Objectives and stakeholders | Steps 1, 9 | Derive objectives from the list in Step 1 and mark them as assumed |
| Lifecycle model and release cadence | Steps 3, 7 | Assume iterative delivery with two-week iterations |
| Existing tests: number, manual duration, run frequency, current automation | Steps 3, 5 | Use illustrative figures, mark each one "assumed", and report a range instead of one number |
| Team skills, headcount, existing tools and licences | Steps 2, 6 | Assume little programming skill and no tool in place |
| Constraints: budget, deadline, regulation | Steps 2, 3, 6 | Assume none and flag the risk |

Never stall on missing information (practice note). Record each gap as an assumption (A-n) with its impact and continue. Raise an open question (Q-n) only where the answer could change the go or no-go decision, a priority or a cost figure.

If you can reach the code base, build system or pipeline, measure instead of guessing: count tests, read execution times and failure rates from past runs, list existing scripts and tools (practice note). If you can only reason from what you are given, label every figure as given, estimated or assumed.

## Workflow

### 1. Set objectives and scope

- Give the strategy these headings, each with at least one line even if the answer is "not yet decided": intended purpose, risks, scope, stakeholders, tools, test automation architecture, environments [TAS-1.1.1].
- Write objectives from this menu [TAS-1.1.1]: better test efficiency, broader and deeper coverage, better quality of the SUT, lower total cost and time to market, tests that people cannot perform manually, shorter execution time, higher test frequency. Give each a target and a measure (practice note); an objective nobody can measure is an assumption.
- State the advantages and disadvantages that apply here [TAE-1.1.1]. Advantages include more tests per build, tests that are impossible manually, quicker feedback and more consistent execution. Disadvantages include added cost and hiring, initial investment, upkeep effort, rigid tests and defects introduced by the automation itself.
- State the limits: not every manual test can be automated, automated tests check only what they are programmed to check, and only results an automated test oracle can verify [TAE-1.1.1].

### 2. Analyse the SUT, the organisation and the success factors

- Analyse the SUT with manual testers, business stakeholders and analysts if possible [TAE-2.2.1]. Record which test process activities are automated (management, design, generation, execution), which test levels and test types, which roles and skill sets, which products and product lines, the kinds of SUT to support, the availability and quality of test data, and how unreachable parts such as third-party systems are emulated.
- Assess testability [TAE-2.1.1]: observability (interfaces that show results), controllability (interfaces that drive the SUT) and architecture transparency. Record gaps as risks; fixing them late is expensive.
- Check the organisation [TAS-5.3.1]: development policies and practices, existing automation projects that could be reused, in-house experts, availability of test environments, tools and licences already owned.
- Check the project [TAS-5.3.2]: domain regulation, platforms, programming language and technology stack, maturity and timeline, stakeholder buy-in, team knowledge (a skills matrix helps), management support and budget, relevant quality characteristics.
- Rate each technical success factor as present, partial or missing [TAS-1.1.2]: SUT testability, a defined strategy, a clear architecture, a usable framework, reporting, easy troubleshooting, a suitable environment, documented and traceable tests, easy maintenance, up-to-date tests, a deployment plan, an execution plan, retirement of obsolete tests, exception handling. Few projects have all of them; list what the strategy must create. A pilot checks tool and technology viability.

### 3. Test the investment case

- Check the investment criteria [TAS-1.1.3]: cost of introduction (engineers, hardware, training), current lifecycle phase (earlier gives value sooner), planned project duration (a short project may never repay), and maintenance cost.
- Compute the return with the time-based model in references/roi-and-test-selection.md [TAS-5.1.1]: ROI = savings / investment, in time units, with cost converted to time by a project rate. Report the turning point (the run or sprint where savings catch up with investment) and compare it with the planned duration; if the project ends before the turning point, recommend manual execution for that scope [TAS-5.1.1].
- Run a sensitivity check (practice note): vary the two least certain inputs by 50% in both directions and say whether the decision changes.
- Remember that execution time drives the investment; placing tests at the right level of the pyramid shortens it and improves the return [TAS-5.1.1].
- Plan for a period of higher cost while manual and automated testing run side by side [TAS-6.1.1].

### 4. Choose the target distribution

- Draw the current state: number of tests per level (component, component integration with test doubles, contract, API, UI), split manual and automated, and the same picture for the target state [TAS-3.1.1].
- Name the current shape (pyramid, ice cream cone, hourglass, umbrella) and pick a realistic next shape rather than the ideal one, for example umbrella to hourglass [TAS-3.1.1, TAS-3.1.2]. The choice depends on culture, engineering maturity, the lifecycle and the SUT architecture; mainframe systems rely on terminal access, batch jobs and databases, while services allow API and contract tests [TAS-3.1.2].
- Plan the improvement bottom-up [TAS-3.1.3]: low code coverage means missing component tests; review and improve their quality; use test doubles to move UI and API checks earlier; add contract tests to find the root cause of interface defects sooner.
- Add shift-right items where useful: monitoring and feedback after release, canary releases and dark launches, with observability to decide on rollback [TAS-3.1.3].
- Output a prioritised backlog of automation items with entry criteria [TAS-3.1.3]. See references/distribution-lifecycle-and-deployment.md.

### 5. Select and prioritise the tests to automate

- Score every candidate against the suitability questions [TAS-3.3.1] (technical feasibility, team readiness, return, value of frequent runs, suite membership, repeatability, ease of maintenance, business criticality, reuse). Record yes, no or unknown for each.
- Mark tests only automation can do [TAS-3.3.2] and test conditions that are hard to automate [TAS-3.3.3]; keep the latter manual unless a workaround exists (for example a time-dependent check made possible by controlling the clock through a test double).
- Prioritise by risk and business impact; complete automation is not achievable, just as exhaustive testing is not [TAS-2.2.1]. Automate first the high-priority tests with long manual execution [TAS-5.3.2].
- When converting manual tests [TAS-6.1.1]: confirm the manual test works first; remove functional overlap by making repeated steps (such as signing in) one reusable component; keep shared test data in one place; capture values that later tests depend on; define preconditions and automate their creation.
- Add automated confirmation tests for fixed defects; they are narrow and join the regression suite [TAS-4.1.2].

### 6. Choose the solution, tools and resources

- Compare ownership options on cost of ownership [TAS-2.1.1]: in-house solution on open-source or commercial tools, non-customisable commercial solution, or outsourcing with measurable expectations in the contract.
- Compare licensing models [TAS-2.1.2]: open source, per user or machine, floating, runtime.
- List the cost factors [TAS-2.1.3]: time, expertise and number of test automation engineers (TAEs), hardware, licences, adaptability, maintenance, platforms, pipeline support, test management integration and reporting. On-demand cloud resources reduce upkeep but can cost more when machines are left running.
- Define roles and skills [TAS-2.2.1]: skilled TAEs, at least one domain expert who understands the test objectives, and the people skills to train and motivate the team.
- Derive tool requirements from Step 2 and compare candidates in a table with tools as columns, requirements as rows and priorities in the cells [TAE-1.2.2, TAE-2.2.2]. No single tool may fit everything. Present the proposal to stakeholders for approval. Match tool language to the SUT language for technical teams; low-code or no-code tools can suit teams with little programming.
- Plan a pilot before committing [TAS-1.1.2]; its design belongs to test-automation-architecture.

### 7. Fit the lifecycle and plan the contribution to release speed

- State how the lifecycle shapes the plan [TAE-1.2.1, TAS-3.2.1]: sequential and V-model projects start automation late and return less; one framework per test level is possible and recommended in the V-model.
- For Agile, define in-sprint automation as part of the exit criteria of each user story (test definitions, automated tests, framework updates, pipeline integration); a less mature team first achieves in-sprint testing with automation one sprint behind [TAS-3.2.2].
- For DevOps, emphasise lower-level automated tests, reduce reliance on real data and services, run automation in the same pipeline that builds the SUT, trigger suites at local, pull request, merge and deploy points, and focus manual effort on exploratory testing and end-user feedback [TAS-3.2.3].
- Describe how automation shortens time to market [TAS-4.1.1]: quality gates built on automated tests, parallel execution, shift left, fast regression.
- Where release readiness matters, plan automated operational scenarios [TAS-4.1.3]: end-to-end scenarios, failover, backup and restore, performance efficiency, security scans, and monitoring that reuses test scripts in production.

### 8. Plan deployment, environments and risks

- Write the deployment strategy [TAS-4.2.1]: which test environments (script parameters such as the address and credentials so the same script runs everywhere), tool licence availability in each environment, access to the SUT, script storage in a repository under configuration management, and test data provisioning (preloaded or created by setup scripts).
- Describe the components in the test environment and the infrastructure dependencies [TAS-4.3.1, TAS-4.3.2]: SUT, platform, test cases and suites, tools, framework, host machines, network, software dependencies. Keep it simple, since an overloaded environment costs more to repair than it returns.
- State data and interface requirements [TAS-4.3.3]: API, database and contract interfaces, and the data each test depends on. State which environments run which test types [TAE-2.1.2].
- Build the risk register [TAS-4.2.2]: excessive abstraction, oversized data tables, missing libraries in some environments, staffing, unplanned upkeep after SUT changes, late introduction, objects the tool cannot recognise, obsolete tests, migration and production deployment, and automation that is itself untested.
- Add mitigations [TAS-4.2.3]: configuration management and documentation for the automation, a deployment procedure under version control, planned time for the whole suite to run, fixtures for preconditions, and testing a new automation version before it goes live. Separate first-time deployment from maintenance deployment.

### 9. Define metrics, reporting, transition and improvement

- Choose metrics and classify them [TAS-5.2.1]: pass-fail ratio, ratio of failures to defects, execution time (including build time), number of automated tests, functional coverage of automation, code coverage of component tests. Collection should be automated and cheap; a count of tests alone says nothing about coverage.
- Tailor reports to the audience and use the data to decide [TAS-5.4.1]: trends, root causes, upkeep versus new capability, more shift left or right, defect clusters, advice to developers.
- For a move from manual testing, aim first at regression testing and compare equivalent functionality before retiring manual tests [TAS-6.1.1]. For a move to continuous testing, adapt suites, drivers, infrastructure and release notes for known defects, and extend the pipeline to run tests after deployment [TAS-6.1.2].
- Schedule an evaluation of automation assets [TAS-6.2.1]: hours spent building, hours spent fixing, time saved against manual testing; maintenance time above manual time is a warning sign; check functional coverage with a traceability matrix.

### 10. Assemble the roadmap and check it

- Turn the decisions into an incremental roadmap: a minimum viable first increment, then growth by iteration, with owners, entry criteria and review points [TAS-5.3.2].
- Write a short proposal for decision makers: gaps, costs, benefits, business value [TAS-5.3.2].
- Run the quality checks below, then produce the output.

## Output format

One markdown document per product or SUT. Keep sections 9 and 10 short; write "None" if empty.

```markdown
# Test automation strategy — <SUT or product>

## Summary
- Recommendation: <automate / automate in part / do not automate yet>, with the single strongest reason
- Objectives: <measurable objectives>
- ROI: <turning point in runs or sprints> against <planned duration>; range <low–high>
- Scope: <levels, test types, first increment>; target distribution: <shape>
- Biggest risks: <top 3>
- Status: draft; figures marked "assumed" need confirmation

## 1. Context and objectives
<purpose, scope, stakeholders, objectives with measures, lifecycle model>

## 2. Analysis of the SUT, organisation and success factors
<testability findings; organisation and project findings; success factor table present / partial / missing>

## 3. Investment and ROI
<criteria findings; inputs table (given / estimated / assumed); savings, investment, ROI by run; turning point; sensitivity>

## 4. Target distribution
<current and target shape; improvement route; backlog>

## 5. Candidate tests
| Test or group | Suitability answers | Priority | Decision (automate / manual / later) | Reason |
|---|---|---|---|---|

## 6. Solution, tools and resources
<ownership option, licensing, cost factors, roles and skills, tool comparison table, pilot plan>

## 7. Lifecycle fit and release contribution
<per lifecycle model; time-to-market levers; operational scenarios>

## 8. Deployment, environments and risks
| Risk | Likelihood / impact | Mitigation | Owner |
|---|---|---|---|

## 9. Metrics, reporting and improvement
<metrics with definition and audience; transition plan; evaluation schedule>

## 10. Roadmap
| Increment | Content | Entry criteria | Exit criteria / review |
|---|---|---|---|

## Assumptions & open questions
- **A-1**: <assumption>. Impact: <...>
- **Q-1** (confirms A-1): <question>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] Every objective has a measure; the recommendation follows from the ROI turning point, the planned duration and the success factors.
- [ ] Every ROI input is labelled given, estimated or assumed; the unit is time, and a range is shown next to the single figure.
- [ ] Each candidate test has suitability answers and a decision with a reason; tests that are hard to automate are not on the automation list without a workaround.
- [ ] The target distribution is realistic for the timeline and SUT architecture, and the first increment is small enough to finish and review.
- [ ] Ownership, licensing, cost factors, roles and skills are covered, and the tool comparison lists requirements before tools.
- [ ] Deployment covers environments, parameters, script storage, data provisioning, first-time and maintenance deployment, and the risk register has mitigations.
- [ ] Metrics have definitions, an audience and a use in decisions; maintenance cost is tracked.
- [ ] Nothing in the document names a specific commercial or open-source product; no figure is presented as fact when it was assumed.
- [ ] After the title line the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Objectives and scope | CT-TAS 1.1.1; CTAL-TAE 1.1.1 | TAS-1.1.1, TAE-1.1.1 |
| 2 SUT, organisation, success factors | CT-TAS 1.1.2, 5.3.1, 5.3.2; CTAL-TAE 2.1.1, 2.2.1 | TAS-1.1.2, TAS-5.3.1, TAS-5.3.2, TAE-2.1.1, TAE-2.2.1 |
| 3 Investment case | CT-TAS 1.1.3, 5.1.1, 6.1.1 | TAS-1.1.3, TAS-5.1.1, TAS-6.1.1 |
| 4 Target distribution | CT-TAS 3.1.1–3.1.3 | TAS-3.1.1, TAS-3.1.2, TAS-3.1.3 |
| 5 Candidate selection | CT-TAS 3.3.1–3.3.3, 4.1.2, 6.1.1 | TAS-3.3.1, TAS-3.3.2, TAS-3.3.3, TAS-4.1.2, TAS-6.1.1 |
| 6 Solution, tools, resources | CT-TAS 2.1.1–2.1.3, 2.2.1; CTAL-TAE 1.2.2, 2.2.2 | TAS-2.1.1, TAS-2.1.2, TAS-2.1.3, TAS-2.2.1, TAE-1.2.2, TAE-2.2.2 |
| 7 Lifecycle and release | CT-TAS 3.2.1–3.2.3, 4.1.1, 4.1.3; CTAL-TAE 1.2.1 | TAS-3.2.1, TAS-3.2.2, TAS-3.2.3, TAS-4.1.1, TAS-4.1.3, TAE-1.2.1 |
| 8 Deployment, environments, risks | CT-TAS 4.2.1–4.2.3, 4.3.1–4.3.3; CTAL-TAE 2.1.2 | TAS-4.2.1, TAS-4.2.2, TAS-4.2.3, TAS-4.3.1, TAS-4.3.2, TAS-4.3.3, TAE-2.1.2 |
| 9 Metrics, transition, improvement | CT-TAS 5.2.1, 5.4.1, 6.1.1, 6.1.2, 6.2.1 | TAS-5.2.1, TAS-5.4.1, TAS-6.1.1, TAS-6.1.2, TAS-6.2.1 |
| 10 Roadmap | CT-TAS 5.3.2 | TAS-5.3.2 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **test-automation-architecture**: use it next to design the framework, layers and pilot once the strategy is approved.
- **continuous-testing**: use it to place the automated suites and quality gates along a delivery pipeline.
- **risk-based-testing**: supplies the risk levels that prioritise candidate tests in Step 5.
- **regression-testing**: use it to select and prioritise regression tests for a given change.
- **flaky-test-analysis**: use it when existing automated tests fail or give unstable results.

## References

Read a reference only at the step named.

| File | Read when |
|---|---|
| references/roi-and-test-selection.md | Steps 3 and 5: the time-based ROI model with a worked example, sensitivity checks, suitability questions and decision rules. |
| references/distribution-lifecycle-and-deployment.md | Steps 4, 7 and 8: test automation distributions, improvement routes, lifecycle fit, deployment checklist, infrastructure and risk register. |
| references/solution-resources-and-improvement.md | Steps 6 and 9: ownership options, licensing, cost factors, roles, tool comparison table, metrics, transition and evaluation checklists. |
