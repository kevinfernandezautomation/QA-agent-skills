# Test approach, objectives and criteria

Use this file in **Workflow Steps 4, 5 and 6** to choose and justify a test approach, to place test levels and test types, to write SMART test objectives and to draft entry and exit criteria. Citations in brackets name the syllabus learning objective or section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

Sections: 1 Context factors · 2 Approach choices · 3 Levels and types with quadrants and pyramid · 4 SMART objectives · 5 Entry criteria · 6 Exit criteria · 7 Prioritisation

---

## 1. Context factors that drive the approach (CTAL-TM 1.4.2, TM-1.4.2)

Analyse the organisational test strategy together with the project context before choosing an approach. For each factor write one line: the fact, then its consequence for the plan.

| Factor | Question | Example consequence (practice note) |
|---|---|---|
| Domain | Which domain, with which regulations, standards and practices? They can change the rigour of testing, the documentation and its level of detail | Regulated domain: traceable, documented tests and formal acceptance |
| Technology and architecture | What is built with what, and how is it deployed? | Many interfaces: more integration testing and simulators |
| Development environment | What build and release tooling exists? | Continuous integration available: automate the fast levels there |
| Staff and skills | How many testers, with what domain and technical skill? | Few domain experts: limit reliance on experience-based testing |
| Tools | Which tools and how many licences are available? | Few licences: schedule tool use or share it |
| SDLC | Sequential, iterative, hybrid? | Iterative: plan per release and iteration [TM-1.2.4] |
| Product risk | Where is failure most costly? [FL-5.2.3] | High risk: stronger coverage, more independence |
| Time and budget | What is fixed? | Tight: prioritise by risk, automate regression |

## 2. Approach choices (TM-1.4.1)

The syllabus asks for the typical choices of a test approach to be explained. The short descriptions below are practice-note summaries; use the glossary meaning of the terms. An approach is normally a blend, so state which part of the product each choice governs.

| Approach | Core idea | Fits when |
|---|---|---|
| Analytical | Test effort is directed by an analysis of a factor such as risk or requirements | Risk or requirements information is available and trusted |
| Model-based | Tests are derived from a model of the required behaviour | Behaviour is well modelled, for example states or processes |
| Methodical | A fixed set of checks, such as a checklist or a standard set of test types, is applied | Similar products are tested repeatedly |
| Process-compliant | Testing follows an externally set process, standard or rule set | A regulation, contract or standard prescribes the process |
| Reactive | Tests respond to the product as it is found, with little up-front design | Specification is thin, or exploratory learning is needed |
| Consultative | Tests are directed by advice or input from experts or users | Domain experts or users know best where failures matter |
| Regression-averse | Heavy reuse and automation protect existing behaviour | The product changes often and existing behaviour must stay stable |

For each chosen approach the plan states: the reason from the context factors; the test levels and test types where it applies; what it needs (skills, tools, data); and its main weakness and how it is covered by another choice (practice note).

## 3. Levels and types with quadrants and pyramid

### Testing quadrants (FL-5.1.7)

Two viewpoints define the quadrants: tests face the business or the technology, and tests support the team (guide development) or critique the product (measure behaviour against expectations).

| Quadrant | Focus | Typical tests |
|---|---|---|
| Q1 | Technology facing, supports the team | Component tests and component integration tests; automated and run in continuous integration |
| Q2 | Business facing, supports the team | Functional tests, examples, user story tests, prototypes of the user experience, API tests, simulations |
| Q3 | Business facing, critiques the product | Exploratory testing, usability testing, user acceptance testing |
| Q4 | Technology facing, critiques the product | Smoke tests and non-functional tests other than usability |

Use the quadrants to check that the plan is not lopsided and to explain test types to developers and business people alike. Some quadrants are more relevant to some levels than to others [FL-5.1.7].

### Test pyramid (FL-5.1.6)

The pyramid shows groups of tests in layers; the higher the layer, the lower the granularity and isolation of its tests. The bottom layers hold small, isolated, fast tests, so many are needed for reasonable coverage; the top layer holds a few complex, high-level end-to-end tests, which are generally slower [FL-5.1.6]. Plan the mix with that shape in mind and give a reason where the plan departs from it (practice note).

### Placing levels and types

For each test level list the test types (with quadrant), the responsible role, the degree of automation and the environment. Compare what is managed at each level and for each type [TM-1.2.5, TM-1.2.6]. Product risk analysis can increase thoroughness and scope for some levels and types and reduce it for others [FL-5.2.3].

## 4. SMART test objectives and exit criteria (TM-1.4.3)

Each objective is Specific (one outcome, one area), Measurable (a number, a yes/no condition), Achievable (within resources), Relevant (to a stakeholder decision) and Time-bound (milestone or date).

| Vague | SMART (illustration, practice note) |
|---|---|
| "Test the payment feature well" | "By the end of iteration 4, every acceptance criterion of the payment stories is covered by a passed test; no open defect of the highest severity" |
| "Enough performance testing" | "Before release candidate 1, the agreed response time target is met for 95 % of requests at the expected peak load, measured over a one-hour run" |
| "Good regression coverage" | "By code freeze, 100 % of the tests selected for the changed components are run; at least 90 % of the selected set is automated" |

If a criterion cannot be made measurable, state what evidence the stakeholder will accept (practice note).

## 5. Entry criteria (FL-5.1.3)

Entry criteria are the preconditions for starting an activity. If they are not met, the activity is likely to be harder, slower, more costly and riskier. Typical groups:

- **Resources:** people, tools, environments, test data, budget, time.
- **Testware:** test basis, testable requirements or user stories, test cases.
- **Initial quality of the test object:** for example, all smoke tests have passed.

Checklist (practice note): every entry criterion can be checked yes or no on a named date; the owner of the thing it checks is named; the plan says what happens if it is not met (start with a risk note, delay, or negotiate).

In agile teams, entry criteria that a user story must fulfil before development and/or testing starts form the Definition of Ready [FL-5.1.3].

## 6. Exit criteria (FL-5.1.3)

Exit criteria define what must be achieved to declare an activity complete. They differ per test level and per test objective.

| Kind | Examples |
|---|---|
| Measures of thoroughness | Coverage achieved (requirements, risk, code), number of unresolved defects, defect density, number of failed test cases |
| Yes/no criteria | Planned tests executed, static testing performed, all defects found are reported, regression tests are automated |
| Time or budget | Running out of time or budget is also a valid reason to stop, but the plan requires a residual-risk statement when that happens (practice note) |

In agile teams, the exit criteria for a releasable item are the team's objective metrics, called the Definition of Done [FL-5.1.3].

Checklist (practice note): each thoroughness criterion has a measure, a threshold, a data source and an owner; criteria are consistent with the risk level (higher risk, stronger coverage); criteria do not conflict with each other; the plan says who evaluates them and how a deviation is decided.

## 7. Prioritisation of test cases (FL-5.1.5)

- Risk-based: tests that cover the highest risks run first.
- Coverage-based: tests achieving the highest coverage run first. In the additional coverage variant, each next test is the one that adds the most coverage not yet achieved.
- Requirements-based: order follows the priorities stakeholders gave to the requirements traced to the tests.
- In every case a test that others depend on may have to run before a test of higher priority (practice note).
- Illustration (practice note): tests T1 covers items {a, b, c}, T2 covers {c, d}, T3 covers {e}. By highest coverage the order starts with T1; by additional coverage it continues with T2 or T3 depending on how many new items each adds (T2 adds {d}, T3 adds {e}: a tie, so break it by risk).
