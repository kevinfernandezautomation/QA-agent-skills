---
name: acceptance-testing
description: Writes measurable acceptance criteria and derives acceptance tests from user stories, requirements, business processes and business rules, including non-functional criteria for usability, performance and security, and plans collaborative acceptance testing between business analysts, testers and business representatives. Covers criteria formats, simple process and decision-table models as test basis with path and decision coverage, exploratory and beta testing, defect impact analysis, reporting to business stakeholders and the release decision. Use when asked to "write acceptance criteria", "acceptance tests", "UAT plan", "user acceptance testing", "business process tests", "non-functional acceptance criteria", "acceptance test report" or "can we accept this release". Does not design technique-level test sets in depth; use test-design for that.
metadata:
  title: "Acceptance Testing"
  activity: "Agile & DevOps"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CT-AcT v1.0 (2019); ISTQB CTFL v4.0.1"
  glossary: "ISTQB Glossary terminology"
  summary: "Writes acceptance criteria and tests from business processes and rules, including non-functional ones, and plans collaborative acceptance."
---
# Acceptance Testing

Turn requirements or user stories into acceptance criteria that are measurable, derive acceptance tests from those criteria and from business process and business rule models, add the non-functional criteria that decide whether users will accept the product, and plan how business analysts, testers and business representatives test and decide together. Acceptance testing focuses on validation and on showing that the system is ready for deployment and fulfils the business needs of its users [FL-2.2.1].

Citations in square brackets name the syllabus learning objective or section a statement is based on, for example [ACT-2.1.1]. Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- A user asks for acceptance criteria, acceptance tests, a user acceptance test plan, an acceptance test report or a go/no-go view for a requirement, a story, a release or a business process.
- Stories or requirements exist and the business wants to know what "acceptable" will mean, including performance, usability or security expectations.
- A business process or a set of business rules (approvals, pricing, eligibility) has to be validated end to end.
- Business analysts, testers and users must agree who does what in acceptance testing, how results are reported and how the release decision is made.

## When not to use

- The need is only Given/When/Then scenarios and examples for a story, written with the team → use **bdd-scenarios**.
- The need is a model-driven generation of tests with explicit selection criteria and generated tests → use **model-based-testing**; this skill only uses simple process and rule models as a test basis.
- The test basis itself must be reviewed for defects → use **test-analysis**. Here the quality of the requirements is only checked as far as it affects the criteria.
- The need is a detailed technique-based test design (partitions, boundaries, state sequences) → use **test-design**.
- The need is a specialist plan or design for performance, usability or security testing → use **performance-testing**, **usability-testing** or **security-test-planning**; this skill defines the acceptance criteria and high-level tests only.
- A failure must be written up as a defect → use **defect-reporting**.

## Inputs

Required: at least one requirement, user story or business process description.

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Business goals and needs behind the requirements | Steps 1, 5 | Infer the goal from the requirement and mark it "inferred" |
| Existing acceptance criteria | Steps 2, 3 | Write proposed criteria in Step 3 |
| Business process descriptions, rules, decision tables, policies | Steps 4, 6 | Derive rules from the wording and list each as an assumption |
| Stakeholders and their roles (business analyst, product owner, users, operations) | Steps 8, 9 | Use generic roles and mark them "to be confirmed" |
| Risk information (business risks, priorities) | Steps 5, 6 | Assume medium; high where failure causes financial loss, harm or non-compliance |
| Acceptance form (user, operational, contractual, regulatory, alpha, beta) | Steps 1, 5, 9 | User acceptance in the business environment |
| Non-functional requirements, quality targets | Step 7 | Raise a question per missing target; propose a measurable value as an assumption |
| Release model (sequential or iterative) | Steps 3, 8 | Assume iterative with criteria written at refinement |

Never stall on missing information (practice note). Record each gap as an assumption (A-n) or, when the answer would change a criterion or a test, as a question (Q-n) for the business analyst. Do not guess business rules and present them as agreed.

If the agent can execute tests against a running system, it runs the acceptance tests and reports results per criterion. If it can only design, it delivers criteria, tests and the plan and states that nothing was executed.

## Workflow

### 1. Establish the business context and the acceptance scope

- Trace each requirement or user story to the business need and goal it serves; requirements describe at different levels of abstraction what the business wants to achieve [ACT-1.1.1].
- Name the acceptance form in scope: user acceptance, operational, contractual, regulatory, alpha or beta [FL-2.2.1]. Name who the intended users are, because acceptance testing is best done by them [FL-2.2.1].
- List the stakeholders and the roles that will take part (business analyst, product owner, tester, developer, business representative, operations). Business analysts and testers work on complementary activities and should start acceptance criteria and tests together [ACT-1.1.2, ACT-1.2.1].

