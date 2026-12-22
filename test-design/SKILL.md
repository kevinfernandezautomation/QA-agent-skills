---
name: test-design
description: Selects and applies ISTQB test techniques to any test basis (requirements, user stories, acceptance criteria, business rules, specifications, API contracts, models or source code) and derives traceable test cases with expected results from a stated test oracle and measured coverage per technique. Covers equivalence partitioning, 2-value and 3-value boundary value analysis, domain testing, combinatorial and pairwise, random, decision table, state transition, CRUD, scenario-based, metamorphic, statement and branch testing, and experience-based techniques. Use when asked to "write test cases", "design tests", "how should we test this", "test ideas", "edge cases", "negative tests", "boundary values", "equivalence classes", "decision table", "state transition tests", "pairwise", "test coverage", "test charter" or "test data for these tests", or to check an existing test suite for missing, wrong or redundant test cases. Does not review the test basis; hands that off to test-analysis.
metadata:
  summary: "Chooses the right test techniques for a requirement and derives traceable test cases with expected results and measured coverage."
  title: "Test Design"
  activity: "Test analysis & design"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTFL v4.0.1; ISTQB CTAL-TA v4.0"
  glossary: "ISTQB Glossary terminology"
---
# Test Design

Turn a test basis into a small but sufficient, traceable set of test cases. Select test techniques with an explicit rationale, apply each one exactly as the ISTQB syllabi define it, derive expected results from a named test oracle, and state the coverage achieved per technique. Test design answers "how to test?" (CTFL 1.4.1); it produces test cases, test charters and coverage items, plus the requirements for test data and test environments (CTFL 1.4.3).

Citations in parentheses name the syllabus section a statement is based on. Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- A user asks for test cases, test ideas, edge cases, negative tests, boundary values, equivalence classes, a decision table, state-based tests, pairwise combinations, a test charter or test data.
- A user asks how to test a requirement, user story, acceptance criterion, business rule, API contract, data model, workflow or piece of code, or asks for the tests themselves.
- An existing set of test cases must be checked for missing coverage, wrong boundary values, wrong expected results or redundancy.
- Test conditions already exist (for example from test-analysis) and must be elaborated into test cases.
- A defect needs confirmation tests for its fix, or new tests that close the gap that let it escape (for example from defect-reporting).

## When not to use

- The main need is to decide what to test (test conditions only), review the test basis, find its defects or write testable acceptance criteria → use **test-analysis** first, then return here. Test analysis answers "what to test?", test design "how to test?" (CTFL 1.4.1).
- The main need is to identify and assess product risks or set priorities across a release → use **risk-based-testing**, and use its risk levels here as input.
- A test has failed and the failure must be reported → use **defect-reporting**.
- AI-generated testware (including an earlier output of this skill) must be checked for hallucinations or reasoning errors → use **ai-testware-review**.
- Writing automated test scripts, building frameworks or test environments is test implementation and out of scope; this skill stops at the test design work products.

## Inputs

Required: a **test basis** in any form — requirement, user story with acceptance criteria, business rule, specification, API contract or schema, model (state diagram, activity diagram, use case) or source code.

Use these when available; each one changes a decision in the workflow:

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Test object / test item name and version | Traceability | Name it after the test basis element |
| Test conditions (e.g. from test-analysis) | Step 2 | Derive them in Step 2 |
| Risk level per test condition (e.g. from risk-based-testing) | Rigour (Step 3), priority (Step 9) | Assume "medium"; assume "high" where the test basis shows that a failure would cause financial loss, harm to people, a security or data-protection breach or legal non-compliance |
| Test level and test objectives | Technique choice, granularity | Infer from the test basis: code or detailed design → component; interface or API contract → component integration or system integration; requirements, business rules, user stories or workflows → system |
| Data types, units, precision, limits | Partitions and boundary values | Infer from the wording or data type; else assume the step and state it |
| Required coverage or exit criteria (e.g. from risk-based-testing) | Targets (Step 3) | Target 100% of the coverage items of each selected criterion |
| Techniques mandated by a standard or contract | Step 3 | None mandated |
| Existing test cases | Redundancy check (Step 8) | Design from scratch |

