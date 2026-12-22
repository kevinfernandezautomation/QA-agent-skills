# Profiles, load modelling, scripts and execution

Use at Steps 3, 4, 7 and 8 of the performance-testing workflow. Sources: CT-PT 4.2 and 4.3. Worked numbers are neutral illustrations; anything beyond the syllabus is marked "(practice note)".

## 1. Operational profiles [CT-PT 4.2.3, PTFL-4.2.3]

An operational profile is a distinct pattern of interaction with the application, from users or from other components. Several can exist for one system; combined, they produce a load profile.

Procedure:
1. **Identify the data**: user types and roles (standard user, registered member, administrator, groups with special rights); the generic tasks of each, modelled at business-process or major-user-story level; the estimated number of users per role and task per period.
2. **Gather the data** from: stakeholder interviews or workshops (answers "who is this for?"), functional specifications and requirements, user stories (the "As a ..." form names the user type) and use case actors, usage data and logs from similar systems or from the operational predecessor, observation of users doing predefined tasks (coordinate with planned usability tests).
3. **Construct the profiles**: top-down, broad first, split only if an objective needs it; single out profiles with frequent tasks, critical or frequent exchanges between components, or large data transfers; review and refine with stakeholders before building load profiles.

Other kinds of load source:
- Offline batch: profile the types of processing demanded and the window for completion; throughput matters most. Different processing types take different paths through the batch.
- System of systems: profile the input types arriving from supplier systems, which can need analysis of buffers and queues with the architects and the interface specifications.

Template:

| Profile | Role or source | Steps (business level) | Volume per hour at peak | Data used | Source of numbers | Confidence |
|---|---|---|---|---|---|---|
| OP-1 | Registered member | Log in, search, view item, add to basket, pay | 3,000 sessions | Existing accounts | Last year's usage log | High |
| OP-2 | Administrator | Log in, run monthly report | 20 reports | Reporting database | Interview | ESTIMATED |

## 2. Transactions and think time [CT-PT 4.2.2, PTFL-4.2.2]

- A transaction covers the activities from initiation to completion of one or more requests, operations or processes. Its response time is what you measure and compare under rising load.
- Think time models the pause of a real user (for example before pressing "send"). Elapsed time per transaction = response time + think time.
- Transactions can be nested: time each step (search, add to basket, pay, confirm) and the whole order in one test.
- Under growing load some transaction times may stay flat while others degrade severely; ramping load while timing transactions links the cause to specific transactions.
- Time units of meaningful logical work, such as adding an item or submitting an order [CT-PT 4.2.6].

## 3. Load profile design [CT-PT 4.2.4, PTFL-4.2.4]

A load profile is a number of instances (virtual users when users are simulated) performing the actions of operational profiles over a period. Required inputs: the objective, accurate operational profiles, known throughput and concurrency constraints, and the quantity and time distribution of executions.

| Shape | Definition | Use for |
|---|---|---|
| Ramp-up | Steadily increasing load (for example one virtual user a minute) | Reaching steady state; finding the degradation point (load, capacity) |
| Ramp-down | Steadily decreasing load | Ending a run; recovery observation |
| Step | Instant changes in load (for example 100 virtual users every five minutes) | Scalability, capacity limits |
| Distribution | Volume follows a daily or seasonal business cycle | Realistic or endurance runs |
| Constant background | Fixed users running one profile for the whole run | Background load beneath another profile |
| Spike (practice note) | A short very large step followed by a return | Spike tests |

Combining profiles: add the user counts of each profile at every moment. Illustration (practice note numbers):

| Minutes | Profile 1: background browsing | Profile 2: checkout users | Total virtual users |
|---|---|---|---|
| 0–120 | 50, constant | 0 | 50 |
| 20–40 | 50 | ramp 0 to 150 | 50 to 200 |
| 40–100 | 50 | 150, held | 200 |
| 100–110 | 50 | ramp 150 to 0 | 200 to 50 |

## 4. Throughput and concurrency [CT-PT 4.2.5, PTFL-4.2.5]

