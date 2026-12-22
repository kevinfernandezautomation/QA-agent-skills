---
name: test-driven-development
description: Drives a code change with tests first using the test-driven development (TDD) cycle. Breaks the change into a list of small behaviours, writes one failing test for the next behaviour, confirms that it fails for the right reason, writes the simplest code that passes, refactors code and tests while everything stays green, and keeps the tests independent, deterministic and free of test smells. Also covers fixing a defect test-first. Use when asked to "use TDD", "test first", "write a failing test first", "red green refactor", "write the unit tests before the code", "drive this change with tests", "fix this bug test first" or "make these tests independent". Does not design a complete test set for existing code; use test-design or white-box-testing for that.
metadata:
  title: "Test-Driven Development"
  activity: "Agile & DevOps"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTFL v4.0.1; ISTQB CTAL-AT v2.0"
  glossary: "ISTQB Glossary terminology"
  summary: "Drives a code change test-first: pick the next behaviour, write a failing test, make it pass, refactor, keep tests independent."
---
# Test-Driven Development

Develop a code change in small test-first steps. The tests direct the coding instead of an extensive up-front design: a test is written first, then just enough code to satisfy it, then the tests and the code are refactored [FL-2.1.3]. Every step is checked by running the tests, so the result is working code and an automated test suite that guards later changes.

Citations in square brackets name the syllabus learning objective or section a statement is based on, for example [FL-2.1.3]. Statements marked "(practice note)" are practical guidance added beyond the syllabi. The syllabi name the cycle and its place in the lifecycle; most of the working rules below are practice notes.

## When to use

- A developer or agent is about to implement or change behavior in code and wants the tests to lead: a new function, rule or class, a change to existing logic, or a refactoring that needs a safety net.
- A defect has been reported and the fix should start with a test that reproduces it.
- Existing automated tests are interdependent, unclear or fragile, and new tests should be written correctly from the start.
- A user asks for "TDD", "red-green-refactor" or "write the tests first".

## When not to use

- The need is business-readable examples and scenarios for a story → use **bdd-scenarios**. Those scenarios usually sit above the component tests written here.
- The need is a complete, technique-based test design for a requirement or for code that already exists → use **test-design**, **boundary-value-analysis** or **white-box-testing**.
- The need is acceptance criteria and acceptance tests for the business → use **acceptance-testing**.
- The need is a strategy, architecture or framework for test automation → use **test-automation-strategy** or **test-automation-architecture**.
- Tests are already unstable or fail at random → use **flaky-test-analysis**.
- A failure must be reported as a defect → use **defect-reporting**.

## Inputs

Required: a description of the change as a user story with acceptance criteria, a rule, a specification, a function signature or a defect report, plus access to the code or enough description of it to write tests.

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Acceptance criteria, business rules, examples | Steps 1, 3 | Derive behaviours from the description and mark them "proposed" |
| Code base, language and the unit test framework in use | Steps 1, 4–7 | Use the idiom of the language; keep tests plain: set up, act, assert |
| How to run the tests, and the current result | Step 2 | Assume the usual command of the framework; say that it was not verified |
| Existing tests near the change | Steps 2, 7 | Treat the area as untested and say so |
| Test level | Step 1 | Component level (unit tests) |
| Risk level of the change | Step 3 | Medium; high where a failure would cause financial loss, harm, data loss or non-compliance (then add more examples per rule) |
| Conventions for naming and layout | Steps 4, 7 | Follow the neighbouring tests |

Never stall on missing information (practice note). Record each gap as an assumption (A-n) and continue with the most plausible reading. Raise a question (Q-n) only when the answer could change an expected result in a test.

If the agent can edit files and run commands, it performs every cycle for real and reports what it observed. If it can only produce text, it delivers the test list, the tests and the code in cycle order, marks every red and green result as "predicted, not observed", and states the command that would confirm each one. It must not claim a failing or passing run it did not see.

## Workflow

### 1. Understand the change and fix the test level

- Name the behavior to be added or changed and the acceptance criteria or rules it must satisfy. Testware such as acceptance criteria, examples and automated test scripts can be treated as requirements when the team uses and reviews it every iteration [AT-4.1.1].
- Use the component test level: components are tested in isolation, normally by developers, in their own environment with a test harness or unit test framework [FL-2.2.1]. TDD, ATDD and BDD are similar approaches that all define tests before the code is written [FL-2.1.3]; tests at higher levels (for example scenarios derived with **bdd-scenarios**) complement the component tests and do not replace them (practice note).
- Treat a defect report as a change as well: the behavior it violates is the behavior to be specified (see Step 3) (practice note).
- State what "done" means for this change: all acceptance criteria covered by passing tests, no failing test elsewhere, code refactored (practice note).

