---
name: model-based-testing
description: Builds a test model of a test object (workflow-based or state transition-based), checks its quality, chooses test selection criteria, generates and reviews test cases from the model, and plans test implementation, adaptation and maintenance for model-based testing (MBT). Covers model purpose and abstraction level, linking requirements to model elements, the six families of selection criteria, combining criteria, high-level and low-level test cases, offline and online execution, change impact and MBT metrics. Use when asked for "model-based testing", "MBT", "a test model", "generate tests from a model", "state machine tests", "workflow model tests", "test selection criteria" or "update the model after a change". Does not replace plain technique-based design of small data-only problems; use test-design.
metadata:
  title: "Model-Based Testing"
  activity: "Test analysis & design"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CT-MBT v1.1"
  glossary: "ISTQB Glossary terminology"
  summary: "Builds and checks a test model, chooses selection criteria, generates test cases and plans their implementation and upkeep."
---
# Model-Based Testing

Use a model of the test object, its environment or the tests themselves as the single source from which test cases are derived. Build a model that fits the test objectives, check it, apply explicit test selection criteria to obtain a meaningful subset of test cases, review what was generated, and prepare the cases for execution and for later change. Model-based testing (MBT) extends and supports the classic test techniques; it does not replace them [MBT-1.1.2].

Citations in square brackets name the syllabus learning objective or section a statement is based on, for example [MBT-3.1.1]. Statements marked "(practice note)" are practical guidance added beyond the syllabus. The syllabus defines two simplified modeling languages in an appendix that this skill does not reproduce; the model formats given here are text-based and generic (practice note).

## When to use

- A user asks for model-based testing, a test model, tests generated from a model, or "what do we need to model to test this".
- The test object has behavior that is easier to see in a model than in prose: a workflow with alternatives, or a state-dependent component, protocol or lifecycle.
- A set of tests must satisfy named coverage criteria on the model, such as every state, every transition or every path, and the choice of criteria must be explained.
- An existing model or test suite must be updated after a change in requirements, in the test object or in the test objectives.
- A team wants to judge whether MBT is worth introducing, with metrics and costs.

## When not to use

- The test problem is small, stable and data-only (ranges, combinations, one rule table) → use **test-design**; use **decision-table-testing** or **state-transition-testing** for those classic techniques alone.
- The main need is acceptance criteria and a collaborative acceptance test plan, with business process models as one input → use **acceptance-testing**.
- The test basis itself must be reviewed for defects first → use **test-analysis**.
- The need is the automation code, adaptation layer or framework architecture → use **test-automation-architecture**; this skill only specifies what the adaptation has to cover.
- AI-generated models or test cases need independent verification → use **ai-testware-review**.

## Inputs

Required: a test basis (requirements, user stories, specification, existing models or the system itself) and at least a rough statement of what the testing is for.

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Test objectives | Steps 1, 2, 5 | Propose them from the test basis and mark them "proposed" |
| Test level and test type | Steps 1, 2 | System level, functional |
| Requirements or user stories with IDs | Steps 3, 6, 7 | Assign IDs (REQ-n) to the elements of the test basis |
| Existing models (design, requirements, process) | Step 3 | Build a test model from the test basis |
| Modeling guidelines, tool and notation in use | Steps 3, 4 | Use the text-based formats of references/modeling-and-model-quality.md |
| Risk and priority information | Steps 3, 5 | Assume medium; high where failure causes loss, harm or non-compliance |
| Interfaces and data to be used in execution | Step 8 | Keep test cases high-level and state what is missing |
| Tools: modeler, simulator, test generator, execution tool | Steps 4, 6, 8 | Assume none; generate by hand and say so |

Never stall on missing information (practice note). Record each gap as an assumption (A-n) or, when the answer would change the model or a test case, as a question (Q-n). Unknown behavior is never invented into the model; it is marked as undefined.

If the agent can run a modeling or generation tool, or write a small script, it uses it for simulation and generation and reports what was run. If it can only write, it builds the model and derives the paths by hand, and says that the generation was manual (the lowest maturity of generation in the syllabus, [MBT-3.2.1]).

## Workflow

### 1. Fix the test objectives and decide whether MBT fits