- **System throughput**: transactions of a given type processed per unit of time (orders per hour, requests per second). It defines the load. Distinguish it from network throughput, the amount of data moved.
- **Concurrency**: the number of simultaneous threads of execution or, for interactive systems, simultaneous users. Tools usually set it as the number of virtual users. Equal throughput can use different resources at different concurrency, because each session holds its own resources.
- A user count alone is a poor measure of load unless the profile also states how intensely each user works. Illustration: 300 users issuing a search every 30 seconds create 36,000 searches an hour; the same 300 users searching every 30 minutes create 600 an hour, a sixty-fold difference in load.
- The model: throughput = virtual users ÷ (processing time + think time).

Worked example (practice note numbers):

| Quantity | Value |
|---|---|
| Virtual users | 200 |
| Processing time (response) | 4 s |
| Think time | 26 s |
| Cycle time | 30 s |
| Throughput | 200 ÷ 30 = 6.67 transactions per second, about 24,000 per hour |
| Same users after response time grows to 10 s | 200 ÷ 36 = 5.56 per second, about 20,000 per hour |
| Users needed to keep 24,000 per hour at 10 s response | 6.67 × 36 = 240 virtual users |
| Think time needed for 24,000 per hour with 200 users and 4 s response | 200 ÷ 6.67 − 4 = 26 s |

Consequences: when processing time rises, throughput falls unless users are added; derive think time (or pacing) from the target throughput; state the arithmetic in the plan. The same relation, written as users in the system = throughput × time in the system, is a standard queueing result (practice note).

- **Closed versus open systems**: in a closed system the population is fixed, so when all users wait, no new request can arrive. Many public systems are open: new users keep arriving even while others wait. Test setups are typically closed, so check whether an open arrival model is more realistic for the objective.
- **Batch**: throughput is the number of transactions completed in the window (for example a nightly batch window).

## 5. Script structure [CT-PT 4.2.6, PTFL-4.2.6]

A script reproduces user or component activity at a given pace and order. Ways to build one: record protocol-level traffic and parameterise it (scalable, effort for parameterisation); record at the user interface of one client and replay for many; program protocol requests, interface actions or API calls (the exact request sequence must be known).

| Part | Content |
|---|---|
| Initialisation | Prepare data, connections, login if it is not itself being measured |
| Main section(s) | The repeated transactions in the right order and at the right pace, with think time |
| Timers | Around meaningful units of work. Protocol-level scripts measure server and network time only; user-interface scripts measure end-to-end time |
| Verification | Check content, not only the status code; confirm effects indirectly (for example that the record exists in the database) |
| Error handling | Decide what happens on failure; release session resources (log out); manual clean-up logic is usually needed |
| Synchronisation | Rendezvous points to make actions concurrent or to coordinate scripts |
| Clean-up | Finish properly so that data and sessions are reset |

A script is software: test it against the whole range of input data.

## 6. Implementation checklist [CT-PT 4.2.7, PTFL-4.2.7]

- Script derives from the plan and the load profiles; usually one script per operational profile (conditional logic can combine several).
- Recorded context identifiers (session or user identifiers) are replaced by values extracted from responses ("correlation"); missing or wrong correlation is the main reason recorded scripts fail on replay.
- Parameterise data so virtual users do not share one account and one data set: shared data gets cached and the result is too good, or gets locked and the result is too bad. "Different enough" depends on the system and the data.
- Parameterise values that must be unique (for example an order name), or the second run fails.
- Insert or adjust think time to hit the throughput of the profile.
- Combine scripts into a scenario implementing the load profile: how many users start which script, when, and with which parameters.

## 7. Execution phases and monitoring [CT-PT 4.2.8, 4.3, PTFL-4.3.1]

| Phase | Do |
|---|---|
| Preparation | SUT and environment deployed; load and monitoring tools configured; required information captured; data state restored; logging verified; scripts validated |
| Ramp-up | Add load in increments; watch the effect of rising load on response; allow enough time |
| Steady state | Confirm that load and responses are stable and random variation is small; measure here |
| Transient states | For spikes and mass log-ins accept that behaviour changes; use more than averages |
| Ramp-down | End the test cleanly |
| During the run | Watch the tool console and logs; stop or adjust if components fail or the generated load is far from plan; time-synchronise every tool |
| Automated runs | Checks must detect deviations and raise an alert while finishing the run properly |

Verification trick: run user-interface-level scripts or manual flows in parallel with a protocol-level load; the response times should differ only by client-side time.
