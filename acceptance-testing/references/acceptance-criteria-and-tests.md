# Acceptance criteria, acceptance tests, exploratory and beta testing

Read this during Steps 2, 3, 5 and 6 of the workflow. Sources: ISTQB CT-AcT v1.0 (2019) sections 1.1 to 1.2, 2.1 to 2.3; ISTQB CTFL v4.0.1 sections 4.5.1 to 4.5.3. Statements marked "(practice note)" are additions beyond the syllabi.

## 1. From goal to test — CT-AcT 1.1, ACT-1.1.1, ACT-1.1.2

| Level | Question it answers | Typical owner | Example (neutral) |
|---|---|---|---|
| Business goal | Why does the organization act? | Business sponsor | Shorten the time to approve a request |
| Business need | What must change to reach the goal? | Business analyst | Requests below a value limit are approved automatically |
| Requirement or user story | What must the solution do? | Business analyst, product owner | As an approver, I want small requests approved automatically, so that I only see large ones |
| Acceptance criterion | Under which conditions is the requirement accepted? | Business analyst with tester | A request of 200 or less is approved without human action |
| Acceptance test | How is each criterion verified? | Tester with business analyst | Submit a request of 200 and observe status "approved" and no approval task |

Acceptance criteria are the test conditions, they say what to test and contain no procedure. Acceptance tests derived from them say how to verify [ACT-1.1.2].

## 2. Checking the requirement before writing criteria — ACT-1.1.3

If the requirement is vague, testers fill the gaps with assumptions, the tests may be invalid, and rework or false confidence follows [ACT-1.1.3]. The checks in the table are a practice note. Check each requirement; record every failed check as a requirement defect RD-n or a question.

| Check | Question | If it fails |
|---|---|---|
| Clear | Does it have only one reasonable reading? | Question to the business analyst; do not choose a reading silently |
| Complete | Are inputs, conditions, outputs and exceptions stated? | Add questions; list the gap as a requirement defect |
| Consistent | Does it contradict another requirement or a rule? | Requirement defect with both sources |
| Measurable | Can a result be observed and compared with a stated value? | Ask for a value; propose one as an assumption (practice note) |
| Testable | Could a stakeholder say how to check it? | For a story: apply INVEST, especially "testable" and "small" [FL-4.5.1] |
| Valuable | Is the business need behind it known? | Trace to a need or goal; ask if none is known |

## 3. Good practices for acceptance criteria — ACT-2.1.1, CT-AcT 2.1

| Practice | Test (practice note) | Weak example | Better example |
|---|---|---|---|
| Precise | One reading only; terms from the glossary | "Requests are processed quickly" | "A request is shown as processed within 5 seconds of submission, for 95% of requests" |
| Measurable | Has an observable true/false outcome | "The form is easy to use" | "A new user completes the form without help in under 3 minutes in a usability session with 5 users" |
| Concise | One condition per criterion | One long sentence with several "and" | Split into numbered criteria |
| What, not how | No technical solution details | "The approval table is stored in column X" | "The approval decision can be shown to an auditor afterwards" |
| Functional and non-functional | Quality characteristics covered | Only business functions | Add performance, usability, security criteria (see non-functional-acceptance.md) |
| Positive and negative | Includes what must not happen or be accepted | Only the happy path | Add the rejection and error cases |
| Reviewed | Walkthrough or similar with business analyst, tester, developer | Written by one person | Record who reviewed and what changed |

## 4. Formats — FL-4.5.2

| Format | Use when | Shape |
|---|---|---|
| Scenario-oriented | Behavior depends on a sequence of events or a state | Given a situation, when an action, then a result |
| Rule-oriented | A set of conditions or an input-output mapping | A verification list, or a table with inputs and expected outputs |
| Custom | The team has its own format | Allowed if every criterion stays well-defined and unambiguous |

Pick one format per requirement unless the content really needs both. In rule tables, one row per distinct combination.

Example, rule-oriented (neutral):

