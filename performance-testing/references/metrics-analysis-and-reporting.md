# Metrics, analysis and reporting

Use at Steps 5, 9 and 10 of the performance-testing workflow. Sources: CT-PT 2.1 to 2.4, 4.1.2, 4.1.3, 4.4. Items marked "(practice note)" go beyond the syllabus.

## 1. Why metrics must be agreed first [CT-PT 2.1.1, PTFL-2.1.1]

Starting without defined measurements leads to these project risks: nobody knows whether performance is acceptable for operations; requirements are not measurable; trends that predict worsening performance stay invisible; results cannot be compared with a baseline of acceptable and unacceptable values; evaluation rests on someone's opinion; and the tool's output is not understood.

Define each metric precisely for the context. "Response time" needs time of day, number of concurrent users, data volume and so on to be actionable. Refine after the first runs: some metrics need sharpening, others need adding [CT-PT 2.1.2].

## 2. Metric catalogue [CT-PT 2.1.2, 4.1.2]

Pick only those that serve an objective. Each costs collection effort and may disturb the SUT.

| Category | Metrics |
|---|---|
| Technical environment (web, mobile, IoT, desktop, server-side, mainframe, database, network, embedded) | CPU, memory, network bandwidth and latency, free disk, I/O rate, idle and busy threads; throughput of key transactions; batch processing times; errors affecting performance; time for create, read, update, delete operations; background load on shared resources; software metrics such as complexity |
| Business | Efficiency of a business process including alternative and exceptional flows; throughput of work units (orders per hour); SLA violation rates; scope of usage (share of users active); concurrency of usage; timing of usage (orders at peak) |
| Operational | Time for environment start-up, backup, shutdown and resumption; time to restore from backup; time for the system to raise an alert or warning |

Typical test-run metrics for a plan [CT-PT 4.1.2]:

| Measure | Values to record |
|---|---|
| Simulated users | Count that finished their tasks and count that failed |
| Response time of each transaction | Lowest, highest, mean and the 90th percentile |
| Transaction rate | Successful, failed and combined, per second |
| Hits on a web or database server | Per second, plus lowest, highest, mean and total |
| Network throughput | Bits per second, plus lowest, highest, mean and total |
| Response codes | Count per second for each status code |
| Resource monitoring | Share of the available CPU and of the available memory in use |

## 3. Goal-Question-Metric [CT-PT 2.1.3]

Goal: what the stakeholder wants (for example orders accepted quickly at peak). Question: how would we know (what share of checkout transactions finish within the threshold at peak load?). Metric: the measure that answers it (90th percentile of checkout response time at 200 virtual users). Some health metrics, such as CPU, serve diagnosis and do not map to a goal; keep a few anyway.

## 4. Aggregation [CT-PT 2.2, PTFL-2.2.1]

Raw detail hides the overall picture for business stakeholders. Aggregate so that stakeholders see the big picture, trends emerge, and reporting is understandable. Rules:
- Report minimum and maximum (the extremes), a percentile (represents the majority), and the average with caution because outliers skew it.
- A percentile such as the 90th is a sensible target; demanding 100% compliance usually costs too much for a small effect on users.
- Aggregate per transaction, per interval and per load level, only over the steady-state window unless a transient state is the subject (practice note).
- Keep the unaggregated data so analysis can drill down (practice note).

## 5. Sources and their limits [CT-PT 2.3, PTFL-2.3.1]

| Source | Provides | Watch for |
|---|---|---|
| Performance test tool | Response times, throughput, error counts, user status; dashboards, exports | Metric set and customisation differ per tool |
| Performance monitoring tool | Server and network resource data; alerts; unusual behaviour such as attack patterns | Start it separately if it is not built into the load tool |
| Log analysis tool | Metrics compiled from server logs; errors and warnings: high resource use, memory exhaustion, deadlocks and threading problems, database exceptions and time-outs | Needs the same time base as the test |

Probe effect: collecting metrics must affect the SUT as little as possible. Combining several tools can create overlap and extra overhead. Time-synchronise all tools so every record of a run can be located.

## 6. Oracles for performance results [CT-PT 2.4, PTFL-2.4.1]

Functional tests usually have clear expected results; performance testing often does not, because stakeholders articulate performance requirements badly and analysts elicit them poorly. Therefore:
- Look closely: good-looking overall numbers can hide failures (resource use under 75% everywhere, yet a key transaction ten times too slow).
- Without a stated requirement, record a PROPOSED threshold with its basis (baseline, comparable system, stakeholder estimate) and ask for confirmation (practice note).
- Establish a baseline run on a known configuration; later runs compare against it [CT-PT 4.1.2, 4.4].

## 7. Order of analysis [CT-PT 4.4, PTFL-4.4.1]

1. **Virtual user status**: did all simulated users complete their tasks? Interruptions distort other metrics.
2. **Transaction response time**: minimum, maximum, average, percentile.
3. **Transactions per second**: system throughput.
4. **Transaction failures**: investigate every one. Failed transactions are short, so they also make throughput figures look better than they are.
5. **Hits or requests per second.**
6. **Network throughput** (bits per interval).
7. **HTTP or protocol response codes** per second (success, redirects, not found, errors).
8. **Resource metrics** from monitoring, correlated with the above: for example, which throughput was reached when CPU hit 90% and the system slowed.

Techniques: compare with stated requirements; look at trends; statistical quality control; identify errors; compare expected with actual; compare with earlier results; verify that components such as servers and networks function properly. Find the root cause, then use confirmation testing to prove the correction worked.

Plausibility checks (practice note): run length covers the steady state; actual load matches planned load; no unexplained gaps in monitoring; time bases aligned; data state restored; no sign that the load generators themselves were saturated.

## 8. Run log [CT-PT 4.4]

Keep one entry per run:

- Date and time of start; duration
- Scripts used, script mix and relevant configuration
- Test data files used
- Names and locations of data and log files produced
- Hardware and software configuration tested, especially changes between runs
- Average and peak CPU and memory on web and database servers
- Notes on achieved performance
- Defects identified

## 9. Report outline [CT-PT 4.4, PTFL-4.4.1]

1. **Executive summary**: concise conclusions, findings and recommendations, written last, aimed at an actionable decision.
2. **Test results**: summary and explanation; baseline results (start time, concurrent user goal, throughput measured, key findings such as error rate, response time, average throughput); a high-level diagram of components that affected or could affect the objectives; detailed tables and charts of response times, transaction rates, error rates; observations such as the load at which a stable system turned unstable and which component failed first.
3. **Test logs** (section 8 above).
4. **Recommendations**: technical changes (hardware, software, network), areas for further analysis (for example web server logs), extra monitoring.

Recommendations normally address release criteria (including the target environment) or required performance improvements. The level of detail matches the audience; the report may be part of the overall test status report or a separate document.

## 10. Audience-specific emphasis [CT-PT 4.1.3, PTFL-4.1.3]

| Audience | Emphasise |
|---|---|
| Business-focused | Product risks tied to objectives; cost versus representativeness; repeatability; project risks (setup constraints, infrastructure, key staff); high-level activities, costs, schedule, milestones. Tooling and scripting are secondary. |
| Technology-focused | Load profile generation approach and technical involvement; detailed setup and execution steps linked to architecture risks; steps for repeatability; scheduling of shared environments; mitigation of the impact on real users when testing in production; each person's tasks and timing |
