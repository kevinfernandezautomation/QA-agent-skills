# Context factors and the quadrant strategy map

Use this file in **Workflow Steps 2, 4 and 5** to turn the context into a strategy structured by the testing quadrants. Citations in brackets name the syllabus learning objective or section a statement is based on. Content marked "(practice note)" goes beyond the syllabi, including the quadrant summary, which restates a widely used model.

Sections: 1 Context factors · 2 Quadrant model · 3 Balance · 4 During and after the iteration · 5 End-to-end testing · 6 Regression approaches · 7 Production feedback · 8 Review triggers

---

## 1. Context factors and their consequences (CTAL-AT 3.1.2)

A project test strategy is shaped by contextual factors. Each factor affects which techniques, levels, approaches and test types are placed in which quadrant. Write one line per factor: the fact, then the consequence.

| Factor | Questions | Consequence for the strategy |
|---|---|---|
| Domain complexity and business criticality | How complex is the domain? What does a failure cost? Are there legal or safety implications (finance, healthcare, aviation)? | Foundation of the strategy. Legal or safety implications raise the weight of Q2 and Q4, where traceable, structured methods give auditable evidence of compliance and coverage, including non-functional testing such as performance, security, compatibility and reliability |
| Organisational structure and team composition | Are testers embedded in teams or in a separate group? How many teams? Which skills exist? | Decides who performs which quadrant activities and what coaching is needed (practice note) |
| Delivery frequency and release strategy | How often is the product released? Is delivery continuous? | The more dynamic and continuous the delivery, the more often the strategy must be re-examined and the more the repeatable checks must be automated |
| Culture | Does the organisation value adaptive learning and experimentation? | Such a culture supports exploratory and user acceptance testing (Q3) and simulations (Q2) |
| Customer feedback and production observability | Can usage and failures in production be observed? Is there a way to experiment with users? | Production practices extend Q3 and Q4 and shorten feedback loops (see section 7) |

Also record, as assumptions where unknown (practice note): regulatory approval gates, third-party components, hardware dependencies, and data protection limits on test data.

## 2. Quadrant model (practice note)

The quadrants combine two viewpoints: tests face the business or the technology, and tests support the team or critique the product. Use the model to place tests, not to forbid combinations.

| Quadrant | Viewpoint | Typical tests | Typical timing | Typical automation |
|---|---|---|---|---|
| Q1 | Technology facing, supports the team | Component tests, component integration tests | In the iteration, on every change | Automated, in continuous integration |
| Q2 | Business facing, supports the team | Functional and story tests, examples, API tests, user experience prototypes, simulations | In the iteration, as stories are developed | Mostly automated; examples written before development |
| Q3 | Business facing, critiques the product | Exploratory testing, usability testing, user acceptance testing | In the iteration and before release | Mostly manual and exploratory |
| Q4 | Technology facing, critiques the product | Smoke tests and non-functional tests such as performance, security, reliability, compatibility | In the iteration for early checks; heavier runs before release or continuously | Tool supported, scheduled in the pipeline |

For each quadrant write: what is tested, with which techniques, by whom, when, how (automated, manual, exploratory), and what evidence enters the Definition of Done. If a quadrant has nothing, say why (for example "no user interface, so usability testing does not apply").

## 3. Balance (CTAL-AT 3.1.2)

- Q1 and Q2 typically ensure repeatability and confidence; Q3 and Q4 foster innovation and learning.
- As product and context evolve, the strategy shifts its focus across the quadrants and rebalances the mix of scripted and unscripted testing and of manual and automated testing.

Signs of imbalance (practice note):

| Symptom | Likely gap |
|---|---|
| Many automated unit tests, users still report unexpected behaviour | Too little Q3: no exploratory or acceptance testing |
| Strong exploratory testing, regressions reach production | Too little Q1/Q2 automation |
| Performance or security problems found only at release | Q4 started too late |
| Every check is end-to-end | Pyramid inverted: push checks down to Q1/Q2 |
| Automated checks pass but nobody knows what they cover | No evidence or coverage reporting in the Definition of Done |

## 4. During and after the iteration (AT-1.1.1, split is a practice note)

The syllabus asks for a comparison of the test types performed during and after an iteration. A starting split:

| Normally during the iteration | Normally after the iteration or in a separate stage |
|---|---|
| Component and component integration tests; story and API tests; exploratory sessions on finished stories; early non-functional checks (response of new features, basic security checks) | End-to-end tests across teams or systems; full-scale performance and security testing; user acceptance testing with real users; compatibility on many configurations |

Move a test type into the iteration when environments, data and automation allow it. Keep it after the iteration only for a stated reason (shared environment, cost, need for a stable integrated build). Record each case where "after" is a default and not a necessity.

## 5. End-to-end testing (AT-1.2.1, guidance is a practice note)

Decide and record when end-to-end tests run: the business flows that justify them (flows that cross teams or systems), the stage of the pipeline or the release step at which they run, who owns them, and which lower-level checks make most of them unnecessary. Keep their number small and their purpose clear; a failing end-to-end test should be traced to a lower-level gap and closed there.

## 6. Regression approaches (AT-1.4.1, options are practice notes)

Record the regression approach, the reason, and the cost. Typical options:

- Run the complete automated regression suite on every integration or nightly (fits frequent delivery and a fast suite).
- Select regression tests by impact analysis or risk for each change (fits slower suites or limited environments).
- Run a small smoke set on every change and the broader suite before release.
- Add exploratory regression sessions around changed areas.

Whatever is chosen, define how the suite is maintained and who is responsible for failing tests. Use regression-testing for the selection technique in detail.

## 7. Production feedback (CTAL-AT 3.1.2)

Practices such as A/B experiments, telemetry on how customers use the product and analysis of failure patterns keep validating, once the product is live, that it delivers value and tolerates faults. They carry Q3 and Q4 into production environments and shorten feedback loops. Strategy decisions to record (practice note): which signals are collected and how they flow back to the team; which experiments are allowed and who approves them; consent and data protection; how much exposure an experiment may have; how a change is rolled back.

## 8. Review triggers (CTAL-AT 3.1.2, list is a practice note)

The strategy should be revisited periodically, for example from retrospective outcomes. Add explicit triggers: a change of delivery model or release frequency; a significant production incident; a new team structure or a new team joining; a change in criticality or regulation; a new technology; metrics that show an area drifting; the end of an agreed experiment period.