Never stall on missing or ambiguous information (practice note). Record each gap as an assumption (A-n) stating its impact and continue with the most plausible interpretation. Raise an open question (Q-n) only where the answer could change a test case, an expected result or a coverage target, and name the assumption it would confirm; Q and A numbers need not match. When two interpretations lead to different expected results, either design for the more plausible one and mark the affected test cases with the assumption ID, or design one test case per interpretation and label them.

Context given outside the test basis (usage context, target platforms or devices, constraints) shapes test environment requirements, test types and priorities, but it supplies no expected results. If it implies test conditions that the test basis does not specify, record them as test basis defects (missing requirements) for test-analysis instead of inventing expected results (practice note).

## Workflow

### 1. Fix the scope and identifiers

- Split the test basis into atomic elements and give each an ID (B-1, B-2, …) with a pointer to its source (section, clause, line, endpoint, function); list them in section 1 of the output.
- Name the test object and the test level. One output covers one test object: several features or rule sets of the same component or system stay in one output, each with its own test conditions. Split only a request that spans different test objects or test levels.
- Use these ID prefixes throughout: B (test basis element), CON (test condition), CI (coverage item), TC (test case), A (assumption), Q (open question), D (test basis defect). Keep existing test basis IDs (for example TB-n from test-analysis) when they are unique; otherwise assign B-IDs.

### 2. Establish test conditions and model the test basis

- Reuse supplied test conditions. Otherwise derive them: one test condition per testable aspect of a test basis element, each traceable to a B-ID (CTFL 1.4.1, 1.4.4). Acceptance criteria can serve directly as test conditions (CTFL 4.5.2). Do not create a test condition that is a subset of another; apply a further technique to the broader one instead, e.g. BVA on a decision table condition (practice note).
- For each test condition, extract the model the techniques need:
    - data elements — inputs, outputs, configuration items, internal values, time-related values, interface parameters — with type, unit, precision and limits; for a derived value (computed from other inputs), partition the derived value and record which source input values produce each coverage item, and if the specification states the rule over several source variables, use domain testing (practice note);
    - rules — combinations of conditions that lead to different actions;
    - states, events, guard conditions and actions;
    - data entities and the functions that create, read, update or delete them;
    - workflows or scenarios with alternatives, exceptions and loops;
    - code structure (decisions, loops) when source code is in scope.
- Modelling exposes defects in the test basis: gaps, contradictions, undefined behaviour, missing transitions or missing CRUD operations (CTAL-TA 5.2.1). Record each as a test basis defect (D-n); never fix it silently.

### 3. Select techniques with explicit rationale

Choose per test condition from the characteristics of the test basis, the defect types to be detected and the risk level (CTFL 5.2.3; CTAL-TA 3.5.1). Combine techniques where they complement each other (for example BVA on the guard conditions of a state model). The table below is a starting point (practice note); the techniques and coverage criteria in it are those of the syllabi.

| If the test basis has … | Apply | Coverage criterion to state |
|---|---|---|
| Data whose values are processed differently by group | Equivalence partitioning (EP) | Equivalence partition coverage; Each Choice coverage for several data elements |
| Ordered data with limits, thresholds, ranges, lengths, dates or times | EP + boundary value analysis (BVA) | 2-value or 3-value BVA |
| Partitions defined by expressions over one or more interacting variables, including values computed from several inputs | Domain testing | Simplified or reliable domain coverage |
| Several parameters or configuration options whose interactions may fail | Combinatorial testing (apply EP first to reduce values) | Base choice or pairwise coverage |
| Combinations of conditions that determine actions (business rules, validation logic) | Decision table testing | Feasible columns of the full or minimised table |
| Behaviour that depends on history, mode or lifecycle status | State transition testing | All states, valid transitions (0-switch), all transitions, N-switch or round-trip |
| Data entities handled by several functions | CRUD testing | Operations in the CRUD matrix |
| Workflows, use cases, user journeys, processes | Scenario-based testing | Scenarios; simple loop coverage for loops |
| No practical test oracle, or input changes with predictable output relations | Metamorphic testing, optionally with random testing | No recognised measure: state the relations and test counts |
| Large data volumes needed, little domain knowledge, automated oracle available | Random testing | No recognised measure: state distribution and stop rule |
| Source code in scope and a code coverage measure needed | Statement testing, branch testing | Statement or branch coverage |
| Vague or missing specification, time pressure, recurring defect types | Error guessing, exploratory testing (test charter), checklist-based testing | Charter or checklist items addressed |

