---
name: bdd-scenarios
description: Turns user stories, acceptance criteria and business rules into concrete examples and readable Given/When/Then scenarios for behavior-driven development (BDD). Starts with example mapping to expose rules, examples and open questions, slices a story that is too large to test, and produces a feature file with traceability from rule to example to scenario. Checks every scenario for test smells so that it stays readable, independent, deterministic and automatable. Use when asked to "write BDD scenarios", "Given When Then", "Gherkin feature file", "specification by example", "example mapping", "three amigos session", "executable specification", "turn this story into scenarios" or "review these scenarios". Does not write the automation code behind the steps.
metadata:
  title: "BDD Scenarios"
  activity: "Agile & DevOps"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTAL-AT v2.0; ISTQB CTFL v4.0.1"
  glossary: "ISTQB Glossary terminology"
  summary: "Turns user stories and rules into concrete examples and readable, automatable Given/When/Then scenarios."
---
# BDD Scenarios

Turn a user story and its business rules into concrete examples, and the examples into Given/When/Then scenarios that the whole team can read, that expose gaps in the story before coding starts, and that can later run as automated tests. Behavior-driven development (BDD) states the desired behavior in plain natural language, usually as Given/When/Then examples that come out of conversations between the team and business stakeholders and are kept in a format that can run as tests [AT-4.1.1, FL-4.5.2]. Scenarios used this way are living requirements and lasting regression tests at the same time [AT-4.1.1].

Citations in square brackets name the syllabus learning objective or section a statement is based on, for example [FL-4.5.3]. Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- A user asks for BDD scenarios, a feature file, Given/When/Then acceptance criteria or "specification by example" for a story, a set of rules or a feature.
- A story is heading into refinement or planning and the team needs examples to settle the rules, surface questions and agree on scope before development.
- A story looks too large or too vague to turn into scenarios and has to be sliced or clarified first.
- Existing scenarios are hard to read, repetitive, brittle or not automatable and need a review.

## When not to use

- The need is acceptance criteria and acceptance tests across a business process, including non-functional ones, or a plan for the acceptance test phase → use **acceptance-testing**.
- The need is a technique-driven test set (boundaries, decision tables, state sequences, pairwise) for a test basis → use **test-design**, or **boundary-value-analysis** and **decision-table-testing**. Their output can feed the Examples tables of this skill.
- The test basis itself must be reviewed for defects and test conditions derived → use **test-analysis**. This skill only exposes story gaps through examples.
- The need is code-level, test-first development of the implementation → use **test-driven-development**.
- The need is the automation code, framework or pipeline behind the steps → use **test-automation-strategy** or **test-automation-architecture**.
- Scenarios that already ran have failed or are unstable → use **defect-reporting** or **flaky-test-analysis**.

## Inputs

Required: a user story, a feature description or a set of business rules.

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Existing acceptance criteria | Steps 1, 3 | Derive proposed criteria from the story during Step 3 and mark them "proposed" |
| Business rules, policies, glossary of domain terms | Steps 3, 5, 6 | Extract them from the wording of the story; list each extracted term and rule as an assumption |
| People available (business, development, testing) | Steps 3, 9 | Work alone: produce a proposed example map, mark every rule and example "proposed" and turn each open point into a question for the team |
| Related stories, dependencies | Step 2 | Treat the story as independent |
| Existing scenarios or feature files | Steps 7, 9 | Write from scratch |
| Format or tool used by the team | Steps 5, 8 | Use plain Gherkin-style keywords: Feature, Background, Scenario, Scenario Outline, Examples, Given, When, Then, And, But |

Never stall on missing information (practice note). Example mapping is a conversation; when the agent cannot hold it, its output is a proposal for the team to confirm, and every guess is visible as an assumption (A-n) or a question (Q-n). Never invent a business rule and present it as agreed.

If the agent can run commands and the project already has a BDD tool, it can check the syntax of the feature file and run the scenarios (Step 8). If it can only write, it delivers the feature file and says that nothing was executed.

## Workflow

### 1. Fix the story, its criteria and the participants