### 2. Check the quality of the requirements

- Vague or ambiguous requirements make testers guess what stakeholders expect, so the acceptance tests become flawed and cost rework [ACT-1.1.3]. For each requirement, check whether it is clear, consistent and testable (for user stories use INVEST) and record each ambiguity as a question or a requirement defect (RD-n) [ACT-1.1.3].
- Resolve ambiguities with the business analyst and state the assumptions you rely on; do not write criteria on top of a guess.
- In an iterative lifecycle, create criteria and tests during refinement, so that early testing is applied through test design as part of requirements definition [ACT-1.2.3].

### 3. Write the acceptance criteria

- Acceptance criteria are measurable statements that are either true or false for the implemented requirement. They are the test conditions that say what to test; they do not contain test procedures [ACT-1.1.2].
- Follow the good practices [ACT-2.1.1]: precise, measurable and concise; stating what is to be achieved, not how; covering non-functional as well as functional requirements; reviewed with walkthroughs, technical reviews or planning meetings. The checklist in references/acceptance-criteria-and-tests.md section 2 makes this checkable.
- Choose a format: scenario-oriented (Given/When/Then), rule-oriented (verification list, input-output table) or another well-defined and unambiguous one [FL-4.5.2]. Describe both positive and negative cases [FL-4.5.2].
- Give each criterion an ID and a link to its requirement, and mark the non-functional ones with their quality characteristic. Write the criteria together with the business analyst [ACT-2.1.1].

### 4. Model business processes and rules where they help

- Use a model when the requirement is a process with alternative paths or a rule set with many conditions. A process model shows tasks, alternative paths and events; rules define the decisions [CT-AcT 3.1]. Notations for these are the standard process notation (BPMN) and decision notation (DMN) [ACT-3.1.1].
- Keep the model simple, fewer than twenty elements, structured in sub-processes when needed [ACT-3.1.1, ACT-3.3.1]. Model only what is to be tested; partial models are acceptable. Use decision tables for rule-based processes [ACT-3.3.1].
- Annotate elements with links to stories, requirements, risks and priorities, and have the business analyst and tester build and review the model together [ACT-3.3.1]. See references/process-and-rule-models.md for element types and a worked example.
- If neither processes nor rules matter for the requirement, skip this step and say so.

### 5. Select the acceptance test approach and coverage

- Requirements-based: derive tests from the criteria using black-box techniques such as equivalence partitioning and boundary value analysis [ACT-2.2.1, FL-4.2.1, FL-4.2.2]. Add business process-based testing, possibly combined with decision table testing [ACT-2.2.1, FL-4.2.3], risk-based testing, experience-based testing and model-based testing where they fit [ACT-2.2.1].
- Use exploratory testing as a complement to the formal techniques, for rapid feedback on new features before methodical testing [ACT-2.3.1]. Do not rely on beta testing alone: it is not systematic or measurable, gives no guarantee that every requirement is covered and comes late [ACT-2.3.2].
- For models, agree with the business analyst on the coverage items that must be fully covered [CT-AcT 3.2]. Name the criteria per area, for example all decisions of the rule tables and all paths of the main scenario but one path per alternative scenario.
- Manage traceability between requirement or story, criterion and test case from the start [ACT-2.2.1].

### 6. Derive the acceptance tests

- Derive tests from the criteria [ACT-1.1.2]. Typical order: positive tests first, then negative tests, then non-functional ones; cover everything in the story and nothing beyond it, and do not let two tests describe the same characteristic [FL-4.5.3].
- From a process model, choose test cases that cover the agreed items: annotated stories, requirements and risks, decisions in the decision tables, user scenarios as paths, or all paths (usually without loops). Full coverage means every occurrence of the item in the model is covered at least once [ACT-3.2.1].
- Where Given/When/Then is used, phrase each test in terms of user actions on the system, not interface elements: the Given block sets the starting situation, the When block holds the action and the Then block holds the observable result [ACT-2.2.2].
- Make every test understandable for stakeholders and give it concrete data, the expected result and the criterion it verifies [FL-4.5.3]. Business analysts help with test data for business-related tests [CT-AcT 1.2.1].
- Where models and tests are kept in step, they can be used as living documentation and to select regression tests when requirements change [ACT-3.3.2].

