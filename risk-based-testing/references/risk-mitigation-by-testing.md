# Risk mitigation by testing

Use this file in **Workflow Steps 5 and 6**: to choose a response for each product risk and, for risks mitigated by testing, to choose static testing, test levels, test types, test techniques, coverage, independence and timing in proportion to the risk level. Citations in parentheses name the syllabus section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

Sections: 1 Response options · 2 What risk analysis drives · 3 Depth of testing per risk level · 4 Test levels · 5 Test types · 6 Test techniques · 7 Coverage ladders · 8 Static testing · 9 Independence and skills · 10 Timing · 11 Balance checks · 12 Non-testing measures

---

## 1. Response options (CTFL 5.2.4; CTAL-TM 1.3.4)

Once a product risk has been analysed, possible responses include **risk mitigation by testing**, **risk acceptance**, **risk transfer** (e.g., to the supplier of a component) and a **contingency plan** (e.g., a workaround). In software development, testing is the most important mitigation activity for quality risks.

When to choose which (practice note):

| Response | Choose when |
|---|---|
| Mitigation by testing | Default for product risks where testing can reveal the defects before release |
| Acceptance | Risk level is low, or the cost of testing clearly exceeds the expected damage; needs explicit stakeholder agreement and is never silent for impact-5 risks |
| Transfer | The financial responsibility or liability for potential losses lies, or can be shifted by contract (e.g., a service-level agreement), with another party such as the supplier of a component; still test the interface to it |
| Contingency plan | The likelihood cannot be lowered enough before release, or the impact is very high; prepare a workaround, rollback or manual procedure |

Responses can be combined (e.g., mitigation by testing plus a contingency plan for a Very high risk).

## 2. What risk analysis drives

Results of product risk analysis are used to (CTFL 5.2.3, paraphrased): set the test scope; choose test levels and propose test types; choose test techniques and the coverage to reach; estimate the test effort per task; prioritise testing so critical defects are found as early as possible; and decide whether activities other than testing should also reduce the risk.

Actions that mitigate product risks by testing (CTFL 5.2.4, paraphrased):
- Assign testers whose experience and skills fit the risk type.
- Choose how independent the testing must be.
- Use reviews and static analysis.
- Apply suitable test techniques and coverage levels.
- Apply the test types that address the affected quality characteristics.
- Run dynamic tests, regression tests included.

## 3. Depth of testing per risk level

Syllabus principles:
- The higher the risk level, the earlier testing should start and the more intensive and longer the test effort (CTAL-TM 1.3 introduction).
- Time and effort spent should be proportional to the risk level: higher risks start early and use more rigorous test techniques; lower risks may start later with less rigorous ones (CTAL-TM 1.3.4).
- Assign the best-qualified testers to the test items whose risk level is highest (CTAL-TM 1.3.4).
- The risk level should also influence whether test cases are reviewed, the independence of testing, and the extent of regression testing (CTAL-TM 1.3.4).
- Higher risk may require more rigorous coverage, always weighed against the extra test effort (CTAL-TA 3.5.1).
- Experience-based testing fits when coverage is hard to define, the risk level is low, or the schedule is tight (CTAL-TA 3.5.1).
- Different test items in one test object can carry different levels of the same risk, so the test object need not be tested with uniform rigour (CTAL-TM 1.3.4).

