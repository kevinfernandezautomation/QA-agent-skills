# The TDD cycle: rules per phase, ways to green, bug fixes, legacy code and working without execution

Read this during Steps 3–8 of the workflow. Sources: ISTQB CTFL v4.0.1 sections 2.1.3, 2.1.5, 2.2.1 and 2.2.3; ISTQB CTAL-AT v2.0 sections 4.1.1 and 6.1. The syllabi define the cycle (tests first, then code, then refactoring) and where it fits in the lifecycle. Everything below that is about technique is a practice note.

## 1. The cycle and what the syllabus says

| Phase | What happens | Basis |
|---|---|---|
| Test list | The change is broken into examples; each example becomes a test | tests direct the coding [FL-2.1.3]; examples as requirements [AT-4.1.1] |
| Red | One test is written first and fails | tests written first [FL-2.1.3] |
| Green | Code is written to satisfy the tests | code written to satisfy the tests [FL-2.1.3] |
| Refactor | Tests and code are cleaned up | tests and code are refactored [FL-2.1.3] |
| Keep | Tests persist as automated tests for later adaptation and refactoring | [FL-2.1.3] |

TDD implements the principle of early testing and follows shift left, because tests exist before the code [FL-2.1.3, FL-2.1.5]. It belongs to the same family as ATDD and BDD, which define tests from acceptance criteria or in Given/When/Then form; TDD works at the level of the code (component testing, normally done by developers) [FL-2.1.3, FL-2.2.1].

## 2. Rules per phase (practice note)

**Test list**
- Each item is an example: input or situation, action, expected result. No item says "test that it works".
- Trace each item to an acceptance criterion or rule; items that trace to nothing are either missing criteria (ask) or scope creep (drop).
- Order from simple to involved. A usual order: the degenerate case (empty, zero, none), one typical case, variations, boundaries, error cases.
- Keep the list as a visible artifact and update it; do not keep it in your head.

**Red**
- One test at a time. Never write several failing tests and then code for all of them.
- The test fails first for the right reason: the behavior is missing, not the setup.
- The expected value is taken from the requirement or the example. Never copy it from output produced by the code under test.

**Green**
- The simplest code that passes this test and all earlier ones.
- Do not generalize beyond the tests that exist. Generalization comes from the next test or from refactoring.
- Do not fix unrelated problems in the same step; add them to the list.

**Refactor**
- Only when all tests pass. Behavior stays the same.
- Remove duplication in production code and in test code; improve names; shorten methods; replace magic values with named constants.
- Run the tests after every small change. If one fails, the last change was wrong; undo it.

## 3. Ways to get from red to green (practice note)

| Strategy | When | How |
|---|---|---|
| Fake it | The first test of a behavior | Return the constant the test expects. The next test forces a real implementation |
| Triangulate | The general rule is not yet obvious | Add a second example with different values; the shared logic is what both examples need |
| Obvious implementation | The code is trivial and you are sure | Write it directly; if the test fails unexpectedly, go back to a smaller step |
| Simplest branch | A new condition appears | Add the branch for exactly the case in the test; leave other cases to later tests |

If the step requires many changes at once, the test is too big. Undo the code, split the list item and take the smaller step.

## 4. Choosing the next test (practice note)

Ask, in this order:

1. Which open item adds the least new behavior to what already works?
2. Which item will teach me the most about the design of the interface?
3. Which item carries the highest risk if wrong? Prefer it earlier when risk is high.
4. Does an item depend on another one that is not done? Take the dependency first.

When a test passes without any code change, that is information: either the earlier code was more general than needed (acceptable, record it) or the test cannot fail (not acceptable, fix it).

## 5. Refactoring checklist (practice note)

- Duplicated logic removed from production code.
- Names express intent; no comments needed to explain what a name says.
- Functions do one thing at one level of detail.
- Conditionals simplified; flags replaced by clearer structure where it is cheap.
- No new public behavior; no change of the tests' expected results.
- Tests refactored too: shared setup moved to one place without hiding what each test needs, repeated checks into helpers with clear names.
- Smell review done on the tests (references/unit-test-quality.md).

## 6. Fixing a defect test-first

1. Reproduce the defect as a failing example at the lowest level at which it can be shown. Take the expected result from the requirement, not from the faulty behavior.
2. Run the test and confirm that it fails the way the report describes. If it does not, the defect is not understood yet; stop and clarify.
3. Fix with the simplest change. The test turns green.
4. Run the tests of the area for regression, because a fix can cause adverse effects in the same component, in others or in connected systems [FL-2.2.3].
5. Keep the test. It is the confirmation test for the fix and later a regression test [FL-2.2.3].
6. Consider whether similar defects can exist elsewhere and add examples; hand the root cause question to **root-cause-analysis** if it recurs.

## 7. Changing code that has no tests (practice note)

1. Before changing behavior, write tests that record what the code does now for the cases that matter (characterization). They protect the change; they are not a statement that the behavior is correct.
2. Mark in the test list which expectations are "current behavior, not verified against requirements" and raise a question for each doubtful one.
3. Then proceed with the normal cycle for the new or changed behavior.
4. If the code cannot be put under test without changes, make the smallest change that creates a seam (an interface to substitute a dependency), and cover that change with the characterization tests.

## 8. Working without execution (practice note)

When the agent cannot run code:

- Deliver the test list, then for each cycle the test, the minimal production code and the refactoring, in order.
- In the cycle log write "red: predicted" with the failure message you expect, and "green: predicted". Use the words "not observed" in the Summary.
- Name the command or the test selection that the user should run to confirm each result; one command per cycle is enough.
- Be explicit about anything you assumed about the framework, such as the name of an assertion function.
- Do not describe a result as passed or failed unless a tool showed it.

## 9. Cycle log example (neutral illustration)

Change: a function must report whether a quantity is within an allowed range of 1 to 99 inclusive.

| # | Test | Red: observed failure | Code change | Green | Refactoring |
|---|---|---|---|---|---|
| 1 | quantity 50 is accepted | function not found, then stub returns false: expected true, got false | return true | 1 passed | none |
| 2 | quantity 0 is rejected | expected false, got true | add a check: below 1 is false | 2 passed | none |
| 3 | quantity 1 is accepted | passes at once; recorded: the code from cycle 2 was already enough | none | 3 passed | none |
| 4 | quantity 99 is accepted | passes at once | none | 4 passed | none |
| 5 | quantity 100 is rejected | expected false, got true | add a check: above 99 is false | 5 passed | merge the two checks into one range check |

Notes on the log: cycles 3 and 4 passed without a code change; they are boundary examples and stay in the suite because they protect against later change. Cycle 5 refactored while green.

## 10. Test levels and automation timing (CTAL-AT 6.1)

- With a test-first approach the automation of the tests happens at the start: ahead of the code or alongside it, so that the tests steer development and verify it continuously. Automating a regression suite typically comes later, once the functionality has settled [AT-6.1.1].
- Automation fits the repetitive, deterministic and valuable tests. Tests that never fail add little; tests of behavior that changes often cost more to maintain than they give [AT-6.1.1].
- The test pyramid puts many fast component tests at the bottom, fewer service and integration tests above and a minimum of end-to-end tests at the top [CTAL-AT 6.1]. TDD produces the bottom layer.