- Give the story an ID (S-1) and restate it in the common form "As a [role], I want [goal], so that I can [value]" if it is not already. Keep the three aspects of a user story apart: the card, the conversation and the confirmation, which is the acceptance criteria [FL-4.5.1].
- List existing acceptance criteria as AC-1, AC-2, … . They are the conditions the implementation must meet to be accepted, so they can serve as test conditions for the scenarios [FL-4.5.2].
- Name the three perspectives that should shape the examples: business, development and testing [FL-4.5.1, FL-4.5.3]. Note who should confirm the result.
- Start a glossary of the domain terms the story uses and hold every later scenario to those words [CTAL-AT 4.2].

### 2. Check that the story can be tested and slice it if not

- Test the story against INVEST (independent, negotiable, valuable, estimable, small, testable). If nobody can say how to test it, the story is unclear or not valuable yet; ask, do not guess [FL-4.5.1].
- If the story is large, slice it along one dimension: workflow, data complexity, interface, scenario, vertical slice or constraints [AT-4.1.5]. Read references/example-mapping-and-slicing.md section 4 for how each dimension cuts a story.
- Rewrite the acceptance criteria for each slice instead of copying the original ones: one narrow user outcome per slice, and the criteria of all slices together cover the original story [AT-4.1.5].
- Accept a slice only if it can be validated on its own, clear acceptance criteria can be derived and business-facing tests can be written for it [AT-4.1.5]. Continue with one slice at a time and list the other slices as suggested backlog items (S-1a, S-1b, …).

### 3. Run the example mapping

- Use four kinds of cards: the story, its business rules, examples that illustrate each rule and questions that nobody can answer yet. Colors are only a convention [AT-4.1.3]. Follow the procedure in references/example-mapping-and-slicing.md section 1.
- Group the rules under the story and the examples under their rule. Each example is one concrete case with real values and an observable outcome, not a general statement.
- Read the shape of the map [AT-4.1.3]: many questions mean the team still has much to learn about the story; many rules, or one rule with many examples, mean the story is large and should be sliced (back to Step 2); a time box that runs out first also signals a story that is too complex or needs refinement.
- Record every question as Q-n with the rule it belongs to. A question is a result of this step, not a failure.

### 4. Complete and challenge the examples

- For each rule, write at least one positive example (the expected course of events without errors), then negative and alternative examples; add examples for non-functional qualities only where the story states them [FL-4.5.3].
- Pick the examples with the test techniques where a rule is about data, combinations or states: equivalence partitions and boundary values for ranges, decision tables for rules that combine conditions, state ideas for lifecycle rules [FL-4.5.3]. The examples then become the Examples table of Step 5.
- Keep the examples inside the story: they must cover all of its characteristics, must not go beyond it, and no two examples may describe the same characteristic [FL-4.5.3].
- Challenge the map with a bias check: ask for an example that would make each rule false (confirmation bias), for behavior that the first stories did not mention (anchoring) and for the dissenting view (conformity) [AT-4.1.4]. Where the story focuses only on the happy path, add the missing edge cases deliberately.
- Record every ambiguity, conflict or missing rule that the examples expose as a story defect D-n; never resolve it silently.

### 5. Write the scenarios in Given/When/Then

- Write scenario-oriented acceptance criteria [FL-4.5.2]: Given puts the test object into a known situation, When states the action on the system, Then states the observable consequence (practice note: wording of the three roles).
- Write one scenario per example and one behavior per scenario. Title the scenario with the rule and the outcome, not with a number (practice note).
- Write declaratively: user actions and business facts, not clicks, fields or screens; concrete values, not "some" or "valid" (practice note). Read references/scenario-writing-and-smells.md sections 1 to 3 for the rules, the Background and Scenario Outline patterns and a before/after example.
- Group examples that show the same rule with different data in one Scenario Outline with an Examples table; keep examples that show different rules in separate scenarios (practice note).
- Tag each scenario with its story, rule and acceptance criterion IDs so that traceability survives in the file (practice note).
- If the team's tool needs another syntax or language, follow it; the structure of Given, When and Then stays.

