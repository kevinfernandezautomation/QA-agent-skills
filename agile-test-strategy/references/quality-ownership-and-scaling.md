# Quality ownership, organisational strategy and scaling

Use this file in **Workflow Steps 3, 6 and 7** to describe quality assistance and the responsibility split, to write the organisational strategy elements and the Definition of Done minimum, and to organise testing across teams of teams. Citations in brackets name the syllabus learning objective or section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

Sections: 1 Quality assistance and skills · 2 Responsibility table · 3 Formal and holistic testing · 4 Organisational test strategy · 5 Quality minimum for Ready and Done · 6 Agile test leadership by level · 7 Stream-aligned and service teams · 8 Coordination and transparency · 9 Anti-patterns

---

## 1. Quality assistance and skills (ATLAS-1.1.1, ATLAS-1.2.1)

Quality assistance is an approach to quality and test management. In this skill it is applied as follows (practice note): the whole team owns quality; people with testing and quality expertise help the team build quality in by coaching, facilitating and enabling, instead of being a gate that approves work at the end. The syllabus names the skills this requires: change leadership, quality coaching, facilitation and training [ATLAS-1.2.1]. Examples of use (practice note):

| Skill | What it looks like in a team |
|---|---|
| Change leadership | Starts and sustains a change such as test-first practice; shows results; handles resistance |
| Quality coaching | Helps developers and product people think about risks and tests; pairs on test design |
| Facilitation | Runs refinement sessions, example mapping, risk workshops and test-specific retrospectives so that all voices count |
| Training | Teaches techniques, tools and practices when the team needs them, in small sessions |

## 2. Responsibility table (practice note)

Fill one row per activity. The defaults below suit a team with shared quality ownership; change them to fit the context and avoid empty cells in the "Does it" column.

| Quality activity | Does it | Helps | Informed |
|---|---|---|---|
| Refine stories and acceptance criteria so that they are testable | Product owner with developers | Quality assistant | Team |
| Product and project risk analysis | Whole team | Quality assistant facilitates | Stakeholders |
| Component tests and component integration tests | Developers | Quality assistant reviews and coaches | Team |
| Story-level functional tests and examples | Developers and quality assistant together | Product owner | Team |
| Exploratory sessions | Any team member with a charter | Quality assistant | Team |
| Maintenance of automated tests and pipeline checks | Team (shared) | Service group where one exists | Team |
| Non-functional tests | Team or service group by skill | Specialists | Stakeholders |
| Test environments and test data | Team or service group | Operations | Team |
| Defect triage and reporting | Team | Quality assistant | Stakeholders |
| Metrics and improvement | Team | Quality assistant facilitates | Stakeholders |

## 3. Formal and holistic testing (AT-1.3.1, comparison is a practice note)

The syllabus asks for a comparison of the benefits and drawbacks of formal testing and holistic testing. Use the table to reason about the mix; check the wording against the syllabus before quoting it.

| | Formal testing | Holistic testing |
|---|---|---|
| Idea | Planned, documented tests with defined test cases, coverage and evidence | Testing across the whole lifecycle by the whole team, using many practices and quality aspects |
| Benefits | Repeatability, traceability, auditable evidence | Early feedback, shared ownership, adaptability |
| Drawbacks | Cost of preparation and maintenance; slower reaction to change | Needs skills and discipline; evidence is harder to show without extra effort |
| Fits | Regulated or safety-related parts; stable, rule-heavy functions | Fast-changing features; discovery of unknown risks |

## 4. Organisational test strategy (ATLAS-4.1.2)

- Test strategies exist at organisational, product and operational level. The organisational level is the focus here.
- Value-driven organisations can reuse elements of existing strategies. Consultative, regression-averse and model-based approaches are particularly relevant.
- Take inspiration from the Definition of Done of agile teams: the strategy can name the elements all teams must include in their Definition of Done as a minimum.
- The strategy should be lightweight, user-friendly and a living artefact. Interested stakeholders develop and adapt it together in a community of practice.
- Implementation means checking that the strategy helps the organisation deliver its business and technical strategies [ATLAS-4.1.2, ATLAS-4.1.3].