Default depth table (practice note: the column contents are a recommended calibration of the principles above; replace them with the organisation's test strategy where one exists):

| Aspect | Very high | High | Medium | Low |
|---|---|---|---|---|
| Start | Immediately; static testing of the test basis now | Early in the release or iteration | As scheduled | Later, as time allows |
| Static testing | Formal review (technical review or inspection) of test basis, design and code; static analysis | Review of test basis and changed code; static analysis | Informal review | Optional |
| Black-box rigour (see §7) | Strongest criterion on the ladder; techniques combined | Strong criterion | Basic criterion | Experience-based (exploratory, checklist-based, error guessing) or smoke tests |
| White-box (code-level) | Branch coverage of the affected code, or stronger if a standard requires it | Branch coverage of changed code | Statement coverage of changed code where tooling exists | Not required |
| Test levels | Every level that can detect the defect, starting with the earliest | Earliest effective level plus one confirming higher level | The single most effective level | One level |
| Independence (CTFL 1.5.3) | High or very high, across several levels | High | Some (peers) | Author or peers |
| Testers | Most qualified for this risk type | Experienced | Any trained tester | Any |
| Review of test cases | All | All or a sample | Optional | No |
| Regression testing | Always in the regression test suite; automated; run every cycle | In the suite; automated where feasible | Chosen by risk-based selection | Opportunistic |
| Exit coverage target | 100% of the chosen criterion; no open defect linked to the risk above the agreed severity | 100% of the chosen criterion; open defects only with an agreed workaround | Agreed percentage of the criterion | Test charter completed |

If a standard or contract prescribes techniques and coverage for an integrity level, it overrides this table (CTAL-TM 1.3.4; CTAL-TA 3.5.1).

The table states target depth, not a promise that capacity allows it. When capacity is short, keep the depth for the highest risks and cut the lowest priorities first, and report the gap (SKILL.md Step 7). Record the "Review of test cases" row once per risk level under "Across risks" in output section 4, not per risk.

## 4. Choosing test levels (CTFL 2.2.1; CTAL-TM 1.3.4)

Test levels: component testing, component integration testing, system testing, system integration testing, acceptance testing (user, operational, contractual, regulatory, alpha, beta).

Rules:
- Choose the **earliest** test level that can expose the defect implied by the risk; testing every test item as early as possible reduces the cost and delay of finding critical defects late (CTAL-TM 1.3.4).
- Some risks can only be tested dynamically at a particular level; others are best handled by static testing, or by a combination of both (CTAL-TM 1.3.4).
- Risks in interfaces and interactions between components → component integration testing. Risks in interfaces to other systems and external services → system integration testing, in an environment close to operation (CTFL 2.2.1).
- Risks about overall behaviour, end-to-end tasks and many non-functional characteristics → system testing; some (e.g., usability) are best tested on a complete system in a representative environment (CTFL 2.2.1).
- Risks about fitness for users' business needs or readiness for deployment → acceptance testing, ideally by intended users (CTFL 2.2.1).

## 5. Choosing test types (CTFL 2.2.2, 2.2.3)

- **Functional testing** for functional completeness, correctness and appropriateness.
- **Non-functional testing** named by quality characteristic (performance efficiency, compatibility, interaction capability, reliability, security, maintainability, flexibility, safety); see `quality-characteristics-risk-checklist.md`. Many non-functional tests reuse functional tests while checking a non-functional constraint; some need specific test environments.
- **Black-box testing** to check behaviour against specifications; **white-box testing** to cover the implementation structure to an acceptable level.
- **Confirmation testing** after a defect fix; **regression testing** after any change, scoped by impact analysis.

## 6. Choosing test techniques (CTAL-TA 3.5.1)

Match the technique family to the type of defect the risk implies. The first three rows and the last row come from CTAL-TA 3.5.1; the white-box and experience-based rows add CTFL 4.3 and 4.4:

| The risk implies defects in… | Technique family | Syllabus techniques |
|---|---|---|
| Data handling, domain implementation, user interfaces, calculations, parameter combinations | Data-based | Equivalence partitioning, boundary value analysis (CTFL 4.2.1–4.2.2); domain testing, combinatorial testing, random testing (CTAL-TA 3.1) |
| User requirements: missing features, communication defects, processing defects | Behaviour-based | State transition testing (CTFL 4.2.4; CTAL-TA 3.2.2), scenario-based testing, CRUD testing for data-entity lifecycles (CTAL-TA 3.2) |
| Logic and control flow | Rule-based | Decision table testing (CTFL 4.2.3; CTAL-TA 3.3.1), metamorphic testing (CTAL-TA 3.3.2) |
| Code structure left unexercised | White-box | Statement testing, branch testing (CTFL 4.3) |
| Recurring defect types (CTAL-TA 3.5.1), anticipated errors, few or inadequate specifications, time pressure | Experience-based | Error guessing, exploratory testing (session-based with test charters), checklist-based testing (CTFL 4.4; CTAL-TA 3.4) |
| A test oracle that is hard or impossible to derive from the test basis | — | Metamorphic testing or experience-based techniques |

Other factors that influence the choice (CTAL-TA 3.5.1, paraphrased): the test objectives; the form of the test basis (models allow model-based techniques); knowledge of recurring defect types; the tester's knowledge and experience (avoid unfamiliar techniques on critical assignments; little domain knowledge makes exploratory testing less effective); the SDLC (sequential favours more formal techniques, iterative favours lightweight techniques or automated test design); customer and contract requirements; regulatory requirements; and project constraints such as time and budget.

Combining techniques increases effectiveness (CTAL-TA 3.5.1), e.g., boundary value analysis for guard conditions in state transition testing, domain testing inside scenario-based testing, scenario-based testing with decision coverage, or with round-trip coverage for cyclical processes.

## 7. Coverage ladders (weaker → stronger)

Use these to scale coverage to the risk level. Only orderings stated in the syllabi are shown as ladders; criteria the syllabi do not rank against each other are listed side by side.

| Technique | Ladder | Source |
|---|---|---|
| Equivalence partitioning, several sets of partitions | Each Choice coverage (does not consider combinations) → combine with combinatorial testing when interactions matter | CTFL 4.2.1; CTAL-TA 3.1.2 |
| Boundary value analysis | 2-value BVA → 3-value BVA (more rigorous) | CTFL 4.2.2 |
| Domain testing | Simplified domain coverage → reliable domain coverage (slightly more coverage items, considerably more domain defects detected) | CTAL-TA 3.1.1 |
| Combinatorial testing | Pairwise coverage → all combinations (the syllabus example for a higher risk level). Base choice coverage is an alternative when some parameter values are more important than others; n-wise criteria are mentioned as further reading | CTAL-TA 3.1.2, 3.5.1 |
| State transition testing | All states → valid transitions (0-switch) → all transitions (minimum for mission- and safety-critical software) | CTFL 4.2.4 |
| State transition testing, sequences | N-switch: 0-switch (= valid transitions) → 1-switch (both common in practice) → 2-switch or higher (only for a high risk of failure from unexpected sequences of events). Round-trip coverage, for loops in the model, is a separate criterion | CTAL-TA 3.2.2 |
| Decision table testing | Minimised table → full table (for a high risk level, do not minimise; measure coverage of feasible columns of the full table) | CTAL-TA 3.3.1 |
| White-box | Statement coverage → branch coverage (branch coverage subsumes statement coverage); more rigorous techniques exist for safety-critical, mission-critical or high-integrity contexts | CTFL 4.3 |

In each risk mitigation entry (output section 4), write the technique and the criterion together (e.g., "BVA, 3-value, 100%" or "state transition testing, all transitions, 100%"). Name techniques precisely: covering combinations of values from several partitioned parameters is combinatorial testing (pairwise or all combinations), not equivalence partitioning, whose Each Choice coverage ignores combinations (CTFL 4.2.1; CTAL-TA 3.1.2). Deriving the coverage items and test cases is done with **test-design**.

**Techniques and test types without a ladder** (practice note): state a measurable target in their own coverage items, for example the percentage of checklist items, of scenarios in an agreed set, of usability test tasks completed by representative users, of target environments or environment combinations, or of transactions meeting a response-time target under a defined load profile. Take target values from the test basis; otherwise record them as `A-n`. These targets do not count as "the strongest criterion on a ladder" for the residual-risk step rule.

## 8. Static testing as mitigation (CTFL 3.1.2, 5.2.4; CTAL-TM 1.4.1)

- Static testing finds defects in the earliest phases and finds some defects dynamic testing cannot (e.g., unreachable code, design not implemented as intended, defects in non-executable work products).
- Reviewing the test basis is the earliest mitigation for risks rooted in incomplete or ambiguous specifications; hand the review itself to **test-analysis**.
- Maintainability can often be evaluated more effectively and efficiently by static code analysis or code review (CTAL-TM 1.4.1).
- Some risks need both: e.g., an architecture review plus dynamic testing of the integrated system (CTAL-TM 1.3.4).

## 9. Independence and skills (CTFL 1.5.3, 5.2.4; CTAL-TM 1.3.4)

Levels of independence: author (none); peers in the same team (some); testers outside the author's team but inside the organisation (high); testers outside the organisation (very high). For most projects, several levels together are usually best (e.g., developers at component and component integration testing, a test team at system and system integration testing, business representatives at acceptance testing). Independent testers see different defects but can become isolated; weigh this for each risk. Safety-critical contexts may need a high level of independence (CTFL 1.5.2).

Assign the most qualified testers, with skills matching the risk type (e.g., security, usability, domain), to the highest-level risks.

## 10. Timing and shift left (CTFL 2.1.5; CTAL-TA 2.1)

For each risk, state the test activity that can mitigate it **earliest** (CTAL-TA 2.1). Shift-left practices from CTFL 2.1.5: review specifications from a tester's viewpoint; write test cases before the code; use continuous integration with automated component tests; run static analysis before or alongside dynamic testing; start non-functional testing at component test level where possible. Shift left does not mean neglecting later testing.

## 11. Balance checks

- **Test pyramid** (CTFL 5.1.6): lower layers hold many small, fast, isolated tests; upper layers hold few slow end-to-end tests. Check (practice note) that risks mapped only to end-to-end tests could not be addressed at a lower layer as well.
- **Testing quadrants** (CTFL 5.1.7): Q1 technology-facing, supporting the team (component and component integration tests, automated in CI); Q2 business-facing, supporting the team (functional tests, examples, user story tests, prototypes, API tests, simulations); Q3 business-facing, critiquing the product (exploratory, usability, user acceptance testing); Q4 technology-facing, critiquing the product (smoke tests, non-functional tests except usability). The model helps confirm that every appropriate test type and test level is covered; check (practice note) that each quadrant relevant to the register has at least one activity, or record why not.

## 12. Non-testing measures (CTFL 5.2.3; CTAL-TM 1.3.4)

Record activities other than testing that reduce a risk better or in addition: contingency plans and workarounds, risk transfer, risk acceptance. Further examples (practice note): design changes, defensive implementation, monitoring and alerting in operation, staged or reversible rollout, rollback procedures, user documentation or training. Assign each to an owner role; they are not test activities.
