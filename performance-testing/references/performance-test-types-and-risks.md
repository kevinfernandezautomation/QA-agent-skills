# Performance test types, failure modes and risks

Use at Steps 1 and 2 of the performance-testing workflow. Sections cited are from CT-PT; additions marked "(practice note)" go beyond the syllabus.

## 1. Test types and when to choose them [CT-PT 1.2, PTFL-1.2.1]

"Performance testing" is the umbrella term for testing the responsiveness of a component or system under different volumes of load. Choose each type from the objective it answers.

| Test type | Question it answers | Typical load shape | Typical metrics |
|---|---|---|---|
| Load testing | Does the system cope with the anticipated, realistic load from a controlled number of concurrent users or processes, as that load increases? | Ramp-up to expected peak, then steady state | Response time percentiles, throughput, error rate, resource utilization |
| Stress testing | How does it behave at or beyond the specified workload limits, or with reduced resources (capacity, bandwidth, memory)? | Ramp beyond the expected maximum, or constrain resources at normal load | Point of degradation, error handling, recovery, resource saturation |
| Scalability testing | Can it grow (users, stored data) without violating current performance requirements? Where are the limits so that thresholds can be monitored in production? | Stepped increases of load or data volume | Throughput and response time versus load; resource growth |
| Spike testing | Does it respond correctly to sudden bursts of peak load and return to a steady state afterwards? | Sudden jump and drop | Transient response time, errors during the burst, recovery time |
| Endurance testing | Is it stable over a period typical for its operation? Do resources leak (memory, database connections, thread pools) and eventually degrade or fail? | Constant load over a long period | Trends of memory, connections, response time over time |
| Concurrency testing | What happens when specific actions occur simultaneously (for example many users logging in at once)? | Synchronisation points that release virtual users together | Errors, locks and deadlocks, response time of the concurrent action |
| Capacity testing | How many users or transactions does the system support while still meeting the stated objectives, also in terms of data volume? | Stepped increases until an objective is violated | Maximum supported load per objective |

Notes:
- Concurrency issues are hard to find and reproduce, especially where testing has little control, such as production [CT-PT 1.2].
- The syllabus also allows scalability results to drive hardware adjustments in production [CT-PT 1.2].
- Several types can share one script set with different load profiles (practice note).

## 2. Performance testing principles to check the plan against [CT-PT 1.1, PTFL-1.1.1]

- Tests align with what users, designers and operations staff expect.
- Tests are reproducible: repeating them on an unchanged system gives statistically identical results within a stated tolerance.
- Results are understandable and comparable with stakeholder expectations.
- Tests run on complete or partial systems that are representative of production, where resources allow.
- Tests are affordable and finish within the project timeframe.

## 3. Failure modes and typical causes [CT-PT 1.5, PTFL-1.5.1]

| Failure mode | Typical underlying causes | What to design |
|---|---|---|
| Slow response at all load levels | Poor database design or implementation, network latency, background load | Single-user baseline timings; reports from functional and usability testing count as evidence too |
| Slow response at moderate to heavy load, even within the expected range | Saturated resources, varying background load | Load tests with stepped ramp-up and resource monitoring |
| Response degrading over time | Memory leaks, disk fragmentation, growing network load, growth of file repositories or databases | Endurance tests with trend monitoring |
| Poor or graceless error handling at heavy or over-limit load | Resource pools too small, queues and stacks undersized, time-outs too short | Stress tests that check messages, recovery and data consistency |

Examples that the syllabus uses for specific failures: a public information site not responding within the usual rule-of-thumb limit of seven seconds under load; a system crashing under a sudden surge of requests; degradation when many users request large data; a batch run not finishing before online processing must start; a real-time system running out of memory because parallel processes cannot release it in time; one real-time component unable to supply updates at the rate another needs.

## 4. Architecture risk categories [CT-PT 3.2, PTFL-3.2.1]

State every category that applies; they combine.

| Category | Typical performance risks |
|---|---|
| Single computer | Excessive resource use and memory leaks, background activity, slow storage, inefficient algorithms |
| Multi-tier | Single-computer risks on every server, plus non-scalable database design, network bottlenecks, inadequate capacity on any one server |
| Distributed | Multi-tier risks plus workflows or data flows through unreliable or unpredictable remote servers |
| Virtualised | Excess load on shared hardware across all virtual machines, wrongly configured host resources |
| Dynamic or cloud-based | Self-scaling features set up wrongly at first configuration or after updates |
| Client-server | Client code risks, connection speed and reliability, congestion at the client connection point, firewalls, packet inspection, load balancing |
| Mobile | Client-server and web risks plus limited and variable device resources and connectivity (location, battery, memory, temperature), slow sensor or radio data flows, heavy interaction with other apps and remote services |
| Embedded real-time | Mobile-style risks plus connectivity; the safety consequence of slowdown can be severe (for example in vehicle braking) |
| Mainframe | Established applications exposed through interfaces or databases that create unexpected load |

