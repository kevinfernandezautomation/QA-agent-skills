# Pipeline support, reporting and adoption

Read this at Steps 1, 5, 7, 8 and 9 of the workflow. It covers the delivery metrics and the cultural frames used for the baseline, the practices that support the pipeline (single source of truth, traceability, test data, environments, bill of materials), quality reporting, incremental adoption and pitfalls. Citations in square brackets name the learning objective a statement is based on. Content marked "(practice note)" goes beyond the syllabus.

## 1. Delivery and operational metrics [QDO-1.1.3]

| Metric | Group | Meaning | High performers tend to show |
|---|---|---|---|
| Change lead time | Throughput | Time from code commit to successful production deployment | Short |
| Deployment frequency | Throughput | How often changes reach production | High |
| Change fail percentage | Stability | Share of deployments that cause production failures needing a hotfix or rollback | Low |
| Failed deployment recovery time | Stability | Time to recover from a failed deployment | Short |
| Reliability | Operational | Quality characteristics of the software in use: availability, latency, performance efficiency, scalability | Meets agreed objectives |

The four delivery metrics describe the process; reliability describes the software in use. Teams doing well on all four rely on test automation, pipeline automation, collaboration, test-first approaches, a whole-team approach, well-chosen deployment strategies and continuous monitoring. Testing contributes directly to reliability through test-first approaches, non-functional testing, chaos engineering and quality hunting [QDO-1.1.3].

Baseline worksheet (practice note): metric, current value, source, measured or estimated, target, owner. Tests that run long or flicker raise lead time; escaped defects raise change fail percentage; weak monitoring raises recovery time.

## 2. CALMS and the three ways, seen from testing [QDO-1.1.4, QDO-1.1.5]

| Frame | Element | What testing contributes |
|---|---|---|
| CALMS | Culture | Whole-team ownership of quality; testing is not outside the team |
| CALMS | Automation | Automated tests, static analysis, deployment and provisioning as code in the pipeline |
| CALMS | Lean | Testing that does not become a bottleneck; rethink when and how testing happens |
| CALMS | Measurement | Actionable metrics on quality and efficiency |
| CALMS | Sharing | Feedback from automated tests about function and testability; shared lessons |
| Three ways | Flow | Test-first approaches so code progresses smoothly; fewer handovers |
| Three ways | Feedback | Continuous test automation, standardised pre-production environments, monitoring for real usage data |
| Three ways | Continuous learning | Targeted tests for new features, quality events, comprehensive regression testing |

The wall of confusion is the separation of development and operations, with testing typically on the development side. DevOps removes it by integrating the teams; leadership has to prevent a blame culture [QDO-1.1.2]. Some variants of CALMS add recovery.

## 3. Single source of truth for testware [QDO-3.1.1]

Store each type of information in exactly one location.

| System | Holds |
|---|---|
| Information management system | Backlog items (requirements, defect reports, tasks), project and product documentation |
| Version control system | Source code, build and deployment scripts, infrastructure-as-code configuration, pipeline definitions, test cases, automation code, text-form test data |
| Artifact management system | Dependencies, binaries, binary test data |
| Observability system | Traces, logs, metrics |

Benefits: centralisation, consistency, automated workflows across the toolchain, collaboration, auditability.

## 4. Traceability [QDO-3.1.2]

Register the relationships between requirements, user stories, code and testware so that every requirement can be shown to be implemented, tested, delivered, deployed and released. Bi-directional traceability helps maintenance: when a requirement changes you can find what to change, and a code defect can be traced back to a story. Tools that register relationships (configuration management or task management tools) keep traceability matrices current and reduce the risk of manual tracking. The test policy states the need for traceability.

## 5. Test data management automation [QDO-3.1.4]

| Aspect | Content |
|---|---|
| Data design | Analyse and define the data a test objective needs (types, sizes, complexity) |
| Data generation | Create or update data for coverage and variety: valid and invalid data, edge cases, boundary values |
| Data validation | Automate checks of accuracy and compliance with standards and regulations |
| Data organisation | Store in a structured way in version control; available on demand to the pipeline and to manual testers |
| Anonymisation | Mask or anonymise production data before use |
| Refresh and cleanup | Refresh or reset data automatically as part of test automation |

Practices: synthetic data creation (from formatting rules, analysis of production data structure or generative models); cloning for high-volume data in performance and load testing; subsetting a representative portion while keeping references between items; masking personally identifiable data (names, addresses, email, phone, network address, location). Risks: incomplete real-world coverage, resource use for generating, storing and distributing data, and breaches of security and compliance when masking is wrong.

## 6. Test environment management [QDO-3.1.6, QDO-4.2.3, QDO-4.2.9]