- State the test objectives in verifiable terms and the test object. The model depends on them, so they come first [MBT-2.1.4].
- Place the work: MBT is used mostly at system, system integration and acceptance level, primarily for functional testing; it is rarer at component level [CT-MBT 1.3.1]. In an iterative lifecycle, build the model in increments and generate tests for the content of the iteration, linking user stories to the model [MBT-1.3.1].
- Check expectations against the benefits: better communication, test cases possible before the system exists, one place for maintenance, different test suites from one model [MBT-1.1.1]. Check against the pitfalls: MBT does not replace classic techniques, it is not just a tool, models can be wrong, and pure combinatorial generation can explode in size [MBT-1.1.2].
- If the problem is small and stable, say that classic design is cheaper and hand off to **test-design**. Otherwise note which test process activities MBT changes: analysis and design, generation, adaptation, monitoring and completion [MBT-1.2.1].
- List the work products that go in and out of the model [MBT-1.2.2].

### 2. Choose the model subject, focus and language

- Decide what the model describes: the system as intended (generated tests check conformity), the environment or usage (typical use, probabilities) or the tests themselves [MBT-2.1.3]. Most models mix these.
- Decide the focus: structural (static structure, data relations) or behavioral (activities, workflows, states and transitions) [CT-MBT 2.1.2].
- Match the objective to the model and the language category: structure, data, behavior or an integrated language [MBT-2.2.1, MBT-2.2.2]. Examples: workflow verification fits a process model; responses in a given state fit a state machine; usage confidence fits a usage model [MBT-2.1.4]. The fit table is in references/modeling-and-model-quality.md section 1.
- Fix the abstraction level. Too abstract makes adaptation harder; too detailed makes the model unmanageable. Model only what the objectives need [CT-MBT 2.1.1].
- Plan one model per objective rather than one model for everything [MBT-2.3.2].

### 3. Collect the model input and plan its links

- Identify the requirements and rules the model must represent. Linking model elements to requirements eases review, links generated tests to requirements, allows selection by requirement, supports requirements coverage and change impact analysis, and lets a generator produce a traceability matrix [MBT-2.3.3].
- Decide what else to attach to elements: test procedure content, script segments or keywords, risks, priorities, durations, equipment [MBT-2.3.3].
- Reuse existing models with care. A design model reused unchanged yields verification tests only and spreads its own errors into the tests; independent models by different authors are recommended, and a reused model must be enriched with the tester's view [MBT-2.3.5].
- Agree modeling guidelines (notation subset, naming, size limits, review rules), because projects without them take extra risk [MBT-2.3.4].

### 4. Build the model

- Develop the model for the test object and the objectives, in a workflow-based or a state transition-based language. A simple model has fewer than fifteen modeling elements [MBT-2.1.1, MBT-2.1.2]. Element types and text formats are in references/modeling-and-model-quality.md section 2.
- Give every element an ID. Add the data and expected-result information that the oracle needs, and the links of Step 3 [CT-MBT 2.1].
- Develop in increments, and generate tests repeatedly so that model, tests and test object are checked early [MBT-2.3.1].
- Tools by purpose [MBT-2.3.6]: a model editor to write the model (with possibly built-in checks), a model simulator that executes paths to validate it, and a test case generator to obtain tests from it. Pencil and paper work for small models but allow no further processing.
- Name every behavior the test basis leaves undefined as a question; do not fill it in silently.

### 5. Check the model

- Check three kinds of quality [MBT-2.3.1]: syntactic (follows the rules of the language and guidelines), semantic (content correct for what it describes, so generated tests are usable) and pragmatic (suitable for the objective and the generator). Tools can check syntax and partly semantics; reviews cover semantics and pragmatics; a simulator walks paths and checks dynamically. The checklist is in references/modeling-and-model-quality.md section 4.
- Look for the classic mistakes: wrong level of detail and one model that covers everything [MBT-2.3.2].
- Review with stakeholders and re-check after each increment [MBT-2.3.7]. Record the defects found in the requirements during modeling as requirement defects RD-n [MBT-1.3.2].

### 6. Choose the test selection criteria

- Pick from the six families [MBT-3.1.1]: requirements coverage, model coverage, data-related criteria, random, scenario- and pattern-based, project-driven. Give a concrete coverage item definition for each chosen criterion [MBT-3.1.3]. References: references/test-selection-and-generation.md sections 1 and 2.
- Relate them to the classic techniques: state transition testing, equivalence partitioning, boundary value analysis and decision table testing all appear as selection criteria on a model [MBT-3.1.4].
- Weigh pros and cons for the objective: for instance, all-paths coverage can explode, data-related criteria can be heavily combinatorial, random walks can produce senseless long sequences [MBT-3.2.3].
- Combine criteria when one is not enough, by composition (only tests satisfying all criteria) or addition (tests satisfying at least one) [MBT-3.2.3]. Choose by the objectives and the risk; the mechanisms of the tool, the design of the model and the tester's experience with the criteria also limit what is practical [CT-MBT 3.1.2].
- Document each choice with its reason, so the selection can be reproduced from the same model [MBT-3.2.3].