### 2. Establish a green baseline

- The existing automated tests are the regression safety net for the change [FL-2.2.3]. Find the test harness and run the tests that cover the area, or the whole suite if it is fast, and record the result as the baseline (practice note).
- If tests already fail, list them as known failures. Do not start a cycle on a red baseline, because a new failure could not be told apart from an old one (practice note).
- If you cannot run tests, record "baseline not verified" in the Summary and continue.

### 3. Write the test list

- Break the change into small behaviours, each stated as a concrete example with input and expected result, and each traceable to an acceptance criterion or rule. The tests are written before the code and direct it [FL-2.1.3, FL-2.1.5].
- Order them from the simplest case to the more involved: a trivial case first, then the typical case, then variations, boundaries and error conditions (practice note).
- Where the behavior depends on data ranges, combinations or states, choose the examples with the test techniques, for example one value per partition and the boundary values; see **test-design** (practice note).
- For a defect fix, put the failing example from the report first. Writing a test that reproduces the defect and later confirms the fix is confirmation testing in advance, and the test then stays as a regression test [FL-2.2.3].
- Add non-functional examples that can be checked at component level, for example a limit on resource use or time, where the change makes them relevant [FL-2.1.5].
- Keep the list short and alive: new behaviours discovered while coding are added to the list, not coded at once (practice note).

### 4. Red: write one test for the next behavior

- Pick the first open item of the list and write exactly one test for it, in the project's test framework, before any production code for it exists [FL-2.1.3].
- A good test has one reason to fail, a name that states the behavior, a clear arrange-act-assert shape, and an expected result that comes from the requirement and not from the code (practice note).
- Make it independent and deterministic from the start: it prepares its own data, depends on no other test, avoids alternative outcomes and states its environment assumptions [AT-5.3.1]. Read references/unit-test-quality.md sections 1 and 2.
- Call the code through its public interface and write the call the way you wish it could be used; the test thereby shapes the design (practice note).

### 5. Confirm that the test fails for the right reason

- Run the new test. It must fail, and the failure message must point at the missing behavior, such as an unexpected value, not at a typing mistake or a missing setup (practice note).
- If the code does not compile or load because the unit does not exist yet, add the smallest stub (a signature that returns a neutral value) until the failure is an assertion failure (practice note).
- If the test passes at once, stop. Either the behavior already exists, or the test cannot fail. Fix the test or remove the item from the list (practice note).
- Record the observed failure message in the cycle log. Without execution, record the predicted message and mark it "not observed".

### 6. Green: make it pass with the simplest code

- Write the least code that makes this test pass and keeps all earlier tests passing. Do not add behavior that no test asks for [FL-2.1.3].
- Use the strategies of references/tdd-cycle-and-patterns.md section 3 (return the constant, then generalize; or write the obvious implementation when it is trivial).
- Run the whole relevant suite, not only the new test. All tests must pass. Record the result.
- If the step needs much more code than expected, the test was too large: undo it, split the item in the list and take the smaller step (practice note).

### 7. Refactor while green

- Improve the structure of the production code and of the tests without changing behavior: remove duplication, clarify names, simplify conditions, extract helpers. The tests and the code are both refactored [FL-2.1.3].
- Make one small change at a time and run the tests after each one. A failure means the last change altered behavior; undo it (practice note).
- Review the tests written so far against the smell catalogue: interdependent tests, hidden dependencies, tests that call each other, alternative outcomes, unclear expected results, bulk steps, god tests, hard-coded data, missing cleanup, copy-pasted tests [AT-5.3.1]. The syllabus describes the smells for manual test cases; applying them to automated tests is an adaptation (practice note). Merge near-duplicate tests into a parameterized test only while each case stays traceable to its criterion [AT-5.3.1].
- Do not add new behavior in this step; a new idea goes onto the test list.

### 8. Repeat and finish

- Return to Step 4 with the next open item until the list is empty or the remaining items are deferred with a reason.
- Review the finished list against the acceptance criteria and rules: every one has at least one test, and no test goes beyond them (practice note).
- Run a broader suite for regression, because a change can affect the same component, other components or connected systems [FL-2.2.3]. If a coverage measure is available, use it to spot code without any test; a gap shows a missing behavior or code that needs no longer exist (practice note).
- Keep all tests as automated tests in the repository so that later changes and refactorings are protected [FL-2.1.3]. Make them part of the build that runs on every integration, where fast automated feedback is expected [FL-2.1.5].
- Decide, for the rest of the story, which tests belong at which level: many fast component tests, fewer service and integration tests and a minimum of end-to-end tests [CTAL-AT 6.1].

### 9. Report