- Standardise, control and automate environments to remove variability from inconsistent configurations; results become reliable and reproducible, and less time goes into environment-caused failures.
- Provision and tear down on demand, right-sized so that neither over-provisioning nor under-provisioning occurs; include test data management.
- Infrastructure as code defines infrastructure in version-controlled, machine-readable files; declarative style specifies the desired state, imperative style specifies the steps; idempotency gives the same result when applied repeatedly and prevents drift; environment parity reduces "it works on my machine". Quality of such code is checked by static testing, peer review and configuration validation.
- Containers package an application with its dependencies, give consistent environments for every test level, allow tests to run in parallel without interfering, and can be created on demand and removed after the run. Challenges: stateful applications need extra set-up, and third-party components need dependency management.

## 7. Software bill of materials [QDO-4.2.8]

List per component: identification, version, author or owner, functionality, consistency with other components, dependencies, conflicts with earlier versions, cryptographic hashes, licence conditions. Keep it current via the pipeline and make updating it part of the definition of done. It supports maintainability and vulnerability management; detecting a vulnerability stops the pipeline so that insecure software is not deployed.

## 8. Quality reporting in the pipeline [QDO-3.1.3]

Each stage produces information; some is automatic (build success, test results) and some manual (acceptance testing, exploratory testing, coverage in a test management tool). Report consistently for each pipeline cycle and automate it.

1. Determine the KPIs and metrics to track, for example build stability and success rate, security vulnerabilities, deployment frequency, recovery time after a failed deployment, plus code quality, coverage and performance.
2. Collect data with the chosen metrics.
3. Automate gathering from pipeline stages.
4. Clean and normalise the data.
5. Store it centrally if the tools do not.
6. Visualise on dashboards, with a section for each stage.
7. Enable continuous monitoring for real-time updates.
8. Make the dashboard accessible to developers, testers, product owners, scrum masters and managers.

Benefits: continuous tracking, trend analysis of the pipeline to find bottlenecks, proactive security compliance review, transparency, data-driven retrospectives. Report generators should integrate with pipeline tools, task and test management tools, and production monitoring [QDO-3.1.3].

Statistical analysis over time [QDO-3.1.5]: use it to see trends and residual risk, support decisions, evaluate non-functional results such as load profiles, compare A/B variants, detect inconsistent tests and slow test steps. Metrics that build confidence: requirements coverage, code coverage, defect density, mean time between failures. Predictive analytics can forecast results and trigger process improvement or new resource allocation.

## 9. Incremental implementation of the pipeline [QDO-2.2.6]

| Increment | Content | Done when (practice note) |
|---|---|---|
| 1 Model the value stream and create a walking skeleton | Map commit to release, implement the steps without detail; pipeline code stored with the application | A commit travels through every stage |
| 2 Automate build and deployment | Build on every check-in, deploy to a test environment, run tests; provisioning of environment and data reproducible through infrastructure as code, virtualisation, containers | A fresh environment is created and removed by the pipeline |
| 3 Automate the commit stage | Static analysis, unit tests, selected component, integration and system tests, vulnerability and dependency scanning, thresholds | Feedback to the committer within the agreed time |
| 4 Automate the acceptance stage | Few tests of every type, then grow; parallel runs | Each type has at least one enforced test |
| 5 Automate the release | Understand the release decision and collect its evidence; feature management; follow the release strategy; support fast rollback; keep an audit trail | Release needs no manual copying |
| 6 Evolve | Measure pipeline efficiency (for example lead time of each activity); apply lean thinking | Measures reviewed every iteration |

Branching [QDO-4.2.5]: trunk-based development pushes tested changes to the main line directly and needs a mature team with strong automation; feature branches are short-lived (days, aiming for hours) and merged by pull request. Testware lives in version control, so the strategy applies to it too.

Tool groups [QDO-4.1.1, QDO-4.1.2]: version control, pipeline, configuration management, monitoring and logging, testing, security and compliance, collaboration and planning. Testing tools group by phase: static analysis, unit, dependency scanning, integration and API tests during coding; functional and UI, performance, security and test data tools nearer deployment; environment provisioning and configuration management for consistency.

## 10. Benefits and pitfalls checklist [QDO-1.1.6]

Benefits to look for: quality assessed at every phase, early and frequent feedback, on-time delivery at lower cost, faster response to change, faster recovery, shorter time to market, quicker scaling through infrastructure as code, better collaboration, less stress from frequent small releases, fewer vendor issues, better return on test automation.

Pitfalls to look for: lacking management support; removing or replacing operations instead of transforming it; replacing Agile instead of extending it; believing in one way to do DevOps; DevOps as a job title; a DevOps team with no change elsewhere; cutting people because of automation; tools without cultural change; a pipeline with little test automation; only automated testing where manual testing would help.