| AC | Request value | Customer type | Expected approval |
|---|---|---|---|
| AC-3 | 200 or less | any | automatic |
| AC-4 | above 200 | standard | by an approver |
| AC-5 | above 200 | premium | automatic up to 1000, above that by an approver |

## 5. Deriving acceptance tests from criteria

1. **Select techniques** by the shape of the criterion: equivalence partitioning and boundary value analysis for ranges, decision tables for rule combinations, state ideas for status changes, process paths for flows [ACT-2.2.1, CTFL 4.2]. For the details of the techniques use **test-design**.
2. **Order**: positive tests first (the sequence of activities when everything goes as expected), then negative tests, then non-functional characteristics such as performance efficiency and usability [FL-4.5.3].
3. **Scope**: the tests together must cover all characteristics of the story or requirement and nothing beyond it, although criteria can detail some of its content; no two tests describe the same characteristic [FL-4.5.3].
4. **Language**: write tests the stakeholders can read, with the preconditions, inputs and expected results in natural language [FL-4.5.3].
5. **Given/When/Then** is an optional wording for tests [ACT-2.2.2]. Given sets the test object into a state, When is an action on the system, Then is what can be observed. The test speaks of user actions and not interface elements. The structure can be parsed for automation. Use the rules of **bdd-scenarios** for details.
6. **Trace**: record the criterion each test verifies. Keep traceability between requirement or story and the tests [ACT-2.2.1].
7. **Data**: choose concrete data from the real business domain, but synthetic or anonymised; never real personal data (practice note).

Test template (practice note):

| Field | Content |
|---|---|
| ID, title | AT-n, the objective in business words |
| Traces | AC-n, requirement, model item, risk |
| Priority | From risk or business priority |
| Preconditions / Given | State, data, user role |
| Action / When | What the user does |
| Expected / Then | Observable result; for negative tests, the rejection and the unchanged state |
| Verification | How the result is observed (screen, report, record, message) |

## 6. Acceptance test levels of approach — ACT-2.2.1

| Approach | Basis | Use for |
|---|---|---|
| Requirements-based | Acceptance criteria per requirement or story | Every requirement; the default |
| Business process-based, possibly with decision tables | Process and rule models | End-to-end business flows and rules |
| Risk-based | Risk types and levels | Choose priority and thoroughness |
| Experience-based | Knowledge and intuition of testers | Gaps the criteria do not show |
| Model-based | Graphical or textual models | Generated tests from a model |

## 7. Exploratory testing in acceptance — ACT-2.3.1

- It is an experience-based technique without detailed predefined procedures. Within one uninterrupted session the tester learns the product, designs tests, performs them and interprets results.
- Testers are domain experts: familiar with user needs, requirements and business processes, but not necessarily with the product.
- Prepare a charter beforehand, possibly with the business analyst: purpose, target, scope, test setup, duration and possible tactics such as the type of user to simulate. Time-box the session. Work in pairs or as a team where possible.
- In an iterative lifecycle, product owners or testers can run sessions within the iteration for the stories assigned to it.
- Use it to complement the formal techniques and to get early feedback on new features before methodical tests start.

Charter template (practice note):

| Field | Content |
|---|---|
| Mission | Explore <target> with <tactic> to discover <information> |
| Scope and out of scope | Features, rules and data in focus |
| Setup | Environment, data, user roles |
| Time box | Duration of the session |
| Notes and findings | Questions, defects, new test ideas |

## 8. Beta testing — ACT-2.3.2

- A form of acceptance testing often used for off-the-shelf software and for software offered as a service, to get feedback from the market after in-house testing.
- Performed by potential or existing users at their own location, usually without predefined procedures or charter, and with little documentation apart from the findings.
- Strength: real configurations and real business context, which can reveal defects that escaped earlier and spare costly hotfixes or recalls.
- Limits: it is not systematic or measurable, does not guarantee that each requirement or story is covered, and happens late. Acceptance testing must therefore not be limited to beta testing; tests based on acceptance criteria serve early testing.