### 7. Add the non-functional acceptance criteria and tests

- Decide which quality characteristics matter in this context and how they rank; an acceptance test strategy defines this selection and priority [ACT-4.1.1]. Consider the quality-in-use characteristics for the user's experience [ACT-4.1.2]. Use references/non-functional-acceptance.md.
- Usability and user experience: relate usage scenarios to the four pillars (users, tasks, context, competition) [ACT-4.2.1] and choose how to test: checklists, expert reviews, think-aloud walkthroughs, biometrics-based evaluations, analysis of usage logs [ACT-4.2.2].
- Performance efficiency: give objective, measurable criteria seen from three perspectives, user, business and technical, and define high-level tests (workload, response time, resource use) accordingly [ACT-4.3.1, ACT-4.3.2].
- Security: assess the value of the information at risk, define measurable criteria (for example authentication, authorization, input sanitization, cryptography, privacy) and high-level tests with context, main steps and expected results; some of them need specialist security testers [ACT-4.4.1].
- Hand the detailed test design to the specialist skills named in "When not to use".

### 8. Plan collaborative acceptance testing

- Assign roles for each activity: who writes criteria, builds models, designs tests, prepares data, executes, analyses defects, reports and decides. Business analysts and testers should cooperate in all of them, plan tests together on the basis of risk analysis and cross-train each other [ACT-1.2.2].
- Plan the collaboration itself and apply the social and communication skills it needs: getting to know each other, open communication in an atmosphere of trust, a shared view of the objectives and the steps to reach them, and defusing problems by positive communication or negotiation. Workshops, role playing and serious games are possible means [ACT-5.1.1].
- Plan quality assurance for the acceptance work: review of the criteria and of the tests, traceability among requirements, criteria, tests and defects, coverage analysis based on that traceability and review of test reports [ACT-5.2.3].
- For exploratory sessions, write a charter with purpose, target, scope, setup, duration and tactics, and time-box the session [ACT-2.3.1].
- List the tools that support the work (requirements or backlog management, process modeling, test management and automation, defect management) [ACT-5.3.1]. Add test data, environment and schedule needs (practice note).

### 9. Define defect analysis, reporting and the release decision

- Agree how a discrepancy between actual and expected outcome is analysed: the tester names the criterion that is not satisfied, the business analyst assesses the impact on the business process by following the paths and rules affected and assigns a business priority, and the decision is written into the defect report [ACT-5.2.1].
- Plan reporting for the business audience: progress, results and defects in business language, without technical detail, with metrics, and a test summary report that includes the impact of open defects and says whether the quality criteria were reached [ACT-5.2.2].
- State the decision options up front: release as it is, release with reservations (known defects with workarounds communicated, risky features excluded) or reject until critical defects are fixed and retested [ACT-5.2.2].
- Close traceability in both directions and report coverage of requirements, criteria and model items by executed and passed tests [ACT-5.2.3].

## Output format

One Markdown document per release, feature or business process, in this order.

