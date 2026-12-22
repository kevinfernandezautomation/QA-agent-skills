---
name: performance-testing
description: Plans, designs and evaluates performance tests the ISTQB way. Derives measurable performance objectives and acceptance criteria from stakeholders, assesses performance risks by architecture, builds operational profiles and load profiles with throughput and concurrency checks, selects the test types (load, stress, scalability, spike, endurance, concurrency, capacity), defines metrics and their sources, specifies scripts, data and environment, then analyses results and reports them with recommendations. Use when asked to "write a performance test plan", "design a load test", "how many users can the system handle", "define response time requirements", "build a load profile", "model the workload", "which performance metrics should we collect", "analyse these load test results" or "report the stress test outcome". Does not cover functional correctness or security testing.
metadata:
  title: "Performance Testing"
  activity: "Non-functional testing"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CT-PT v1.0 (2018)"
  glossary: "ISTQB Glossary terminology"
  summary: "Turns performance goals into measurable objectives, realistic load profiles, designed tests and a clear results report."
---
# Performance Testing

Turn a performance concern ("is it fast enough, and for how many users?") into a plan that can be executed and judged: measurable objectives, a workload modelled from real usage, tests of the right type, defined metrics, and an analysis that compares results with the objectives and ends in recommendations. Performance efficiency covers time behavior, resource utilization and capacity [CT-PT 1.1]; the tests must be reproducible, understandable to stakeholders and affordable.

Citations in square brackets name the learning objective (for example `[PTFL-4.2.4]`) or the CT-PT section a statement is based on. Statements marked "(practice note)" are practical guidance added beyond the syllabus.

## When to use

- A user asks for a performance, load, stress, spike, endurance, scalability, concurrency or capacity test, or a performance test plan.
- Performance requirements are missing, vague or not measurable and must be turned into objectives and acceptance criteria.
- A workload must be modelled: operational profiles, load profiles, number of virtual users, think time, throughput.
- Performance test results, monitoring data or a test tool report must be analysed and reported.
- Performance risks of an architecture or a lifecycle phase must be analysed, including early static checks of requirements, schemas and design.

## When not to use

- The main need is a risk analysis across all quality characteristics → **risk-based-testing**; use its output here as input for the performance risks.
- The main need is the overall test plan, estimate or schedule → **test-planning**; this skill supplies the performance part of it.
- Device-side behaviour of a mobile app (battery, memory, interrupts, on-device response time) → **mobile-app-testing**; use this skill for the backend and the whole system.
- A slow or failing run must be written up as a defect → **defect-reporting**.
- Running load in a continuous delivery pipeline is the question → **continuous-testing**; this skill defines what such tests should measure.
- Security testing such as denial-of-service attacks → **security-test-planning**.

## Inputs

Required: a description of the **system under test (SUT)** and what it is for. Everything else improves the result; when it is missing, record an assumption and continue (practice note).

| Input | Used in | If missing — record an assumption and continue |
|---|---|---|
| Architecture and deployment (tiers, servers, interfaces, cloud, devices) | Steps 1, 6 | Infer from the description; list the architecture categories assumed |
| Stakeholders and their expectations (users, business, operations, designers) | Step 2 | Assume user, business and operations viewpoints and ask for confirmation |
| Performance requirements, service level agreements (SLAs), acceptance criteria | Steps 2, 5 | Propose thresholds, tag each "PROPOSED" and raise an open question; never treat a proposal as an agreed requirement |
| Usage data: logs, analytics, forecasts, similar systems, peak periods | Steps 3, 4 | Estimate from the stakeholder description, tag "ESTIMATED", and plan to refine after the first run |
| Test environment versus production (size, data volume, network) | Steps 6, 9 | Assume a scaled-down environment and state how results will be projected |
| Test data (accounts, input data, database size and structure) | Step 6 | Specify the data needed; flag masking or anonymising as a representativeness risk |
| Tools available for load generation, monitoring and log analysis | Steps 6–8 | Use tool-neutral wording ("a load generation tool") |
| Existing results, baselines or monitoring data | Step 9 | Design mode only; define the baseline run |