Report the cycle log, the final suite result, what was and was not executed, and the assumptions. Produce the output below.

## Output format

One Markdown document per change, in this order. In a repository the tests and the code are files; the document refers to them by path. If the agent cannot change files, add the test code and the production code as blocks in cycle order inside section 3.

```markdown
# TDD log — <change>

## Summary
- Change: <one line>; test level: <component>; test framework: <name or "not specified">
- Baseline: <n passed, n failed, or "not verified">
- Test list: <n> behaviours (<n> done, <n> deferred)
- Cycles: <n> (red observed <n>, green observed <n>, refactorings <n>)
- Final suite: <n passed, n failed, or "not executed">; regression run: <scope and result>
- Smells found and fixed: <n>
- Status: <executed | not executed — red and green results are predicted>

## 1. Change and test basis
- Source: <story, rule, defect report>; acceptance criteria: <AC-1, ...>
- Done means: <...>

## 2. Test list
| # | Behavior (example with values) | Source | Status |
|---|---|---|---|
| 1 | <input -> expected result> | AC-1 | done / open / deferred (reason) |

## 3. Cycle log
| # | Test (name, file) | Red: observed failure | Code change | Green: suite result | Refactoring |
|---|---|---|---|---|---|

## 4. Test quality review
| Test | Smell found | Fix applied |
|---|---|---|

## 5. Final state
- Files changed: <paths>
- Tests added: <n>; tests changed: <n>; known failures left: <list>
- Coverage of changed code: <figure or "not measured">
- Regression and integration: <how the tests run in the build>

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: <test #>. Blocking: no
- **Q-1**: <question>. Affects: <test #>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] Every test was written before the production code that satisfies it; the cycle log is in the order the work was done.
- [ ] Each new test was seen to fail, with a failure message that points at the missing behavior, or is marked "not observed".
- [ ] Each green step ran the whole relevant suite, not only the new test, or states that it did not.
- [ ] No production code exists that no test asks for; no new behavior was added during refactoring.
- [ ] Every expected result comes from the requirement or example, not from reading the implementation.
- [ ] Each test has one behavior, one reason to fail, a descriptive name and no alternative outcomes.
- [ ] Tests are independent: each creates its own data, any order works, and none depends on another test or on undocumented configuration.
- [ ] The smell review was done and its findings are listed with the fix for each.
- [ ] Every acceptance criterion or rule has at least one test and no test goes beyond them.
- [ ] A defect fix starts with a test that failed because of the defect.
- [ ] The Summary states honestly what was executed and what was predicted.
- [ ] After the title line the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Change, test basis and level | CTFL 2.1.3, 2.2.1; CTAL-AT 4.1.1 | FL-2.1.3, FL-2.2.1, AT-4.1.1 |
| 2 Green baseline | CTFL 2.2.3 | FL-2.2.3 |
| 3 Test list | CTFL 2.1.3, 2.1.5, 2.2.3 | FL-2.1.3, FL-2.1.5, FL-2.2.3 |
| 4 Red: write the test | CTFL 2.1.3, 2.1.5; CTAL-AT 5.3 | FL-2.1.3, FL-2.1.5, AT-5.3.1 |
| 5 Confirm the failure | CTFL 2.1.3 | FL-2.1.3 |
| 6 Green: simplest code | CTFL 2.1.3 | FL-2.1.3 |
| 7 Refactor and smell review | CTFL 2.1.3; CTAL-AT 5.3 | FL-2.1.3, AT-5.3.1 |
| 8 Repeat, regression, CI, test levels | CTFL 2.1.3, 2.1.5, 2.2.3; CTAL-AT 6.1 | FL-2.1.3, FL-2.1.5, FL-2.2.3, AT-6.1.1 |
| 9 Report | none (practice note) | none |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **bdd-scenarios**: use it for story-level examples and Given/When/Then scenarios; the component tests of this skill sit underneath them.
- **test-design**: use it to choose the examples for a behavior by technique (partitions, boundaries, decision tables, states) and to check the test list for gaps.
- **white-box-testing**: use it to measure and improve statement and branch coverage of the finished code.
- **test-automation-strategy**: use it to decide how the tests fit into the wider automation approach, test levels and pipeline.
- **flaky-test-analysis**: use it when tests written here start to fail intermittently.

## References

Read a reference only when you reach the step named.

| File | Read when |
|---|---|
| references/tdd-cycle-and-patterns.md | Steps 3–8: rules of each phase, choosing the next test, ways to reach green, refactoring checklist, bug-fix and legacy code procedure, working without execution. |
| references/unit-test-quality.md | Steps 4 and 7: independence and determinism rules, smells applied to automated tests, test doubles, naming, data, and the quality checklist. |