```markdown
# Acceptance test pack — <release, feature or process>

## Summary
- Scope: <acceptance form, requirements or stories, users>
- Acceptance criteria: <n> (<n> functional, <n> non-functional)
- Models: <process model with n elements, decision tables n | none>
- Acceptance tests: <n> (<n> positive, <n> negative, <n> non-functional); exploratory charters: <n>
- Coverage: <criteria covered n of n; model items covered n of n; per criterion used>
- Requirement defects: <n>; assumptions: <n>; open questions: <n> (<n> blocking)
- Execution: <not executed | n passed, n failed, n not run>
- Status: AI-generated draft; business analysts and users must confirm criteria and tests

## 1. Business context and requirements
| ID | Requirement or story | Business need or goal | Quality issue (RD-n) |
|---|---|---|---|

## 2. Acceptance criteria
| AC | Requirement | Criterion (true or false statement) | Type | Measure or verification |
|---|---|---|---|---|

## 3. Business process and rule models
<element list, paths, decision table, coverage items; or "None, because ...">

## 4. Acceptance tests
### AT-1 <title that states the objective>
- Traces: AC-n · requirement · model item · priority
- Given / When / Then, or preconditions and steps: ...
- Test data: ...
- Expected result: ...

## 5. Non-functional acceptance criteria and tests
| AC | Characteristic | Measurable criterion | High-level test | Perspective (user, business, technical) |
|---|---|---|---|---|

## 6. Coverage and traceability
| Item type | Covered / identified | Not covered (reason) |
|---|---|---|

- AC-1: AT-1, AT-4

## 7. Collaboration, evaluation and reporting plan
- Roles: <activity: roles>
- Reviews and QA: <what, who, when>
- Exploratory sessions: <charters>
- Defect analysis: <steps and who>
- Report content and release decision rule: <...>
- Tools, data, environment: <...>

## 8. Requirement defects found
- RD-1 (<requirement>): <defect>. Effect: <on criteria or tests>

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap or RD-n>. Affects: <AC or AT>. Blocking: no
- **Q-1**: <question for the business analyst>. Affects: <AC or AT>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] Every criterion is a statement that can be true or false, is measurable, says what and not how, and traces to a requirement.
- [ ] Non-functional criteria exist where a quality characteristic matters, and each has a measurable value or an open question asking for one.
- [ ] Every acceptance test traces to at least one criterion; every criterion has at least one test, or a stated reason.
- [ ] Tests go from positive to negative to non-functional; none goes beyond the requirement; none repeats another's characteristic.
- [ ] Where a model is used, it has fewer than twenty elements, the coverage items are named and the coverage is reported as covered over identified.
- [ ] Business rules and decisions were taken from the business or are marked as assumptions; none is invented.
- [ ] Tests use concrete data and user-level language, not interface elements.
- [ ] Beta testing, if planned, is not the only acceptance activity.
- [ ] The plan names who does what, how defects are analysed for business impact and how the release decision is reached.
- [ ] Reports are written for business stakeholders, without technical detail.
- [ ] The Summary states honestly whether anything was executed.
- [ ] After the title line the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Business context and scope | CT-AcT 1.1.1, 1.2.1; CTFL 2.2.1 | ACT-1.1.1, ACT-1.1.2, ACT-1.2.1, FL-2.2.1 |
| 2 Requirement quality | CT-AcT 1.1.3, 1.2.3 | ACT-1.1.3, ACT-1.2.3 |
| 3 Acceptance criteria | CT-AcT 1.1.2, 2.1; CTFL 4.5.2 | ACT-1.1.2, ACT-2.1.1, FL-4.5.2 |
| 4 Process and rule models | CT-AcT 3.1, 3.3.1 | ACT-3.1.1, ACT-3.3.1 |
| 5 Approach and coverage | CT-AcT 2.2.1, 2.3, 3.2; CTFL 4.2 | ACT-2.2.1, ACT-2.3.1, ACT-2.3.2, ACT-3.2.1, FL-4.2.1, FL-4.2.2, FL-4.2.3 |
| 6 Deriving acceptance tests | CT-AcT 2.2.2, 3.2, 3.3.2; CTFL 4.5.3 | ACT-2.2.2, ACT-3.2.1, ACT-3.3.2, FL-4.5.3 |
| 7 Non-functional acceptance | CT-AcT 4.1–4.4 | ACT-4.1.1, ACT-4.1.2, ACT-4.2.1, ACT-4.2.2, ACT-4.3.1, ACT-4.3.2, ACT-4.4.1 |
| 8 Collaboration plan | CT-AcT 1.2.2, 2.3.1, 5.1, 5.2.3, 5.3 | ACT-1.2.2, ACT-2.3.1, ACT-5.1.1, ACT-5.2.3, ACT-5.3.1 |
| 9 Defect analysis, reporting, decision | CT-AcT 5.2.1–5.2.3 | ACT-5.2.1, ACT-5.2.2, ACT-5.2.3 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **bdd-scenarios**: use it to write the Given/When/Then scenarios for a story with the team, from example mapping to a feature file.
- **model-based-testing**: use it when the process or state model should drive the generation of tests with explicit test selection criteria.
- **test-design**: use it for the technique-level design of the tests behind a criterion, such as boundary values or decision table columns.
- **risk-based-testing**: use it to rank business risks and decide the thoroughness of acceptance testing.
- **defect-reporting**: use it after execution to turn a failed acceptance test into a defect report with business impact.

## References

Read a reference only when you reach the step named.

| File | Read when |
|---|---|
| references/acceptance-criteria-and-tests.md | Steps 2, 3, 5 and 6: requirement quality checks, the checklist and formats for acceptance criteria, deriving tests, exploratory and beta testing. |
| references/process-and-rule-models.md | Steps 4–6: building a simple process and decision model, naming coverage items, deriving tests from paths and decisions, with a worked example. |
| references/non-functional-acceptance.md | Step 7: quality characteristics, quality in use, and templates for usability, performance and security acceptance criteria and high-level tests. |