Other technical decisions also create risks: the implementation language (direct memory management makes leaks more likely), relational versus non-relational data stores, recursive versus iterative algorithms [CT-PT 3.2].

## 5. Risk analysis for performance [CT-PT 3.3, PTFL-3.3.1]

1. Identify risks to time behavior, resource utilization and capacity.
2. Assess them: cover the architecture categories above; rate likelihood and impact with clear criteria.
3. Mitigate according to the nature and level of each risk.
4. Manage on an ongoing basis until release.

Points specific to performance:
- Business stakeholders judge impact (intended use, criticality, financial and reputational damage, legal liability); technical stakeholders judge likelihood (architecture, design and implementation decisions).
- Start early and repeat. Relying only on late system testing risks late discovery of defects that originate in early decisions, which can be very costly.
- Example from the syllabus: slow many-to-many joins show up only with large data in dynamic testing, but a design review with experienced database engineers can predict them.
- When the number of transactions or simultaneous users cannot yet be specified, favour designs with highly variable scalability.
- Residual risk is never zero. Report it quantitatively, for instance the share of customers who would see delays beyond given thresholds.

## 6. Static and dynamic opportunities [CT-PT 1.3]

Static (reviews often matter more here than for functional testing):
- Requirements, with attention to response time, throughput, utilization targets, expected load and constraints.
- Database schemas, entity-relationship diagrams, metadata, stored procedures and queries.
- System and network architecture.
- Critical code segments such as complex algorithms.

Dynamic, as early as the build allows:
- Unit testing: profiling to find bottlenecks, dynamic analysis of resource use.
- Component integration: key use cases and workflows, the backbone of a workflow.
- System testing: end-to-end behaviour under load, with realistic environment, data and loads.
- System integration: data and workflows across interfaces; the "user" may be another system or a sensor.
- Acceptance: builds confidence and fine-tunes in real conditions; it is generally not the place to find performance defects.
- Iterative lifecycles: include static and dynamic performance testing in early iterations. If custom hardware is involved, simulators can start early but real hardware should follow soon, because simulators rarely capture resource constraints.

## 7. Performance activities by lifecycle model [CT-PT 3.4, PTFL-3.4.1]

Sequential: concept (goals as acceptance criteria) → requirements (verify they represent stakeholder needs) → analysis and design (design reflects requirements) → implementation (efficient code) → component testing → component integration → system testing (representative hardware, software, procedures, data; interfaces may be simulated if faithful) → system integration → acceptance (needs and criteria met).

Iterative and incremental:
- Performance tests may be part of the first iteration or a dedicated iteration, and may be run by a separate team.
- In continuous integration, performance tests are a subset designed to run at build level. Plan for an on-demand environment (for example cloud-based), a choice of which tests to automate, new tests for changed behaviour, and the ability to run subsets quickly. Automated checks must raise alerts on deviations because nobody watches the run.
- Release planning identifies and assesses performance risks for the whole release; iteration planning refines them per user story; non-functional user stories carry performance criteria in their acceptance criteria; delivery adds production monitoring.

Supplier and acquirer: performance requirements and acceptance criteria belong in the contract for custom software; for off-the-shelf products the customer alone must test performance in a realistic environment before deployment.

## 8. Activities of the test process applied to performance [CT-PT 3.1, PTFL-3.1.1]

| Test process activity | Performance-specific content |
|---|---|
| Planning | Environments, data, tools and people are scarce, so plan them early; scope is set; risk analysis is recorded and updated |
| Monitoring and control | Control measures such as adding load generation capacity or changing hardware, network or software; objectives are checked against exit criteria |
| Analysis | Based on requirements, objectives, SLAs, architecture and process models; may use spreadsheets or capacity planning tools; test conditions are load levels, timing conditions, transactions; decide the test types |
| Design | Modular test cases that can be combined |
| Implementation | Test cases ordered into procedures that follow user steps; environment set up or reset before each run; test data representative of production in volume and type |
| Execution | Usually tool-based; results evaluated against requirements and objectives; defects reported |
| Completion | Results in a test summary report, aggregated and often shown on dashboards; testware (cases, procedures, tool assets, data) archived or handed over |

Performance testing is iterative: each run informs tuning, and the next run shows its effect.
