# Non-functional tests and automation for financial systems

Read at Steps 6 and 8 of the workflow. Citations: [FT-5.2] performance risks at peak periods, [FT-5.3] load and stress testing, [FT-5.4] security and availability, [FT-5.5] generative AI, [FT-6.1] role of automation, [FT-6.2] automation strategies, [FT-6.3] regulated environments, [FT-6.4] automation challenges by component type. Statements marked "(practice note)" go beyond the syllabus.

## 1. Peak periods and performance risks

Performance risk in financial systems concentrates in peak periods [FT-5.2]. Practice note: collect the peaks from business and operations data, and for each peak name the processes, the volumes and the consequence of slowness or failure.

| Peak type | Examples | At risk |
|---|---|---|
| Calendar | Period end, pay day, tax and reporting deadlines, holidays | Batch windows, statements, bulk payments, reports |
| Market or event driven | Market open and close, rate changes, news, sales campaigns | Order handling, pricing, quote engines, onboarding |
| Customer behaviour | Morning and evening usage, sign-in waves, mass notifications | Authentication, balance enquiries, session handling |
| Operational | Catch-up after an outage, migration cut-over, reprocessing | Queue backlogs, replays, reconciliation jobs |

Typical failures: slow responses, timeouts leading to retries and duplicates, queue backlogs, locked records, batch overrun into the online day, incorrect results under concurrency (practice note).

## 2. Load testing and stress testing

Apply load testing and stress testing in the finance context [FT-5.3]. Practice note on a procedure:

1. **Workload model**: transaction mix, arrival pattern, concurrency and data volume derived from the peak analysis; include background batches that run in the same period.
2. **Targets**: response time, throughput, error rate and resource limits agreed with stakeholders, with the business reason (for example a payment completes within the time the scheme allows).
3. **Load test**: run the expected peak, then a margin above it, for a steady period; check targets and also correctness of results (balances, duplicates, lost messages).
4. **Stress test**: increase load beyond the expected maximum until degradation or failure; observe how the system degrades (graceful rejection, queueing, data corruption) and whether it recovers by itself when the load drops.
5. **Soak or endurance**: sustained load over a long period to find leaks and drift; include period-end processing.
6. **Failure under load**: stop or slow a dependency, a node or a connection during load; check consistency and recovery.
7. **Correctness under concurrency**: parallel operations on the same account or limit; no lost updates, no overspending beyond limits.
8. **Data and environment**: production-like data volumes and configuration; state the differences from production and their effect on the results.
9. **Result**: pass or fail per target, bottleneck analysis, capacity statement with stated assumptions.

Use performance-testing for the detailed design and tools.

## 3. Security and availability

Security assurance and availability needs are an explicit area of financial testing [FT-5.4]. Practice note on focus areas:

| Area | Test ideas |
|---|---|
| Authentication | Strength rules, lockout, multi-factor flows, session expiry, recovery processes |
| Authorisation | Role and limit enforcement, access to other customers' data, privilege escalation, approval bypass |
| Data protection | Sensitive data masked on screens, reports, exports and errors; encrypted at rest and in transit; not present in logs |
| Transaction integrity | Tampering with amounts or accounts in requests, replay, race conditions on limits |
| Fraud controls | Rules and models fire on suspicious patterns; no easy path around them |
| Interfaces | Input validation, error handling, rate limits, secure configuration of APIs and third-party connections |
| Auditing | Security-relevant events are logged and the logs cannot be altered unnoticed |
| Availability | Failover, redundancy, backup and restore, recovery time and recovery point, degraded mode behaviour, maintenance windows |

Use security-test-planning for depth. Respect the rules of engagement; never attack systems you are not authorised to test (practice note).

## 4. Automation: benefits and limits

Benefits in finance testing include shorter test cycles, better accuracy, scalability, consistent execution without manual input errors, quick regression after updates to functions such as credit or payments, scheduled runs aligned with deployments, peak-load simulation, execution across environments with aligned configurations, and systematic verification of standards with auditable evidence [FT-6.1]. Automation can also execute in restricted environments through controlled pipelines without giving people manual access, and can build complex end-to-end data such as customers with history, invoices, cards and transaction templates [FT-6.1].

Obstacles specific to the sector include the complexity of workflows (for example scoring, income verification, payment calculations and integration with external registries in one process) and the cost of building and maintaining automation [FT-6.1]. Addressing them calls for planning, training, standard frameworks and tools (including tools that simulate external interfaces), integration into the delivery pipeline and collaboration across test levels, all reflected in the test automation strategy [FT-6.1].

## 5. Strategy by landscape (practice note)

Strategies for legacy and modern financial IT landscapes differ [FT-6.2]:

| Landscape | Typical situation | Approach |
|---|---|---|
| Legacy core | Batch-oriented, few interfaces, screen or file based | Automate at file and message level and with data comparison; keep stable end-to-end regression tests; encapsulate hard-to-reach parts with simulators |
| Modern services | APIs, microservices, event streams | Automate at API and component level in the pipeline; contract tests; fast feedback |
| Hybrid | New front ends over legacy back ends | Test each layer at its own level and keep few end-to-end tests across the boundary |
| Third-party dependencies | External registries, networks, partners | Simulate the interfaces; verify against the real thing in a controlled, less frequent run |

Choose what to automate by risk, stability, repetition and the value of evidence. Keep exploratory and domain-expert checks manual where automation does not pay (practice note).

## 6. Challenges in regulated environments

Challenges named for regulated environments include logging and provability, with business transaction logs and test logs retained for auditors and transaction paths reproducible for investigations, and the reliance on proprietary test tools [FT-6.3]. Practice note on responses:
- Keep automation code, configuration and data under version control and tie every run to a release.
- Control who can change tests, tools and evidence; keep an approval trail.
- Qualify or validate the tools when the regulator expects it.
- Protect data in tests, logs and artefacts; do not store live secrets in scripts.

## 7. Challenges by component type

- **Mobile and frontend**: many devices and operating system versions, frequent updates, changing interface elements, test flakiness, and secure handling of sensitive screens [FT-6.4] (practice note on the detail).
- **Backend**: focus on data integrity, integration and business logic, including API integration complexity, data integrity assurance, and load balancing and scalability defects [FT-6.4].
- **Automated security testing**: mandatory masking of sensitive data, high rates of false positives and false negatives that require periodic manual verification of tool results, and work with encrypted traffic and authentication [FT-6.4].

## 8. Generative AI in financial testing

Generative AI can support and improve financial testing [FT-5.5]. Practice note on safe use:
- Suitable: drafting test ideas, test data descriptions, test scripts, summaries of requirements and defect text.
- Controls: review every AI output for invented rules, rates and regulation claims (use ai-testware-review); keep humans responsible for risk and compliance decisions; do not send confidential, personal or customer data to external AI services; record what was AI-generated for audit.
- Never let an AI output serve as the oracle for a monetary calculation without an independent check.