### 7. Generate and select the test cases

- Choose the degree of automation: manual, semi-automated or fully automated generation [MBT-3.2.1].
- Apply the criteria to the model [MBT-3.1.2, MBT-3.2.2]: list the coverage items with IDs, find paths through the model that cover them with as few test cases as the criterion allows, and compute the coverage. The procedure and a worked example are in references/test-selection-and-generation.md section 3.
- Derive the expected results from the model (states reached, outputs, decisions), not from the implementation.
- Keep the link from every generated test case to the requirements and model elements it covers [MBT-2.3.3].

### 8. Review the result, then prepare implementation

- Review the generated tests, not only the model: peers and stakeholders look at the paths, remove those with no business meaning, and check that the objectives are met [MBT-2.3.7].
- If a test is wrong, repair the model or the criterion, not the test; the model is the master and the tests are derived [MBT-3.2.3].
- Decide the form: high-level test cases (no concrete values, coarse steps, suited to review by business analysts) or low-level ones (concrete values and detailed steps, ready to execute), and say how to bridge the gap, for example with a data table that maps abstract to concrete values [MBT-4.1.1].
- Decide the execution: manual or automated; for automated execution, offline (scripts generated first, executed later) or online (each step is generated after the previous one ran) [MBT-4.1.2].
- Specify the test adaptation: for manual execution, the documentation needed to reach the concrete interface and data; for automated execution, the keywords or data mappings that integrate the generated tests into the execution framework, and how each test sets its preconditions [MBT-4.2.1]. Details in references/implementation-and-maintenance.md.

### 9. Plan change, upkeep and deployment

- Describe what to do when requirements, the test object or the test objectives change: update the model, the selection criteria, the test data and the adaptation layer as the change demands; an interface-only change touches the adaptation layer only. Use impact analysis, options, application and review [MBT-4.1.3]. The table is in references/implementation-and-maintenance.md section 3.
- Keep the model, criteria, tests and adaptation under configuration management, connect generation to continuous integration where regression tests are frequent, and keep tests traceable in the backlog or test management tool [MBT-5.2.1, MBT-5.2.3].
- Define metrics for the progress and results of the MBT activities, for example requirements coverage by generated tests, model size, tests generated, defects found during modeling [MBT-5.1.3].
- When MBT is being introduced, relate its objectives to the organization's goals and list ROI factors and cost factors [MBT-5.1.1, MBT-5.1.2, MBT-5.2.2].

## Output format

One Markdown document per test object and set of test objectives, in this order.

