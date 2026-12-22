# Non-functional acceptance criteria and high-level acceptance tests

Read this during Step 7 of the workflow. Sources: ISTQB CT-AcT v1.0 (2019) chapter 4 (sections 4.1 to 4.4). The characteristics come from the ISO 25010 quality model as the syllabus presents it. Statements marked "(practice note)" are additions beyond the syllabus. The specialist skills named at the end carry the detailed test design.

## 1. Why this matters — CT-AcT 4.1

Acceptance testing covers functional and non-functional requirements. Unmet quality expectations strongly influence whether users accept a solution, and can cause dissatisfaction, lost sales, rejection, liability and public exposure [CT-AcT 4.1.1]. All characteristics should be considered, and the acceptance test strategy should select and rank the ones to test in the given context [ACT-4.1.1].

## 2. Characteristics and sub-characteristics — ACT-4.1.1

| Characteristic | Sub-characteristics | Acceptance question (practice note) |
|---|---|---|
| Performance efficiency | Time behavior, resource utilization, capacity | How fast and how much load must the business be able to rely on? |
| Compatibility | Co-existence, interoperability | Which other systems, versions or platforms must work with it? |
| Usability | Appropriateness recognizability, learnability, operability, user error protection, user interface aesthetics, accessibility | Can the intended users reach their goals without undue effort or error? |
| Reliability | Maturity, availability, fault tolerance, recoverability | How often may it fail, for how long, and how fast must it recover? |
| Security | Confidentiality, integrity, non-repudiation, accountability, authenticity | Which information and actions must be protected and from whom? |
| Maintainability | Modularity, reusability, analyzability, modifiability, testability | How quickly must changes be possible, by whom? |
| Portability | Adaptability, installability, replaceability | In which environments must it be installed, moved or replaced? |

Practice note: do not give every characteristic the same weight. Rank by business risk; usually two to four characteristics matter for a given acceptance scope. Record the ranking and the reason in the Summary or the assumptions.

## 3. Quality in use — ACT-4.1.2

Quality in use describes the outcome of the interaction between user and system through five characteristics: effectiveness, efficiency, satisfaction, freedom from risk and context coverage. They relate directly to the user's experience, which makes them helpful for acceptance criteria and for acceptance tests (practice note: for example "effectiveness: 95% of the pilot users complete the task").

## 4. Template for measurable non-functional criteria (practice note)

A criterion is measurable when it states the characteristic, the measure, the target value, the conditions and how it is verified.

| Part | Content |
|---|---|
| Characteristic | e.g. performance efficiency, time behavior |
| Measure | e.g. response time at the 95th percentile |
| Target | e.g. 3 seconds or less |
| Conditions | e.g. 200 concurrent users, the main order scenario, normal data volume |
| Verification | e.g. load run with the agreed workload, report of measured values |
| Perspective | user, business or technical |

If the requirement gives no number, raise a question and offer an assumed value marked as such. Never write "fast", "secure" or "easy" as a criterion.

## 5. Usability and user experience — CT-AcT 4.2

Usability is the degree to which specified users reach specified goals with effectiveness, efficiency and satisfaction in a specified context. User experience adds aesthetic and emotional factors; the context of use strongly affects it (place, weather, health, noise) [CT-AcT 4.2].

**Four pillars of UX requirements analysis — ACT-4.2.1** (each relates usage scenarios to what must be analysed):

| Pillar | What to analyse | Effect on criteria and tests (practice note) |
|---|---|---|
| User analysis | Physical and intellectual characteristics, skills, business knowledge, background; personas | Pick representative users for sessions; criteria for each user group |
| Task analysis | Functions identified through use cases and scenarios; behavior and expectations | Task-based tests; success and effort measures per task |
| Context analysis | External, physical and psychological conditions; devices, platforms | Run tests in realistic conditions; criteria per device or condition |
| Competition analysis | Competitors and sector solutions | Comparative criteria where the business wants parity |

Also check accessibility for users with limitations; consider it when writing criteria and tests [CT-AcT 4.2.1].

**Methods for usability testing in acceptance — ACT-4.2.2**:

| Method | Description | Use for |
|---|---|---|
| Checklist-based evaluation | Users rate the system against checklists | Compare and qualify experience |
| Expert review | Usability experts judge against criteria or heuristics | Finding strong and weak points early |
| Walkthrough and think-aloud | Users do tasks and speak their actions and impressions | Seeing expectations and difficulties |
| Biometrics-based evaluation | Monitoring devices such as eye tracking | Attention and visibility questions |
| Log file analysis | Retrospective review of how users really used the system | Improvement areas; check usage against the intended profile |

## 6. Performance efficiency — CT-AcT 4.3

- Performance tests are considered at all test levels; in acceptance testing they are especially done as operational acceptance, usually by the operating teams, but business analysts and testers help to define criteria and tests. The criteria should give objective measures so that nobody judges speed subjectively during execution [CT-AcT 4.3].
- **High-level performance acceptance tests — ACT-4.3.1**: simulate concurrent users or transactions with a load generation tool to reproduce a workload close to real conditions; measure response times of the key elements (web, application and database tiers) and compare them with the predefined requirements; resource measures such as memory, input/output and processor use can be added where a bottleneck is expected. The cycle of testing, analysis and improvement repeats until the target is met.
- **Three perspectives for criteria — ACT-4.3.2**:

| Perspective | What it contributes | Example criterion (illustrative) |
|---|---|---|
| User | Perceived response time | The search result list appears within 3 seconds |
| Business | Number of concurrent users, type of scenarios and transactions, expected response times, effects of location and time | 500 concurrent users run the order scenario at peak with no response above 5 seconds |
| Technical | Available resources and architecture | Processor use stays below 80% on the application server during that load |

The acceptance criteria and tests for a performance requirement must address all three perspectives [ACT-4.3.2].

## 7. Security — CT-AcT 4.4, ACT-4.4.1

- Security requirements come from the organization's security policy and must be considered in all stages of analysis, requirements work and acceptance testing [CT-AcT 4.4].
- Steps:
    1. Treat information security as part of risk management and non-functional requirements work: assess the value of the information in the system or process, then evaluate and rank the security risks.
    2. Define measurable criteria for the security requirements, such as authentication, authorization and accounting, input sanitization, cryptography and data privacy.
    3. Define high-level security test cases from requirements and criteria: they give the context, the main steps and the expected results.
    4. Decide which security acceptance tests the acceptance tester can run and which need specialist security testers, according to technical complexity.

## 8. Output in the acceptance pack (practice note)

For each non-functional criterion, record: ID, characteristic, measurable criterion, high-level test (conditions, steps, expected result), perspective, owner of the test (acceptance tester or specialist) and priority from business risk. Where a number is not given by the business, mark it ASSUMED (A-n) and ask.

## 9. Hand-offs

- Detailed performance test design, workload models and analysis → **performance-testing**.
- Detailed usability test design and sessions → **usability-testing**; accessibility checks → **accessibility-review**.
- Detailed security test design → **security-test-planning** and **security-test-design**.