Set rigour by risk level. The syllabi state that product risk analysis determines the techniques and the coverage to be achieved, and that a higher risk level may require more rigorous coverage (CTFL 5.2.3; CTAL-TA 3.5.1). The relative strength of the criteria comes from CTFL 4.2.2, 4.2.4, 4.3.2 and CTAL-TA 3.1.1, 3.1.2, 3.2.2, 3.3.1; the assignment of criteria to risk levels below is a practice note, not prescribed by the syllabi. Risk levels on a scale with more levels (for example Very high from risk-based-testing) use the High column, at the strongest option it offers (practice note):

| Model | High risk | Medium risk | Low risk |
|---|---|---|---|
| Data | 3-value BVA or reliable domain coverage; n-wise or all combinations instead of pairwise | 2-value BVA or simplified domain coverage; pairwise | EP with Each Choice coverage |
| Rules | Full table, all feasible columns, no minimisation | Minimised table | Minimised table |
| States | All transitions plus 1-switch or round-trip; 2-switch or higher only when unexpected event sequences are a risk | Valid transitions (0-switch) | All states or valid transitions |
| Code | Branch coverage | Branch coverage | Statement coverage |

- All transitions coverage should be the minimum for mission- and safety-critical software (CTFL 4.2.4). Follow any technique a standard or contract mandates (CTAL-TA 3.5.1).
- At every risk level, test each invalid transition, rejected combination or forbidden behaviour that the test basis states explicitly; it is a test condition of its own. Report its coverage under the syllabus criterion it belongs to (e.g. partial all transitions coverage: transitions exercised or attempted ÷ all cells of the state table), never under a criterion you invent (practice note).
- Experience-based techniques complement black-box and white-box techniques (CTFL 4.1). CTAL-TA 3.5.1 names the situations where experience-based testing can be used: coverage is hard to define, the risk level is low or the schedule is tight. Rely on them alone only in those situations, and say so (practice note).
- Record per test condition: technique, coverage criterion, target, rationale (test basis characteristic, defect type targeted, risk level) and the techniques you considered but rejected, with the reason.

### 4. Identify coverage items exactly as each technique defines them

Before enumerating, read the reference file for each technique you selected (see References). List every coverage item with an ID in a table; never leave coverage items implicit in prose. Non-negotiable rules:

- **EP** (CTFL 4.2.1): partitions are non-empty and do not overlap; invalid partitions are included; state which meaning of "valid/invalid" you use. Coverage items are the partitions.
- **BVA** (CTFL 4.2.2): only for ordered partitions with no gaps. Boundary values are the minimum and maximum of every partition, valid and invalid. Fix the step (smallest increment for the data's precision) before computing neighbours (practice note).
    - 2-value BVA: per boundary value, that value and its closest neighbour in the adjacent partition, so the coverage items are exactly the identified boundary values.
    - 3-value BVA: per boundary value, that value and both its neighbours; count each distinct value once (practice note: the syllabus measures coverage over the identified boundary values and neighbours as one set).
    - Illustration — integer input, valid 1–100, partitions ≤0 / 1–100 / ≥101, step 1: boundary values 0, 1, 100, 101. 2-value items: 0, 1, 100, 101. 3-value items: −1, 0, 1, 2, 99, 100, 101, 102 (−1 and 102 come from the boundary values 0 and 101 of the invalid partitions).
- **Decision table** (CTFL 4.2.3, CTAL-TA 3.3.1): the full table has as many rules as the product of the number of values of each condition. Mark and remove infeasible rules. Coverage items are the feasible columns. Minimise only when the risk level allows, never merge a rule whose actions are assumed (practice note), then verify with the checksum.
- **State transition** (CTFL 4.2.4, CTAL-TA 3.2.2): build the state table (states as rows, events with their guard conditions as columns); empty cells are invalid transitions. Coverage items: states (all states), valid transitions (0-switch), every cell (all transitions), valid sequences of N+1 transitions (N-switch) or round trips.
- **All other techniques:** follow the reference (domain ON/OFF/IN/OUT points, base choice and pairwise items, CRUD operations, scenarios and loop iterations, statements and branches, charter and checklist items).
- If a tool or generator produced coverage items from a model, check for test conditions the model does not show (CTAL-TA 3.5.2).

### 5. Determine the test oracle and expected results

- Name the test oracle for every coverage item: a test basis element (B-ID), a model, a pseudo-oracle, a property or metamorphic relation, or a human oracle (CTAL-TA 1.3.4).
- Make each expected result observable and unambiguous: output values, messages or codes, resulting state, data changes, triggered actions and, for invalid input, the specified rejection behaviour.
- Never derive an expected result by running or reading the implementation under test; that would make the test confirm current behaviour, defects included (practice note).
- If the test basis does not determine an expected result, write the most plausible one, tag it "ASSUMED (A-n)" and raise an open question. If you cannot decide pass or fail at reasonable cost because no cost-effective oracle exists (the test oracle problem), add metamorphic relations, property checks or a human oracle, and say so.

### 6. Derive test cases from the coverage items

- Combine coverage items into the fewest test cases that still respect these rules:
    - each test case has one clear test objective, visible in its title (CTAL-TA 1.3.2); coverage items checked by the same inputs and the same expected result (e.g. a boundary value that also exercises a decision table column) form one objective, so name both in the title (practice note);
    - at most one invalid transition per test case, to avoid defect masking (CTFL 4.2.4); apply the same rule to invalid partitions and invalid boundary values, keeping every other input valid (practice note);
    - valid partitions of different data elements may share a test case (Each Choice coverage, CTFL 4.2.1);
    - one test case per feasible decision table column; choose a concrete value for every "–" and state it (CTAL-TA 3.3.1);
    - a state transition test case is a sequence of events from a stated start state, with the expected action and state after each event.
- When the test basis is a user story, cover all characteristics of the story, as detailed by its acceptance criteria, and nothing beyond it; design positive test cases first, then negative, then non-functional; no two test cases should address the same characteristic (CTFL 4.5.3).
- Decide per area whether high-level or low-level test cases are appropriate (CTAL-TA 1.2.2, 1.3.1). Practice note: write low-level test cases (concrete preconditions, inputs, expected results, postconditions) whenever the values are known, as they are for BVA and domain points and for the representative value of each equivalence partition. Keep a test case high-level only when its data can be fixed only at test implementation, and state what is missing.
- Specify test data requirements and, where needed, test environment requirements (CTAL-TA 1.3.3, 1.3.5). Protect sensitive data: use synthetic, pseudonymised or anonymised data (CTAL-TA 1.3.5); never put real personal data in test cases (practice note).
- Give experience-based additions (error guessing, checklist items) their own test cases or a test charter, each tagged with the anticipated error, defect or failure.

### 7. Measure and state coverage per technique

- Coverage = coverage items exercised ÷ coverage items identified × 100%, using each technique's own coverage items (CTFL 4.2, 4.3). Always show numerator and denominator.
- Count an item as exercised only when a listed test case exercises it; trace it, never assume it.
- List every uncovered item with its reason (infeasible, out of scope, deferred by risk, blocked by an open question). Report exclusions; never round up to 100%.
- Random testing and metamorphic testing have no recognised coverage measures (CTAL-TA 3.1.3, 3.3.2). For them, and for error guessing, exploratory and checklist-based testing (practice note), report counts instead of a percentage: number of tests, distribution, relations, charters, time boxes, error list or checklist items attacked ÷ listed. Write them the same way in the Summary and in section 5.
- Claim that one criterion implies another only where the syllabi state it: full all transitions coverage guarantees full valid transitions coverage, which guarantees full all states coverage (CTFL 4.2.4); branch coverage subsumes statement coverage (CTFL 4.3.2). Other implications that follow directly from the coverage item definitions (e.g. 3-value BVA items include all 2-value BVA items) may be stated as derived.

### 8. Remove redundancy and check test case quality

- Trace every coverage item to the test cases that exercise it (a coverage item × test case matrix, or the same trace as a list "CI-n: TC-a, TC-b"; put it in section 5). Remove or merge any test case whose coverage items are all exercised by other test cases and that serves no separate test condition (practice note, applying "necessity" in CTAL-TA 1.3.2).
- Keep a deliberate overlap only with a stated reason, e.g. a mid-partition value added for a high-risk partition already reached by boundary values.
- Check every test case against the CTAL-TA 1.3.2 quality criteria: correctness, feasibility, necessity, understandability, traceability, consistency, precision, completeness, conciseness. Replace vague words ("appropriate", "as needed", "some", "large") with values.

### 9. Prioritise

Assign each test case a priority: risk-based from the risk level of its test condition, requirements-based from stakeholder priority, or coverage-based (additional coverage first) (CTFL 5.1.5). Note dependencies that force a different execution order. When most test cases share one priority, order them within it by additional coverage and state that order (practice note).

### 10. Close traceability and write the output

Check the chain test basis element → test condition → coverage item → test case in both directions: every B-ID in scope has a test condition, and every test condition has a test case or a stated reason why not (CTFL 1.4.4). Then produce the output below.

## Output format

One markdown document per test object, in this order. Keep sections 6 and 7 and write "None" when empty.

Readability (practice note): the output may be read in an IDE, a chat, a review tool, a test management tool or a spreadsheet, so keep it tool-agnostic.

- Use tables for structured, short values (IDs, codes, values, levels, counts, one-line expected results) and lists or labelled blocks for longer text: rationale, steps, multi-part expected results, test basis defects and assumptions. Avoid HTML such as `<br>` inside table cells.
- Write each test case as its own block: a heading plus a short labelled list. Test cases that share preconditions, steps and test oracle and differ only in data may share one block: give the shared fields once, then one row per test case in a table "Test case | Objective | Input | Expected result" (one column per varying field); the section 5 trace then carries each row's coverage items.
- Show each model in its natural form: a decision table with conditions and actions as rows and one column per rule (CTFL 4.2.3); a state table with states as rows and events as columns (CTFL 4.2.4); a CRUD matrix with functions as rows and entities as columns (CTAL-TA 3.2.1). Where names are long, use short codes (C1, A2, E3) as headers with a legend above the table. The alternative forms in references/rule-and-behavior-based-techniques.md are optional; name the form you use.
- If the user's tool needs a specific format (spreadsheet columns, a test management import), follow that; for test cases, give one row per test case with the fields in references/test-case-specification.md section 2.

```markdown
# Test design — <test object> (<test level>)

## Summary
- Test basis: <B-IDs, source, version>
- Test conditions: <n>; test cases: <n> (<n> low-level, <n> high-level); test charters: <n>
- Coverage, one line per criterion reported:
    - <technique> — <criterion> — <exercised>/<identified> = <%> (a count, no %, where no coverage measure exists)
- Test basis defects: <n>; assumptions: <n>; open questions: <n> (<n> blocking)
- Status: AI-generated draft; verify with ai-testware-review before use

## 1. Test basis and test conditions
- B-1 (<source pointer>): <test basis element, paraphrased>

| Test condition | Description | Test basis element | Risk level |
|---|---|---|---|
| CON-1 | ... | B-1 | high / medium / low / medium (A-1) |

## 2. Technique selection
- CON-1: <technique> — <coverage criterion> — target <n>%
    - Why: <test basis characteristic; defect type targeted; risk level>
    - Not used: <technique> (<reason>)

## 3. Models and coverage items
### 3.1 <Technique> — <CON-ID>
<model: partition table, boundary values with step, decision table, state table, CRUD matrix, scenario list or control flow notes>

| Coverage item | Value or description | Partition / rule / transition / scenario | Valid or invalid |
|---|---|---|---|
| CI-1 | ... | ... | ... |

## 4. Test cases
### TC-1 <title that states the test objective>
- Traces: CON-1 · <technique and variant>: CI-3, CI-4 · priority <high / medium / low>
- Preconditions: ...
- Inputs or steps: ...
- Expected result: ... (test oracle: B-1)

## 5. Coverage achieved
| Technique | Coverage criterion | Exercised / identified | Coverage | Not covered (reason) |
|---|---|---|---|---|

Coverage item → test cases (as a list, or as a coverage item × test case matrix):
- CI-1: TC-1, TC-4

## 6. Test data and test environment requirements
<only what the test cases need; synthetic, pseudonymised or anonymised data>

## 7. Test basis defects found
- D-1 (B-n): <defect>. Effect on test design: <...>

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap or D-n>. Affects: TC-... Blocking: no
- **Q-1** (confirms A-1): <question>. Affects: TC-... Blocking: yes / no
```

For test charters and checklists, use the templates in references/white-box-and-experience-based-techniques.md inside section 4.

## Quality checks before you finish

- [ ] Every test case traces to a test condition, a technique and at least one coverage item; every test condition traces to a test basis element.
- [ ] Every selected technique has a coverage criterion, a rationale and achieved coverage shown as numerator/denominator; techniques with no recognised coverage measure show the same count, without a percentage, in the Summary and in section 5.
- [ ] EP: partitions are non-empty and non-overlapping, invalid partitions are included and the valid/invalid definition is stated.
- [ ] BVA: applied only to ordered, gap-free partitions; the step is stated; boundary values are listed for every partition, valid and invalid; the variant (2- or 3-value) is named and its coverage items match its definition. Recompute every neighbour as boundary value ± step.
- [ ] Decision table: rule count of the full table equals the product of the condition value counts; infeasible rules are marked; no rule with assumed actions is merged; a minimised table's checksum equals the original; every "–" is made concrete in the test case.
- [ ] State transition: the state table is shown with every state × event cell accounted for, the coverage criterion is named, and no test case attempts more than one invalid transition.
- [ ] Every invalid transition, rejected combination or forbidden behaviour stated explicitly in the test basis has a test case, whatever the risk level.
- [ ] No test case combines two invalid values, partitions or transitions.
- [ ] Every expected result names its test oracle; unspecified ones are tagged ASSUMED (A-n).
- [ ] No two test cases exercise the same coverage items for the same test condition without a stated reason.
- [ ] Low-level test cases contain concrete values only; no vague terms.
- [ ] Test basis defects found while modelling are listed, not silently resolved.
- [ ] Every open question could change a test case, an expected result or a coverage target, and names the assumption it would confirm.
- [ ] Readability: tables hold short values (IDs, codes, values, levels, one-line expected results); steps, multi-part expected results, rationale and other longer text are in lists or labelled blocks; no table cell contains HTML such as `<br>`; models are in their natural form, or the alternative form used is named.
- [ ] After the title line, the first section is "Summary" and the last is "Assumptions & open questions"; the output contains no real personal data.

## ISTQB traceability

| Workflow step | Syllabus section | Learning objective |
|---|---|---|
| 1–2 Scope, test conditions, modelling | CTFL 1.4.1, 4.5.2; CTAL-TA 1.2.1, 5.2.1 | FL-1.4.1, FL-4.5.2, TA-1.2.1, TA-5.2.1 |
| 3 Technique selection and rigour | CTFL 4.1, 5.2.3; CTAL-TA 3.5.1 | FL-4.1.1, FL-5.2.3, TA-3.5.1 |
| 4 EP and BVA | CTFL 4.2.1, 4.2.2 | FL-4.2.1, FL-4.2.2 |
| 4 Domain, combinatorial, random testing | CTAL-TA 3.1.1–3.1.3 | TA-3.1.1, TA-3.1.2, TA-3.1.3 |
| 4 Decision table testing | CTFL 4.2.3; CTAL-TA 3.3.1 | FL-4.2.3, TA-3.3.1 |
| 4 State transition testing | CTFL 4.2.4; CTAL-TA 3.2.2 | FL-4.2.4, TA-3.2.2 |
| 4 CRUD and scenario-based testing | CTAL-TA 3.2.1, 3.2.3 | TA-3.2.1, TA-3.2.3 |
| 4–5 Metamorphic testing | CTAL-TA 3.3.2 | TA-3.3.2 |
| 4 Statement and branch testing | CTFL 4.3.1–4.3.3 | FL-4.3.1, FL-4.3.2, FL-4.3.3 |
| 4 Experience-based techniques | CTFL 4.4.1–4.4.3; CTAL-TA 3.4.1, 3.4.2 | FL-4.4.1, FL-4.4.2, FL-4.4.3, TA-3.4.1, TA-3.4.2 |
| 4 Tool-generated coverage items | CTAL-TA 3.5.2 | TA-3.5.2 |
| 5 Test oracles | CTAL-TA 1.3.4 | TA-1.3.4 |
| 6 Test cases, test data, test environment | CTFL 1.4.3, 4.5.3; CTAL-TA 1.2.2, 1.3.1, 1.3.3, 1.3.5 | FL-1.4.3, FL-4.5.3, TA-1.2.2, TA-1.3.1, TA-1.3.3, TA-1.3.5 |
| 7 Coverage measurement | CTFL 4.2.1–4.2.4, 4.3.1, 4.3.2 | FL-4.2.1, FL-4.2.2, FL-4.2.3, FL-4.2.4, FL-4.3.1, FL-4.3.2 |
| 8 Test case quality, redundancy | CTAL-TA 1.3.2 | TA-1.3.2 |
| 9 Prioritisation | CTFL 5.1.5 | FL-5.1.5 |
| 10 Traceability | CTFL 1.4.4 | FL-1.4.4 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **test-analysis**: use it before this skill to review the test basis, find its defects, and derive test conditions and testable acceptance criteria. Hand the test basis defects found here back to it.
- **risk-based-testing**: supplies the risk levels that set technique rigour (Step 3) and test case priority (Step 9), and the techniques and coverage targets chosen per risk.
- **defect-reporting**: use it after test execution to turn failures of these test cases into defect reports; the test case ID, expected result and test oracle feed the report.
- **ai-testware-review**: independent verification of AI-generated testware, including the output of this skill, before anyone relies on it.

## References

Read a reference only when you reach the step named, and only for the techniques you selected.

| File | Read when |
|---|---|
| references/data-based-techniques.md | Step 4, before enumerating partitions, boundary values, domain points, parameter combinations or random inputs (EP, BVA, domain, combinatorial, random testing). |
| references/rule-and-behavior-based-techniques.md | Step 4, before building a decision table, state table, CRUD matrix, scenario model or metamorphic relations. |
| references/white-box-and-experience-based-techniques.md | Step 4, when source code is in scope (statement, branch) or when you add error guessing, a test charter or a checklist. |
| references/test-case-specification.md | Steps 5–9: test oracles, high- and low-level test cases, test data and environment requirements, redundancy, prioritisation and coverage reporting. |