Mode: if results or measurements are supplied, work in **analysis mode** (Steps 5, 9, 10, plus what is needed to interpret them). Otherwise work in **design mode** (Steps 1–8, and an analysis template for Step 9). If you can execute tests with a load generation tool, run Steps 7–8 and report only measured values; if you cannot, specify the tests and the run sheet and say that nothing was executed. Never invent measurements.

## Workflow

### 1. Scope the system, its architecture and its performance risks

- Name the SUT, its architecture categories (single computer, multi-tier, distributed, virtualised, cloud-based, client-server, mobile, embedded real-time, mainframe) and the quality characteristics at stake: time behavior, resource utilization, capacity. One system may combine several categories, and then all their risks apply [PTFL-3.2.1; CT-PT 1.1].
- Analyse the performance risks: identify risks to time behavior, resource utilization and capacity, assess likelihood and impact against defined criteria, choose mitigations, and plan to repeat the analysis as the project proceeds. Include business and technical stakeholders [PTFL-3.3.1].
- State which performance activities belong to which phase of the lifecycle model in use (sequential, iterative and incremental, or supplier and acquirer) [PTFL-3.4.1]. Add static testing early: reviews of requirements, schemas and queries, architecture and critical code, because many performance defects originate in design [CT-PT 1.3.1].
- List the failure modes that matter (slow at all loads, slow at moderate to heavy load, degrading over time, poor error handling at over-limit load) with their typical causes [PTFL-1.5.1]. See references/performance-test-types-and-risks.md.

### 2. Derive objectives, acceptance criteria and test types

- Collect expectations per stakeholder type. Separate user-based objectives (end-user satisfaction, business goals) from technical objectives (scaling behaviour, the conditions under which performance degrades) [PTFL-4.1.1].
- For each objective answer the three questions: which transactions run and what response time is expected; which system metrics are captured and which values are expected; what improvement is expected compared with earlier cycles [CT-PT 4.1.1].
- Make every objective measurable: metric, load condition, threshold, and the source of the threshold (requirement, SLA, baseline or stakeholder agreement). Response time is mainly a user concern, throughput a business concern and resource utilization a system concern [CT-PT 4.1.2]. Evaluation against opinion alone is a project risk [CT-PT 2.1.1].
- Choose the test types that answer the objectives [PTFL-1.2.1]: load, stress, scalability, spike, endurance, concurrency, capacity. Record why each is needed. Where the expected result is unknown, state a proposed threshold and its status (functional tests usually have clearer oracles than performance tests [CT-PT 2.4]).

### 3. Identify operational profiles

- Follow the three steps: identify the data to gather, gather it from several sources, evaluate it into operational profiles [PTFL-4.2.3].
- Data to identify: user types and roles, the generic tasks each performs (at business process or user story level), and the estimated number of users per role and task per time period.
- Sources: stakeholder interviews or workshops, functional specifications, user stories and use cases, usage data and logs from similar or predecessor systems, observation of users doing set tasks.
- Work top-down: start with broad profiles and split them only as far as the objectives require. Single out profiles that are frequent, involve critical or frequent exchanges between components, or move large data volumes. Review the profiles with the principal stakeholders.
- For batch systems model the processing types and the completion window; for systems of systems model the inputs from supplier systems (buffers, queues, interface specifications).

### 4. Build load profiles and check throughput and concurrency

- A load profile specifies how many instances (virtual users, for user-driven systems) execute which operational profiles over what period. It needs: the objective, the operational profiles, known throughput and concurrency constraints, and the quantity and time distribution of the executions [PTFL-4.2.4].
- Choose the shape per objective: ramp-up, ramp-down, steps, a distribution that mimics daily or seasonal cycles, a constant background load plus a stress profile on top. See references/profiles-and-load-modelling.md for shapes and a worked example.
- Define transactions: the unit of logical work whose response time is measured, with think time for realism, nested where both the steps and the whole process need timing [PTFL-4.2.2].
- Check throughput and concurrency together. System throughput (transactions of a type per unit of time) defines the load; the number of virtual users alone does not. Throughput = virtual users ÷ (processing time + think time), so it falls when processing time rises. Decide whether the system is closed (fixed population) or open (arrivals continue while others wait) [PTFL-4.2.5].