Suggested contents (practice note): purpose and quality principles; who owns what; the minimum quality elements for Ready and Done; expected test levels and automation; shared metrics; services available to teams; how teams may deviate and how they report it; review cadence; owner (the community of practice).

## 5. Quality minimum for Definition of Ready and Definition of Done (practice note)

| Definition of Ready (for a story, before work starts) | Definition of Done (for an increment) |
|---|---|
| Acceptance criteria exist and are testable | Acceptance criteria met, shown by passed tests |
| Risks and dependencies identified | Automated tests for the new behaviour added to the pipeline and passing |
| Test data and environment needs known | Exploratory session held for changed areas, findings handled |
| Non-functional needs stated where relevant | Relevant non-functional checks done, results recorded |
| Examples agreed with the product owner | No known critical defects open; open defects accepted by the product owner |
| Size small enough to finish within an iteration | Documentation and monitoring needs addressed |

Teams can add elements; they cannot remove those the organisation requires.

## 6. Agile test leadership by level (ATLAS-4.2.1)

An agile test leader can act on each level of the strategy:

| Level | Typical contribution |
|---|---|
| Operational (inside teams) | Coach the teams in techniques, tooling, measurement, estimating test work, risk-based testing, pairing, peer review, test-first working and designing for testability |
| Between team and organisation (several teams) | Lead the testing community of practice; help teams find waste with value stream mapping; help teams express product quality in their Definition of Ready and Definition of Done; teach systems thinking to reduce local optimisation; facilitate multi-team retrospectives and improvement |
| Organisational | Help teams improve their quality capabilities continuously; provide testing and quality expertise by leading a specialised service group; balance decentralised and centralised testing |

The leader's task at scale is to analyse how the role fits the scaling framework in use [ATLAS-4.2.1]. The move from traditional test management is a move from control to support: representing testing in the organisation and being an escalation point for impediments [CT-ATLaS 4.2.2].

## 7. Stream-aligned teams and specialised service teams (ATLAS-5.1.5)

Decide for each test activity where it lives. Criteria (practice note):

| Put it in the stream-aligned team when | Put it in a service team when |
|---|---|
| It is needed on every change and feedback must be fast | It needs scarce skills or costly infrastructure |
| It concerns the team's own product behaviour | It spans several teams or products |
| The team can maintain it | Several teams share the same need |

Typical service-team work: refactoring a test automation framework, integrating tests into CI/CD, managing test infrastructure and tools, end-to-end and non-functional testing [CT-ATLaS 4.2.1]. A service team supports with a defined interface (what it offers, how to request it, response times) and is measured by the benefit teams get, not by control (practice note). Use quality assistance to structure difficult test activities so that they fit business agility [ATLAS-5.1.4].

## 8. Coordination and transparency (ATLAS-5.1.2, ATLAS-5.1.3)

Practices that coordinate test efforts across agile and non-agile teams (practice note): shared definitions of terms and of done; a visible board of cross-team dependencies; joint planning of integration and end-to-end test windows; a calendar for shared test environments; aligned release timing; one way of reporting defects across teams; regular cross-team retrospectives.

Challenges specific to testing at scale [ATLAS-5.1.1] include (practice note): late integration, duplicated or conflicting tests across teams, shared environments and data, unclear ownership of end-to-end flows, and uneven skills.

Metrics that give stakeholders transparency [ATLAS-5.1.3] combine test measures and flow measures (examples are practice notes):

- Test: automated test health (pass rate, flakiness), defect trends, escaped defects, coverage against agreed criteria.
- Flow: lead time, cycle time, work in progress, throughput, time blocked.
- Rules: define each metric once; publish them where all can see; compare a team with its own past, not with other teams.

## 9. Anti-patterns

Avoid behaviour that undermines self-organising, responsible teams, such as command-and-control management [CT-ATLaS 4.2.2]. Further examples (practice note): testing as an approval gate at the end of every iteration; a separate test team that receives finished work; central rules copied to all teams regardless of context; rankings of teams by metrics.
