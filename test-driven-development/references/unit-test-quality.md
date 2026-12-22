# Quality of automated unit tests: independence, determinism, smells, test doubles and naming

Read this during Steps 4 and 7 of the workflow. Sources: ISTQB CTAL-AT v2.0 section 5.3 (test smells, AT-5.3.1) and 6.1; ISTQB CTFL v4.0.1 section 2.1.3. The syllabus catalogue of test smells is written for manual test cases and says that automated test cases have their own literature. Applying the catalogue to automated unit tests is therefore an adaptation, and every rule beyond it is a practice note.

## 1. Test smells applied to automated unit tests — CTAL-AT 5.3, AT-5.3.1

| Smell (syllabus name) | Syllabus meaning | What it looks like in a unit test | Fix |
|---|---|---|---|
| Interdependent Tests | Success depends on another test running first or leaving data | A test reads a record that another test wrote; shared static state | Each test builds its own state; any order works |
| Hidden Dependencies | Relies on data or configuration not stated in preconditions | Needs a particular file, environment variable, locale or clock setting | Create or set it inside the test, or in a visible shared fixture |
| Call on Me | Extensive calling of other test cases or passing parameters between them | A test method calls another test method; tests chained by return values | Share helper functions, not tests |
| ORacle | Decision logic in steps, several expected results | A conditional or loop with different assertions inside a test | One test per outcome; move the branching into the test data or the precondition |
| No Clear Expected Results | Actions without pass/fail criteria | A test that calls the code and asserts nothing, or only that no error occurred | Assert the specific observable result |
| One More Step | Expected results that include extra actions | Assertions that trigger further operations to find the result | Perform the action in the act step; assert the result only |
| Ambiguous Steps | Vague instructions | Unclear inputs such as an unexplained literal | Named values, named helper functions |
| Bulk Steps | Many actions in one step | One test act step that performs several operations | One action under test per test |
| Overly Long or Detailed Test Case | Many steps, repeated navigation | Long setup repeated in every test | Shorten, move setup to a fixture, split by behavior |
| God Test Case | One test for many scenarios | One test that checks every branch of a function | Small focused tests, one behavior each |
| Hardcoded Test Data | Each test spells out all its data | Large literal objects repeated in tests | Builders or default test data with only the relevant field changed; parameters |
| Environment Assumptions | Undocumented environment conditions | Assumes a time zone, a free port, a network | Document or isolate; replace with controlled substitutes |
| No Cleanup or Teardown | No handling of test data afterwards | Files, records or global state left behind | Explicit cleanup or a fresh state per test |
| Invalidation Heaven | A separate test for each type of invalid input | Ten near-identical tests, one per invalid value | One parameterized test over the invalid values |
| Copy-Paste Duplication | Tests that differ by a few values | Duplicated test bodies | One parameterized test, each case still traceable to a rule |
| Unstructured Formatting, Typos, Click-Push-Press | Missing structure, spelling, inconsistent terms | Different naming and layout styles in one suite | A template, a spellchecker and common phrases |

Balance: merging (parameterized tests) and splitting (one behavior per test) pull in different directions. Merge tests that show the same rule with different data; split tests that show different rules.

## 2. Independence and determinism rules (practice note)

1. **Self-contained.** A test sets up what it needs, acts once and asserts the outcome. Set-up shared through a fixture must be visible and cheap and must produce a fresh state each time.
2. **Any order, any subset.** Running one test alone gives the same result as running it with the suite. Check by running a test alone, and by running the suite in a different order if the tools allow it.
3. **No shared mutable state.** Static variables, singletons, shared files and shared databases are common sources of interdependence. Reset them or avoid them.
4. **Control time, randomness and concurrency.** Pass in a clock or a seed; do not read the real time or an uncontrolled random value inside the unit under test during a test.
5. **No external systems in a unit test.** Network, file system and database calls belong to higher test levels or are replaced by substitutes.
6. **Fast.** A unit test that takes noticeable time will be run less often, and the cycle breaks.
7. **Fail with a clear message.** The failure should say which behavior broke, with expected and actual value.

A test that fails at random is a flaky test; stop the cycle and use **flaky-test-analysis**.

## 3. Test doubles (practice note)

| Kind | Purpose | Use it when | Danger |
|---|---|---|---|
| Stub | Supplies canned answers | The unit needs data from a dependency | Canned answers that no real dependency can give |
| Fake | A simple working substitute (in-memory store) | The real dependency is slow or unavailable | Fake behaves differently from the real thing |
| Mock | Records calls and checks them | Interaction is the behavior under test (a message is sent) | Tests that mirror the implementation and break at every refactoring |
| Spy | Wraps the real thing and records calls | You want the real behavior and need to observe it | Hidden dependency on the real thing |

Rules:
- Substitute only the dependencies that make the test slow, non-deterministic or impossible to run in isolation.
- Prefer checking results (returned values, resulting state) over checking calls. Tests that check calls fail whenever the internals are refactored.
- Keep the number of substitutes per test small. Many substitutes mean the unit has too many dependencies; treat it as a design signal for the refactoring step.

## 4. Naming and structure (practice note)

- Name states the behavior and the condition: "rejects a quantity below the minimum" rather than "test1" or "testValidate".
- Structure: arrange (set up), act (one call), assert (observable result). Separate the three parts visually.
- One logical assertion per test. Several assertion statements are fine when together they check one outcome.
- Use the vocabulary of the domain in names and data so that the test reads as a specification [AT-4.1.1].

## 5. Test data (practice note)

- Use the smallest data that shows the behavior. Hide irrelevant fields behind defaults, show the relevant ones.
- Name the meaning of a value when it is not obvious: a constant "MINIMUM_ORDER" explains more than the literal.
- Use synthetic data only; never copy real personal data into a test.
- For ranges and combinations, choose values deliberately (partitions, boundary values) instead of random ones; see **test-design**.

## 6. Placement in the test pyramid — CTAL-AT 6.1

| Layer | Share | Typical content | Basis |
|---|---|---|---|
| Component (unit) tests | Many, fast | Behavior of one unit with its dependencies substituted | the TDD output |
| Service and integration tests | Fewer | Interfaces and interactions of components | [CTAL-AT 6.1] |
| End-to-end tests | A minimum | Few critical journeys through the whole system | [CTAL-AT 6.1] |

Move a test down the pyramid when the behavior can be checked at a lower level; keep it up only when the integration itself is what is tested (practice note).

## 7. Checklist for a finished test (practice note)

- [ ] Written before the code it checks, and seen failing for the right reason (or marked not observed).
- [ ] Named after a behavior and traceable to an example, criterion or rule.
- [ ] Set up, act and assert are separate; one action is under test.
- [ ] Expected result comes from the requirement and is specific.
- [ ] Runs alone and in any order; creates and cleans up its own state.
- [ ] Deterministic: time, randomness and environment are controlled.
- [ ] Uses substitutes only where needed and checks results more than calls.
- [ ] No branching or alternative outcomes in the body.
- [ ] Data is minimal, named and synthetic.
- [ ] Stays green through the refactoring step without being edited, unless the behavior itself changed.