### 6. Make the scenarios readable for the business

- Read each scenario as a business stakeholder would. Test cases for stakeholders are written in natural-language sentences with the necessary preconditions, the inputs and the postconditions [FL-4.5.3]. Remove technical detail, interface elements and internal names.
- Use the same words for the same thing in every scenario and take them from the glossary of Step 1; inconsistent terminology is itself a test smell [AT-5.3.1].
- Order the scenarios the way the team will review them: positive first, then negative, then non-functional [FL-4.5.3]. Add a short feature description above them that restates the story and its value.
- Keep scenarios short. More than about five to seven steps usually means several behaviors, or implementation detail, are mixed in (practice note).

### 7. Evaluate the scenarios for test smells

- Check each scenario against the test smell catalogue: dependency and complexity, expected result, step, level of detail, lack, excess, and format and language smells [AT-5.3.1]. The syllabus defines the smells for manual test cases; applying them to scenarios is an adaptation (practice note). The mapping is in references/scenario-writing-and-smells.md section 4.
- Fix each smell found. The ones that most often hurt scenarios are interdependent scenarios, hidden dependencies, "or" or alternative outcomes inside a scenario, missing or vague expected results, many actions in one step, one scenario testing everything, copy-pasted scenarios that differ in data only, and inconsistent wording [AT-5.3.1].
- Record in section 5 of the output which smells you found and how you fixed them.

### 8. Prepare the scenarios for automation

- Scenarios in a format that a test automation framework supports can be automated by writing the supporting code while the story is implemented; the acceptance tests then act as executable requirements [FL-4.5.3, AT-4.1.1]. The Given/When/Then structure can be parsed automatically, so each step phrase should map to reusable automation code (practice note).
- Build a step inventory: each distinct step phrase with its parameters and the scenarios that use it. Merge near-duplicate phrases (practice note).
- Decide per scenario whether to automate now, later or never, by risk, stability and value; scenarios whose behavior changes often, or that are checked only once, are poor candidates (practice note).
- State the test data and environment each scenario needs, and keep data setup and cleanup out of the steps where it is not part of the behavior. Unstated data or configuration is the hidden dependency smell [AT-5.3.1].
- If you can execute: validate the syntax of the feature file with the project's tool, run the scenarios if step code exists, and report passing, failing and undefined steps. Never change an expected result to make a scenario pass. If you cannot execute, say so in the Summary.

### 9. Review with the team and close traceability

- Trace each rule to its examples and scenarios, and each acceptance criterion to the rules or scenarios that cover it. Keeping the trace from examples to rules to user needs makes the test basis resilient to change [AT-4.1.3].
- Check both directions: every rule has at least one scenario, every scenario traces to a rule, and every open question names the rule it blocks.
- Ask business, development and testing to review the scenarios together and settle the open questions before development starts. When the story changes, update the map first and the scenarios second (practice note).
- Produce the output below.

## Output format

One Markdown document per story or slice, in this order.