### 5. Define metrics, aggregation and sources

- Select the metrics that support the objectives, not as many as possible: each metric needs consistent collection and reporting, and over-measuring disturbs the SUT and complicates analysis. Goal-Question-Metric helps to align them, but health metrics may not map to a goal [CT-PT 2.1.3; PTFL-2.1.1].
- Qualify each metric with its conditions (time of day, concurrent users, data volume). Draw on technical, business and operational categories [CT-PT 2.1.2]. See references/metrics-analysis-and-reporting.md.
- Define aggregation up front: percentiles, minimum, maximum and average, per transaction and per interval, so stakeholders see the overall picture and trends [PTFL-2.2.1].
- Name the source for each metric: the load generation tool, monitoring tools, server and database logs. Keep the measurement overhead (probe effect) low, and time-synchronise all sources [PTFL-2.3.1; CT-PT 2.3].

### 6. Plan the environment, data, tools and load generation

- Pick the load generation approach: via the user interface (few users, most representative), crowds (hard to reproduce), the application programming interface, or captured communication protocols (many users, repeatable). State the protocol layer targeted, because it decides what is measured [PTFL-1.4.1, PTFL-4.2.1].
- Describe the test environment, how close it is to production, and how results will be projected to production. Performance is non-linear in the environment, so the further it deviates, the riskier the projection. Data size and structure, hardware and software configuration, and network configuration matter most [PTFL-4.2.8].
- Specify test data: accounts, input data, database size and structure; the creation, backup and restore steps; masking caveats. Stub unavailable third-party components (service virtualisation) to isolate the SUT [CT-PT 4.1.2, 4.2.8].
- Record limitations as risks: external interfaces that cannot be simulated, insufficient load generation capacity, no monitoring access, scaled-down environment [PTFL-4.1.2].
- Assemble the performance test plan from Steps 1–6 using the output format below, cross-referenced from the master test plan, and keep it updated [PTFL-4.1.2].

### 7. Design the tests and specify the scripts

- Design performance test cases modularly so that they can be combined into larger tests, and order them into procedures that reflect real user steps [PTFL-3.1.1]. For each test case name the test type, load profile, duration, metrics, and pass or fail criteria.
- Specify each script with: an initialisation section, a main section that may repeat, a clean-up section; timers around meaningful units of work; think time that reproduces the target throughput; result verification beyond the default status check; error handling that releases resources; synchronisation points where actions must coincide [PTFL-4.2.6].
- Specify the data handling: parameterised data so that virtual users do not share one account and data set (otherwise caching or locking distorts results), and replacement of recorded session identifiers by values extracted from responses ("correlation") [PTFL-4.2.7].
- If you can build scripts, verify them with one user, then with a small load, against the whole range of input data, because a script is software [PTFL-4.2.7]. Combine scripts into scenarios that implement the load profiles.

### 8. Prepare and run (or specify) execution

