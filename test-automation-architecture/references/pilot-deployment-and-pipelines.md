# Pilot, deployment risks, pipelines and review checklist

Read this at Steps 6, 8 and 9 of the workflow. It gives a pilot plan, the deployment and technical risks to analyse, the placement of automated tests in pipelines, configuration management of testware, API dependencies, and a review checklist. Citations in square brackets name the learning objective a statement is based on. Content marked "(practice note)" goes beyond the syllabus.

## 1. Pilot plan [TAE-4.1.1]

A pilot is short, but its result can change the direction of the whole project, so define what it must validate.

| Element | Content |
|---|---|
| Scope of validation | The questions the pilot answers (can the tool reach the SUT, is the approach maintainable, does it run in the pipeline) |
| Options evaluated | Programming languages, commercial or open-source tools, test levels to cover, selected test cases, test case development approach |
| Prototypes | More than one initial prototype, to show the pros and cons of each approach |
| Timeline and checks | A time box with regular progress checks to spot and mitigate risks |
| Pipeline integration | Integrate the solution and the code written so far into the pipeline during the pilot; this exposes problems early in the SUT, the TAS or the tool integration, and later the pipeline can change to run tests differently and at different times |
| Non-technical aspects | Team knowledge and experience, team structure, licensing and organisational rules, planned test types and levels |
| Evaluation | Engineers and test managers assess success or failure and decide |

Success criteria (practice note): define 3–5 measurable criteria before starting, for example "a representative end-to-end test runs unattended in the pipeline", "one SUT change is absorbed by editing one place", "run time of the pilot suite is within the target". Record the result of each criterion and the decision.

## 2. Deployment risks found in a pilot [TAE-4.2.1]

| Risk | What to check or prepare |
|---|---|
| Firewall openings | Which ports and routes the automation needs between test machines, the SUT, databases and tool services |
| Resource use | CPU and memory on test machines and agents; peak load when suites run in parallel |
| Network connection and reliability | Stable links between runner, SUT and any device |
| Real devices (for example in mobile automation) | Powered on, enough battery for the whole test, connected to a network, able to reach the SUT |

These are not strictly test automation matters, but the engineers must make sure the conditions hold so that quality gates built on the tests are reliable.

## 3. Technical deployment risks [TAE-4.2.1]

Four areas to design for: packaging, logging, test structuring and updating.

**Packaging.** Version control of test automation matters as much as for the SUT. Testware may be uploaded to a repository, on premises or in the cloud, to share across the organisation.

**Logging.** Test logs give most of the information about results. Define the levels and what goes in each:

| Level | Use |
|---|---|
| Fatal | Error events that may abort the test execution |
| Error | A condition or interaction failed, so the test case fails |
| Warn | Unexpected condition or action that does not break the test flow |
| Info | Basic information about the test case and what happens |
| Debug | Execution detail not needed in basic logs, useful when investigating a failure |
| Trace | Like debug with still more information |

**Test structuring.** The test harness and the test fixtures in it matter most. Fixtures give control over the test environment and data; define preconditions and postconditions, group tests into suites in suitable ways, and use fixtures to make tests repeatable and atomic.

**Updating.** Automatic updates of harnesses (such as agents) and version changes on devices are among the commonest technical risks. Mitigate them with adequate power supplies, proper network connections and device configuration plans.

## 4. Placing automated tests in pipelines [TAE-5.1.1]

Automated tests can run unattended, which makes them natural pipeline citizens.

| Test level | Usual pipeline placement | Role |
|---|---|---|
| Configuration tests of the TAF/TAS | During the build of the automation project; a kind of component test | Check that the paths to files used by scripts are correct and the files exist |
| Component | Build step of the pipeline | Quality gate; crucial in continuous integration |
| Component integration | Continuous integration, together with component tests, if they test low-level components or the SUT | Run with the component tests |
| System integration | Continuous delivery pipeline | Quality gates that check separately developed components work together |
| System | Continuous deployment pipeline | Last quality gate of the delivered SUT |

Many pipelines separate a build phase from a deployment phase; component and component integration tests belong to the first (build and test) phase, and the components are deployed when it succeeds.

For system integration, system and acceptance tests there are two ways to integrate them:

| Option | Benefit | Drawback |
|---|---|---|
| Run as part of the deployment phase after components are deployed | Results can fail the deployment and trigger rollback | A rerun of the tests needs a redeployment |
| Run in a separate pipeline triggered by a successful deployment | Different suites and automation code can run per deployment | The tests are not a gate; rollback needs another, often manual, action; use a few simple automated deployment checks that confirm the SUT is deployed without verifying functions broadly |

Other uses of pipelines: running different suites periodically (for example a nightly regression for long suites, so the quality picture is ready in the morning) and running non-functional tests, such as performance efficiency, either within a deployment pipeline or separately on a schedule.

Placement worksheet (practice note): one row per suite with level, trigger (commit, pull request, merge, deploy, schedule), environment, target duration, gate (yes or no), and who acts on a failure.

## 5. Configuration management of testware [TAE-5.1.2]

Automation runs on several environments and SUT versions, so manage these items:

| Item | Guidance |
|---|---|
| Test environment configuration | Addresses and credentials per environment; usually stored with the testware, or in the common core library or a shared repository when several projects or TAFs use it |
| Test data | May depend on the environment, release and feature set; usually stored with smaller TAFs, test data management systems are an alternative |
| Test suites and cases | Group by purpose (smoke, regression) and run in separate test levels, pipelines and environments |

Two ways to match tests to a SUT release: a feature toggle configuration per release or environment that selects the suites to run; or releasing the testware with the SUT under the same version using tags or branches, so each SUT version has the exact matching tests.

## 6. API automation dependencies [TAE-5.1.3]

- Understand the API connections: which business logic can be tested automatically and how the APIs relate.
- Use the API documentation as the baseline: parameters, headers and the request and response types.
- With shift left, divide integrated API testing between developers and automation engineers across levels.
- Contract testing is a type of integration testing that checks that services communicate and that shared data follows an agreed set of rules. It goes beyond schema validation, because both parties agree on allowed interactions and the contract can evolve. The interactions are captured in a contract that both sides are verified against. Defects from underlying services appear earlier and are easier to trace. In the consumer-driven approach the consumer states what it expects from the provider; in the provider-driven approach the provider publishes the contract describing how its services work.

## 7. Review checklist for an existing architecture (practice note)

Report each failed item as a finding with severity (critical = blocks reliable use, major = costly upkeep or risk, minor = style).

1. All four gTAA interfaces and four capabilities are accounted for.
2. Layers: few, purposeful, dependency rule respected, no SUT knowledge in the core.
3. One approach per level with a stated reason; no recorded scripts in the long-term suite.
4. Locators, addresses and credentials in one place each, never in scripts.
5. Patterns are present where repetition exists and absent where they only add indirection.
6. Logging levels defined; failures leave enough evidence (steps, timing, screenshots or responses).
7. Fixtures create preconditions; tests are atomic and repeatable and can run in any order.
8. Static analysis and formatting run in the build; branching rules exist.
9. Every test level has a pipeline placement and a gate decision; nightly or periodic suites are defined.
10. Environment configuration, data and suite selection are under version control and tied to SUT versions.
11. API dependencies and documentation are known; contract tests exist where services interact.
12. The pilot (or the latest change) was evaluated against defined criteria.