```markdown
# BDD scenarios — <story or slice ID and title>

## Summary
- Story: <ID, one line>; slices: <n> (<this one or all>)
- Rules: <n>; examples: <n>; scenarios: <n> (<n> positive, <n> negative, <n> non-functional)
- Open questions: <n> (<n> blocking); story defects: <n>
- Smells found and fixed: <n>; scenarios ready to automate: <n> of <n>
- Execution: <not executed | syntax checked | run: n passed, n failed, n undefined>
- Status: AI-generated draft; the team must confirm rules and examples

## 1. Story, acceptance criteria and glossary
- S-1: As a <role>, I want <goal>, so that <value>
- AC-1: <criterion>
- Glossary: <term> — <meaning>

## 2. Example map
- Rule R-1: <rule> (from AC-n or proposed)
    - Example E-1: <concrete values and outcome>
    - Example E-2: ...
- Question Q-1 (R-1): <question>

## 3. Feature file
~~~gherkin
@S-1
Feature: <capability in business words>
  <one or two lines restating the value>

  @R-1 @AC-1
  Scenario: <rule and outcome>
    Given <situation>
    When <action>
    Then <observable result>
~~~

## 4. Traceability
| Rule | Acceptance criterion | Examples | Scenarios |
|---|---|---|---|
| R-1 | AC-1 | E-1, E-2 | <title or tag> |

## 5. Scenario quality review
| Scenario | Smell found | Fix applied |
|---|---|---|

## 6. Automation notes
- Step inventory: <step phrase — parameters — scenarios using it>
- Test data and environment: <needs>
- Automate now / later / not: <per scenario, with reason>

## 7. Story defects found
- D-1 (<story part>): <defect>. Effect: <on scenarios>

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: <scenarios>. Blocking: no
- **Q-1** (R-n): <question>. Affects: <scenarios>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] Every scenario traces to a rule, and every rule has at least one scenario; the trace is shown in section 4.
- [ ] Every example is concrete: real values and an observable outcome, no "some", "valid", "appropriate".
- [ ] Positive scenarios come first, then negative ones; the scenarios cover the whole story and nothing beyond it; no two scenarios describe the same characteristic.
- [ ] Each scenario has one behavior, one When and a Then that is observable without a choice such as "or".
- [ ] Scenarios are written in business language with glossary terms, without interface elements or internal names.
- [ ] Each scenario can run alone and in any order; its data and environment needs are stated, not hidden.
- [ ] Scenario Outlines are used only for one rule with varying data; the Examples table has no duplicate rows.
- [ ] The smell review was done and its findings are listed, with the fix for each.
- [ ] Every rule and example that came from the agent and not from the team is marked "proposed" or tied to an assumption.
- [ ] Gaps found in the story are listed as story defects or open questions, not resolved silently.
- [ ] The Summary states honestly whether anything was executed.
- [ ] After the title line the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Story, criteria, participants | CTFL 4.5.1, 4.5.2; CTAL-AT 4.2 | FL-4.5.1, FL-4.5.2, AT-4.2.1 |
| 2 Testability check and slicing | CTFL 4.5.1; CTAL-AT 4.1.5 | FL-4.5.1, AT-4.1.5 |
| 3 Example mapping | CTAL-AT 4.1.3 | AT-4.1.3 |
| 4 Completing and challenging examples | CTFL 4.5.3; CTAL-AT 4.1.4 | FL-4.5.3, AT-4.1.4 |
| 5 Given/When/Then scenarios | CTFL 4.5.2, 4.5.3 | FL-4.5.2, FL-4.5.3 |
| 6 Readability for the business | CTFL 4.5.3; CTAL-AT 5.3 | FL-4.5.3, AT-5.3.1 |
| 7 Test smells | CTAL-AT 5.3 | AT-5.3.1 |
| 8 Automation preparation | CTFL 4.5.3; CTAL-AT 4.1.1, 5.3 | FL-4.5.3, AT-4.1.1, AT-5.3.1 |
| 9 Review and traceability | CTAL-AT 4.1.1, 4.1.3 | AT-4.1.1, AT-4.1.3 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **acceptance-testing**: use it when the scenarios must be part of a wider acceptance test effort with business process models, non-functional acceptance criteria and a collaborative acceptance test plan.
- **test-design**: use it to choose boundary values, decision table columns or state sequences for an Examples table, then bring the result back here.
- **test-analysis**: use it before this skill when the story or its test basis needs a structured review and testable conditions.
- **test-driven-development**: use it next, when developers implement the story with component tests written first.
- **test-automation-strategy**: use it to decide which scenarios to automate, at which level, and with which approach.

## References

Read a reference only when you reach the step named.

| File | Read when |
|---|---|
| references/example-mapping-and-slicing.md | Steps 2–4: running the example mapping session, reading its signals, slicing a story and challenging biases. |
| references/scenario-writing-and-smells.md | Steps 5–8: writing rules for Given/When/Then, the Background and Scenario Outline patterns, the smell checklist and the automation readiness check. |