```markdown
# Model-based test design — <test object>

## Summary
- Test objectives: <short list>; level: <...>; lifecycle: <...>
- Model: <type, n elements, n requirement links>; quality review: <passed | n findings>
- Selection criteria: <list>; generation: <manual | semi-automated | automated>
- Test cases: <n> (<n> high-level, <n> low-level)
- Coverage: <criterion — covered/identified = %> (one line each)
- Requirement defects: <n>; assumptions: <n>; open questions: <n> (<n> blocking)
- Status: AI-generated draft; model and tests need review by the stakeholders

## 1. Objectives and MBT decision
- Objectives, benefits expected, pitfalls watched, why MBT fits

## 2. Model
### 2.1 Scope, subject, language and abstraction level
### 2.2 Elements
| ID | Kind | Name | Requirement | Notes |
|---|---|---|---|---|
### 2.3 Flows or transitions
| ID | From | Trigger or condition | To | Action or output | Requirement |
|---|---|---|---|---|---|

## 3. Model quality review
| Quality | Check | Result | Action |
|---|---|---|---|

## 4. Test selection criteria
| Criterion | Family | Coverage items | Reason | Target |
|---|---|---|---|---|

## 5. Test cases
### TC-1 <objective>
- Covers: <items, requirements>
- Path: <sequence of model elements>
- Expected results: <per step, from the model>
- Level: <high | low>

## 6. Coverage and traceability
| Criterion | Covered / identified | Not covered (reason) |
|---|---|---|

## 7. Implementation, execution and adaptation
- Form, execution kind, adaptation (keywords, data table, preconditions), tools

## 8. Change, upkeep and metrics
- Impact rules, configuration management, KPIs, costs

## 9. Requirement defects found
- RD-1 (<source>): <defect>. Effect on model: <...>

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: <model elements, tests>. Blocking: no
- **Q-1**: <question>. Affects: <...>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] The model serves the stated test objectives, has a stated abstraction level and does not try to cover everything.
- [ ] A simple model stays under fifteen elements, or the larger size is justified and split into sub-models.
- [ ] Every model element has an ID, and elements that implement requirements are linked to them.
- [ ] Syntactic, semantic and pragmatic quality were each checked, and the checks are listed.
- [ ] Every behavior the test basis does not define is marked as a question and not modeled as a guess.
- [ ] Each selection criterion has a concrete coverage item definition and a reason; combined criteria say whether by composition or addition.
- [ ] Coverage is shown as covered over identified for each criterion, with reasons for what is not covered.
- [ ] Expected results come from the model or the requirements, not from observing the implementation.
- [ ] Test cases are high-level or low-level on purpose, and the missing information for low-level execution is named.
- [ ] The selection can be reproduced: the same model and criteria yield the same test cases.
- [ ] Change handling, configuration management and metrics are described.
- [ ] The Summary states honestly whether generation and execution were manual, tool-supported or not done.
- [ ] After the title line the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Objectives and fit | CT-MBT 1.1–1.3; 2.1.3 | MBT-1.1.1, MBT-1.1.2, MBT-1.2.1, MBT-1.2.2, MBT-1.3.1, MBT-2.1.4 |
| 2 Subject, focus, language | CT-MBT 2.1.2, 2.1.3, 2.2 | MBT-2.1.3, MBT-2.1.4, MBT-2.2.1, MBT-2.2.2, MBT-2.3.2 |
| 3 Input and links | CT-MBT 1.2.2, 2.3.3–2.3.5 | MBT-2.3.3, MBT-2.3.4, MBT-2.3.5 |
| 4 Build the model | CT-MBT 2.1, 2.1.1, 2.3.6 | MBT-2.1.1, MBT-2.1.2, MBT-2.3.1, MBT-2.3.6 |
| 5 Check the model | CT-MBT 2.3.1, 2.3.2, 2.3.7, 1.3.2 | MBT-2.3.1, MBT-2.3.2, MBT-2.3.7, MBT-1.3.2 |
| 6 Selection criteria | CT-MBT 3.1, 3.2.2, 3.2.3 | MBT-3.1.1, MBT-3.1.3, MBT-3.1.4, MBT-3.2.3 |
| 7 Generate test cases | CT-MBT 3.1.2, 3.2.1 | MBT-3.1.2, MBT-3.2.1, MBT-3.2.2 |
| 8 Review, implementation, adaptation | CT-MBT 2.3.7, 4.1, 4.2 | MBT-2.3.7, MBT-4.1.1, MBT-4.1.2, MBT-4.2.1 |
| 9 Change, upkeep, deployment | CT-MBT 4.1.3, 5.1, 5.2 | MBT-4.1.3, MBT-5.1.1, MBT-5.1.2, MBT-5.1.3, MBT-5.2.1, MBT-5.2.2, MBT-5.2.3 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **test-design**: use it instead when a few classic techniques on a small test basis are enough, or to design the data values behind a model.
- **state-transition-testing**: the classic technique behind state models; use it for a single state machine without a generation approach.
- **decision-table-testing**: use it for the rule part of a model, where conditions and actions are best kept in a table.
- **acceptance-testing**: use it when business process and rule models are the test basis for acceptance and the focus is on the business and its collaboration.
- **test-automation-architecture**: use it to build the adaptation layer and execution framework that the generated tests will use.

## References

Read a reference only when you reach the step named.

| File | Read when |
|---|---|
| references/modeling-and-model-quality.md | Steps 2–5: model subject and language fit, element types and text formats for workflow and state models, quality characteristics, pitfalls and the review checklist. |
| references/test-selection-and-generation.md | Steps 6–7: the six criteria families with coverage items and pros and cons, combining criteria, and a worked generation example. |
| references/implementation-and-maintenance.md | Steps 8–9: high-level and low-level test cases, execution kinds, test adaptation, change impact, configuration management, metrics and costs. |