- Preparation: set up the SUT and environment, the load generators and the monitoring tools, confirm the data state, and check that logging captures what the analysis needs; reset or restore data between runs [PTFL-4.2.8].
- Execution: drive the load per the profile, monitor all parts of the environment, and keep all results. Aim for a steady state; ramp up in increments so the effect of rising load is visible; confirm that load and response are stable before taking measurements. Averages mislead during transient states such as spikes [PTFL-4.3.1].
- Define in advance how failures are handled and when a run is stopped or adjusted (for example a failed login must still release the user's resources). Cross-check protocol-level results by running similar user-interface-level scripts or manual steps alongside; the difference should be client-side time only [CT-PT 4.3].
- If you cannot execute: write a run sheet (order of runs, start and stop conditions, what to monitor, what to save) and state that no measurements exist.

### 9. Analyse the results

- Check the status of the simulated users first: all of them should have completed their tasks, because interruptions skew every other metric [PTFL-4.4.1].
- Then examine, in order: transaction response times (minimum, maximum, average, a high percentile such as the 90th), transactions per second, transaction failures, hits per second, network throughput, response codes. Do not rely on the average alone; require a percentile rather than 100% compliance with the threshold [PTFL-2.4.1, PTFL-4.4.1].
- Compare with the objectives, the baseline, earlier runs and the requirements; look at trends; find where degradation starts by correlating metrics (for example the throughput reached when CPU utilization hit 90%). Good-looking resource figures can hide transactions that are far too slow [CT-PT 2.4, 4.4].
- Verify the plausibility of the data (user status, steady-state window, unexplained errors, monitoring gaps) before concluding, and identify root causes of degradation or failure so that confirmation tests can follow.
- Judge each objective as met, not met or not measurable, with the evidence; keep these verdicts separate from opinions on why.

### 10. Report and communicate

- Consolidate the analysis against the plan's objectives. Give recommendations that fit the stakeholders: release criteria, required improvements (hardware, software, database calls, network), further analysis, additional monitoring [PTFL-4.4.1].
- Include: executive summary, test results (baseline, concurrent user goal, measured throughput, error rate, response times), a diagram of the components that affected the objectives, detailed tables and charts, per-run test logs, defects found, recommendations [CT-PT 4.4].
- State the residual risk specifically (for example the share of users likely to wait longer than a threshold) rather than "delays are still possible" [CT-PT 3.3].
- Adapt the presentation of the rationale and plan: business-focused stakeholders need the link from risks to objectives, cost against representativeness, repeatability and project risks; technology-focused stakeholders need the load generation approach, the setup steps, scheduling of shared environments and the effect of testing in production [PTFL-4.1.3].

## Output format

One Markdown document. Keep sections 8 and 9 for analysis or execution; write "Not executed" or "Not applicable" instead of dropping them.

```markdown
# Performance test <plan | results> — <system under test>

## Summary
- Scope and architecture: <one line>
- Test types and why: <list>
- Objectives: <n> defined; met <n> / not met <n> / not measured <n>
- Main findings and recommendation: <2–4 lines>
- Mode: design only | executed | analysis of supplied results
- Status: AI-generated draft; thresholds marked PROPOSED need stakeholder confirmation

## 1. Objectives and acceptance criteria
| ID | Stakeholder | Objective | Metric and load condition | Threshold | Source |
|---|---|---|---|---|---|

## 2. Performance risks
| ID | Risk | Architecture category | Likelihood | Impact | Addressed by (test) |
|---|---|---|---|---|---|

## 3. Operational profiles
| Profile | Users or source | Tasks | Frequency per period | Data source | Status (confirmed / ESTIMATED) |
|---|---|---|---|---|---|

## 4. Load profiles
| Load profile | Operational profiles | Shape | Virtual users | Think time | Throughput target | Duration |
|---|---|---|---|---|---|---|

## 5. Metrics and measurement
| Metric | Definition and conditions | Aggregation | Source | Linked objective |
|---|---|---|---|---|

## 6. Environment, data and tools
- Environment and differences from production; projection method:
- Test data (volume, structure, creation, restore):
- Load generation approach, protocols, tools, monitoring:

## 7. Test cases and scripts
### PT-1 <title with test type>
- Objective IDs, load profile, duration, entry and stop conditions:
- Script outline: initialisation / main / clean-up; timers; checks; data parameters:
- Pass or fail criteria:

## 8. Execution log
| Run | Date and time | Load profile | Duration | Configuration or changes | Notes |
|---|---|---|---|---|---|

## 9. Results analysis
| Objective | Measured result | Verdict (met / not met / not measurable) | Evidence and run |
|---|---|---|---|
- Correlations and degradation point:
- Data quality issues:

## 10. Findings and recommendations
- F-1 (objective, run): <finding>. Recommendation: <action>. Residual risk: <statement>

## Assumptions & open questions
- **A-1**: <assumption>. Affects: <test or objective>. Blocking: no
- **Q-1** (confirms A-1): <question>. Blocking: yes / no
```

For the report on stakeholder level, use references/metrics-analysis-and-reporting.md (report structure and run log fields).

## Quality checks before you finish

- [ ] Every objective states a metric, a load condition and a threshold with a named source; proposed thresholds are tagged and raised as open questions.
- [ ] The architecture categories and the lifecycle phase are stated, and the risks trace to at least one test.
- [ ] Operational profiles come from named data sources and were (or must be) reviewed with stakeholders; estimated numbers are tagged.
- [ ] Every load profile gives shape, virtual users, think time, duration and the throughput it produces; the throughput formula was applied and the system is classed as open or closed.
- [ ] Each test type chosen has a stated reason and each objective is covered by at least one test.
- [ ] Metrics are limited to those that serve objectives; aggregation (percentile, not only average) and sources are named; clocks are synchronised.
- [ ] Environment differences from production and the projection method are stated; test data volume and structure are specified.
- [ ] Scripts specify timers, result verification, error handling, parameterised data and correlation.
- [ ] Analysis checks virtual user status first, uses percentiles, and separates evidence from interpretation; every verdict cites a run.
- [ ] Nothing in the output is a measured value unless a test was executed; design-only output says so.
- [ ] The report ends with recommendations and a specific residual risk; the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Scope, architecture, risks, lifecycle | CT-PT 1.1, 1.3, 1.5, 3.2, 3.3, 3.4 | PTFL-1.1.1, PTFL-1.3.1, PTFL-1.5.1, PTFL-3.2.1, PTFL-3.3.1, PTFL-3.4.1 |
| 2 Objectives, acceptance criteria, test types | CT-PT 1.2, 2.4, 4.1.1, 4.1.2 | PTFL-1.2.1, PTFL-4.1.1, PTFL-4.1.2, PTFL-2.4.1 |
| 3 Operational profiles | CT-PT 4.2.3 | PTFL-4.2.3 |
| 4 Load profiles, transactions, throughput, concurrency | CT-PT 4.2.2, 4.2.4, 4.2.5 | PTFL-4.2.2, PTFL-4.2.4, PTFL-4.2.5 |
| 5 Metrics, aggregation, sources | CT-PT 2.1, 2.2, 2.3 | PTFL-2.1.1, PTFL-2.2.1, PTFL-2.3.1 |
| 6 Environment, data, tools, load generation | CT-PT 1.4, 4.1.2, 4.2.1, 4.2.8 | PTFL-1.4.1, PTFL-4.1.2, PTFL-4.2.1, PTFL-4.2.8 |
| 7 Test and script design | CT-PT 3.1, 4.2.6, 4.2.7 | PTFL-3.1.1, PTFL-4.2.6, PTFL-4.2.7 |
| 8 Preparation and execution | CT-PT 4.2.8, 4.3 | PTFL-4.2.8, PTFL-4.3.1 |
| 9 Analysis | CT-PT 2.4, 4.4 | PTFL-2.4.1, PTFL-4.4.1 |
| 10 Reporting and communication | CT-PT 3.3, 4.1.3, 4.4 | PTFL-4.4.1, PTFL-4.1.3 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **risk-based-testing**: supplies or refines the product risk analysis that sets priorities for the performance tests.
- **test-planning**: embeds the performance test plan in the master test plan, with schedule, resources and environments.
- **test-monitoring-and-reporting**: use it to fold performance results into the overall test status and completion reports.
- **defect-reporting**: use it to write up performance failures as defect reports with the evidence from this skill.
- **mobile-app-testing**: use it for the device-side performance of a mobile app, with this skill covering the backend.

## References

Read a reference only when you reach the step named.

| File | Read when |
|---|---|
| references/performance-test-types-and-risks.md | Steps 1–2: choosing test types, listing failure modes and causes, architecture risk categories, lifecycle activities. |
| references/profiles-and-load-modelling.md | Steps 3–4 and 7–8: building operational and load profiles, throughput and concurrency arithmetic, script structure, execution phases. |
| references/metrics-analysis-and-reporting.md | Steps 5, 9 and 10: metric catalogue, aggregation, analysis order, test run log, report outline. |
