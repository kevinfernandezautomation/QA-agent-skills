# Automated and manual balance, shift-left and shift-right practices

Read this at Steps 4 and 6 of the workflow. It gives a worksheet for deciding what to automate in a pipeline, notes on API and contract testing, the manual approaches that complement automation, and the shift-left and shift-right practices with safeguards. Citations in square brackets name the learning objective a statement is based on. Content marked "(practice note)" goes beyond the syllabus.

## 1. Test objectives and automation across lifecycle models [QDO-2.1.2, QDO-3.2.3]

| Model | Testing | Automation |
|---|---|---|
| Sequential | Separate test levels done by specialised test teams | Possible to succeed without automated execution; beyond unit tests it comes late |
| Agile | The team tests to confirm each story is done and its acceptance criteria are met; deferring test tasks to the end of the iteration causes inefficiency and risk | Strong at unit, component and component integration level; often focused on regression |
| DevOps | Testing is part of development; each work product is finished and delivered independently (flow) | Applied to all test levels and types; fast feedback through pre-merge tests, testing in production and monitoring |

Objectives of testing are similar everywhere (information about quality, confidence); in Agile and DevOps early and continuous feedback is added. Manual testing remains needed for aspects that are hard to assess automatically, such as usability, and for stakeholders who want to see results themselves [QDO-2.1.2].

## 2. Automation decision worksheet (practice note)

Fill one row per test level or type. The hands-on goal of the syllabus is a decision on what to automate, where automation is essential, useful or optional, and what not to automate and why [QDO-3.2.3].

| Test level or type | Essential / useful / optional | Where in the pipeline | Manual counterpart | Reason |
|---|---|---|---|---|
| Component | Essential | Commit stage | None | Fast feedback for the author |
| Component integration | Essential | Commit or acceptance stage | None | Interfaces change often |
| Contract | Essential where services interact | Commit stage or its own stage | None | Isolated, fast, finds breaking changes early |
| API | Essential | Acceptance stage | Exploratory probing | Early, stable, cheap |
| End-to-end flows | Useful, few and stable | After deployment | Exploratory sessions | Costly and slow; keep to key flows |
| Usability, look and feel | Optional or not automated | Not in pipeline | Manual, user feedback | Needs human judgement |
| Performance, security | Useful | Overnight or dedicated stage | Specialist reviews | Scheduled, trend over time |

Judge each row by: how often it runs, its duration, its reliability, who needs the information and when (practice note).

## 3. API and contract testing [QDO-3.2.2]

API testing checks the interfaces between systems and their exchange of data for consistency, correctness, timeliness and security.

| Aspect | Meaning |
|---|---|
| Functional | Expected behaviour for all inputs, correct outputs |
| Reliability | Works as expected in different scenarios |
| Performance | Response time, throughput, scalability |
| Security | Authentication, authorisation, data protection |

Benefits: quicker than UI testing, easy pipeline integration, early testing. Challenges: thorough coverage for complex APIs, keeping tests current with changing contracts, dependencies on external services.

Contract testing checks each application in isolation against a shared, documented contract: structure, format and expectations of request and response payloads, headers, status codes and data types; it does not test the business logic behind the API. Steps: define the contract; write tests from the consumer's expectations and run the same contract against the provider; run in the pipeline; version and store contracts in version control. Trade-offs: contract tests supplement other API tests, contract changes need coordination between teams, tooling and shared standards cost effort.

## 4. Manual approaches in a pipeline [QDO-3.3.1–3.3.4]

| Approach | What it is | How it joins the pipeline | Cautions |
|---|---|---|---|
| Static testing of stories and code | Refinement sessions with business, development, testing and operations; reviews in pull requests | Before and at merge | Needs time boxes |
| Exploratory testing | Tests designed, run and evaluated at once while learning; the human counterpart of automation | Charters in the backlog, written at refinement or after unexpected automated results; sessions triggered by the pipeline; tools may record evidence; results registered for gates and reports | More than "no scripts": it is rigorous investigation |
| Crowd testing | A virtual group, often external, with real devices and users, testing at once, often with charters | After a canary release, in A/B tests, for real device coverage | Confidentiality, application knowledge, reward effects; more preparation and review of reports |
| Quality hunting events | Competing small teams giving the most valuable view of the quality level in a limited time | A manual step on the overall business process | Different from bug hunting, which rewards counts of defects; findings handled by the defect process |

Tools may support exploratory test creation during exploration, execution, recording of results and evidence. Exploratory sessions can run in a temporary environment created by the pipeline, in staging or in production, controlled by toggles. Infrastructure as code can be used to explore effects of infrastructure versions [QDO-3.3.2].

## 5. Shift-left practices [QDO-2.1.1, QDO-2.2.1]

- Right-first-time mindset: preventive quality activities (collaborative story writing, pair programming) together with detective ones (static and dynamic testing).
- Test-first approach with examples agreed by the team in continuous discovery; scenarios help developers understand and test the solution.
- Definition of ready and definition of done as shared checklists.
- Early static testing and fast automated tests at the lowest useful level.
- Hypothesis-driven development: state the expected effect and the measurement that will give confidence to proceed.

## 6. Shift-right practices [QDO-2.1.3, QDO-2.2.4, QDO-2.2.5, QDO-4.2.6, QDO-4.2.7]

| Practice | What it gives | Safeguards (practice note) |
|---|---|---|
| Testing in production before release | Real-world conditions with users unaffected (dark launch, hidden toggle) | Identify test traffic; isolate test data; limit blast radius |
| Canary and phased release | Early field feedback from a small group | Defined abort criteria and rollback |
| A/B testing | Statistical comparison of variants | Pre-agreed measures; minimum sample; privacy rules |
| Chaos engineering | Confidence in resilience by injecting failures and observing | Needs a fast, reliable pipeline and rollback; start in a safe scope; announce experiments |
| Telemetry and observability | Logs, traces and metrics give a coherent view of software state; production, user and endpoint telemetry | Agree indicators and alerts; protect personal data in logs |
| Continuous monitoring | Check quality against objectives and trigger action | Alerts routed to an owner; thresholds reviewed |
| Machine-learning analysis of monitoring data | Easier detection of anomalies | Treat findings as hints to verify |

Monitoring can also be used in test environments, and team telemetry can measure the maturity of the team [QDO-4.2.7].
