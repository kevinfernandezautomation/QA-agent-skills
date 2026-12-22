# Solution, resources, metrics and improvement

Read this at Steps 6 and 9 of the workflow. It covers ownership options, licensing, cost factors, roles, the tool comparison table, metrics, the transition from manual testing, and the evaluation of existing automation. Citations in square brackets name the learning objective a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

## 1. Ownership options [TAS-2.1.1]

| Option | What the organisation keeps | Strength | Weakness |
|---|---|---|---|
| In-house solution on open-source or commercial tools | All costs, resources, risks and governance | No vendor contract needed; knowledge stays inside | Needs engineers who are hired or trained and who can drive the solution |
| Commercial solution that cannot be customised | Shared ownership, depending on the contract | Easy to adopt if a tool was already piloted and meets every requirement; staff work productively after vendor training | Tool defects and feature requests take time and negotiation with the vendor |
| Outsourcing | Little: the supplier owns people, hardware, software and tools | No hiring or hardware purchase; fits short timelines | Contract must define measurable expectations and metrics so progress is visible |

## 2. Licensing models [TAS-2.1.2]

| Model | Effect on cost and use |
|---|---|
| Open source | No licence or maintenance fee; wide community support; usually modifiable and redistributable |
| Per user or machine | Efficient when the number of long-term engineers is known; volume discounts are common |
| Floating | Shared between people at different times; counted by concurrent use, helpful when many engineers use different machines |
| Runtime | Charged only for execution time, typical for cloud providers of operating system, browser and device-farm services |

Licensing also affects deployment: a commercial tool may need its licence server reachable from every environment [TAS-4.2.1].

## 3. Cost factors to include in the budget [TAS-2.1.3]

- Timeline: with a short deadline, hire a few highly skilled engineers; with a long roadmap, plan headcount as the SUT grows.
- Expertise and number of engineers, test hardware, tool licences, training.
- Adaptability and maintenance, support for the required platforms (web, desktop, mobile).
- Pipeline support, test management integration and reporting; the tools or libraries behind them can have fees.
- Number of test environments and agents, which grows with SUT size and release frequency.
- On-demand cloud hardware and runtime licences reduce upkeep, but machines left running can cost more than owned hardware.

## 4. Roles and skills [TAS-2.2.1]

| Role | Needs |
|---|---|
| Test automation engineer | Strong programming and technical architecture knowledge; knowledge of lifecycles, the SUT architecture and its development environment; ability to work with test analysts and stakeholders; takes part in risk assessment to choose the most valuable conditions |
| Domain expert (test lead, architect or business analyst) | Understands the business domain and the test objectives; drives the concept and roadmap |
| Team leadership | Soft skills to train, motivate and build the team |
| Decision maker for approach and tools | A strategic role held by a test architect or test manager with automation knowledge [TAS-1.1.3] |

## 5. Tool comparison table [TAE-2.2.2]

Capture the findings in a table: tools as columns, requirements as rows, and in each cell the tool's property for that requirement plus the requirement's priority. Requirements to consider: language and development environment of the tool; configuration for different environments and for static or dynamic setup values; test data management, possibly integrated with a central repository under version control; the need for different tools for different test types; reporting that fits the project; integration with pipeline, task tracking, test management and reporting tools; scalability, maintainability, modifiability, compatibility and reliability.

Template (practice note):

| Requirement | Priority | Tool A | Tool B | Tool C |
|---|---|---|---|---|
| Supports the SUT technology and interfaces | must | | | |
| Runs in the pipeline | must | | | |
| Reports results to the test management tool | should | | | |
| Fits team skills (language or low-code) | must | | | |
| Total cost over the planned duration | must | | | |

Rules: no single tool may meet every requirement [TAE-2.2.2]; the tool language should match the SUT for technical teams, and low-code or no-code options may suit testers with little programming [TAE-1.2.2]; show the proposal to the right stakeholders for approval [TAE-2.2.2]. Never name products in a generic strategy; use "Tool A" and describe properties.

## 6. Metrics for test automation [TAS-5.2.1]

Collect metrics to judge suitability of the solution, how well it adapts to new test conditions (a changed user flow or way of testing), and maintainability given defects in the automation. Keep the cost of measuring low by automating collection.

| Metric | Meaning and caution |
|---|---|
| Pass-fail ratio | Automated tests that passed divided by those that failed the expected result |
| Ratio of failures to defects | Many tests may fail for one defect; also record the reason (sub-system, whole system, test data, infrastructure) |
| Execution time | Includes the build time of the automation; becomes important as the suite grows |
| Number of automated tests | Shows progress only; says nothing about coverage |
| Functional coverage of automation | Share of functional requirements covered by automated tests |
| Code coverage | Lines exercised by component tests; no absolute adequate percentage, and 100% is rarely reachable; expected to rise with more low-level tests |

Report to the right audience [TAS-5.4.1]: management, operational or technical stakeholders each care about different metrics. Use the data to find trends and root causes, to decide between upkeep and new capability, to widen shift left and shift right, to expand functional coverage, to focus on defect clusters, to advise developers and the lifecycle process, and to change the report itself.

## 7. Transition from manual testing [TAS-6.1.1]

- The easiest first target is regression testing; the regression suite grows until manual capacity is exceeded.
- Expect higher cost while both approaches run. Once automation replaces manual execution, move effort to exploratory testing and to defining more automated tests.
- Watch for functional overlap, shared data, interdependent tests and preconditions (see the workflow, Step 5).
- Automating 100% of the manual tests is not full coverage; time saved should be used to find more tests.
- Demonstrate equivalent functionality so that people trust the automated tests that replace manual ones.

## 8. Transition to continuous testing [TAS-6.1.2]

Continuous testing runs the suites right after each change reaches the test environments. To adapt: change and test the suites for the updated automation version; adapt stubs, drivers and interfaces; assess infrastructure changes; analyse risks against benefits of defects in the new version, and write release notes for known defects. Extend the pipeline so that tests run right after deployment, which needs the tool to reach the SUT, the code repository and the data provisioning scripts. The pipeline design itself belongs to continuous-testing.

## 9. Evaluating existing automation [TAS-6.2.1]

Track hours spent building the automation, hours spent fixing it, and time saved against manual testing; maintenance time greater than the manual time is a warning sign. Checks:

- coverage tools show gaps in component test coverage;
- a requirements traceability matrix shows functions without tests;
- common infrastructure use and configuration management across projects;
- shared development guidelines (see test-automation-architecture);
- preconditions automated and part of every converted test.

For each incremental update ask: should the tools be updated or replaced, can features and performance be optimised, can scripts be decomposed and reused, are reusable components known and used, where does functional overlap remain, which manual tests are next, where can test design and data management improve, are all suites adapted to the latest automation version. If automation makes the pipeline queue, reduce the integrated tests to the most critical (a smoke suite) and run the larger regression suite separately or on demand.
