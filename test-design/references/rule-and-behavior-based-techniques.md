# Rule-based and behaviour-based test techniques

Read this before you build a decision table, state table, CRUD matrix, scenario model or set of metamorphic relations. Sources: ISTQB CTFL v4.0.1 sections 4.2.3–4.2.4 and ISTQB CTAL-TA v4.0 sections 3.2–3.3. Statements marked "(practice note)" are additions beyond the syllabi. Illustrations use neutral names (C = condition, A = action, S = state, E = event, F = function).

Rule-based techniques test stateless behaviour defined by rules that hold regardless of state; they mainly detect defects in logic and control flow. Behaviour-based techniques test state-dependent behaviour; they mainly detect missing features and communication and processing defects (CTAL-TA 3.3, 3.2, 3.5.1).

## 1. Decision table testing — CTFL 4.2.3, CTAL-TA 3.3.1, FL-4.2.3, TA-3.3.1

Use decision tables when the test basis specifies how combinations of conditions lead to different outcomes (business rules, eligibility, validation logic). Building one systematically finds combinations that would otherwise be overlooked, and exposes gaps and contradictions in the test basis.

**Notation**

- Rows: conditions, then actions. Columns: rules, each a unique combination of condition values with its actions.
- Limited-entry table: conditions and actions are Boolean. Extended-entry table: some conditions or actions take several values (e.g. partitions or discrete values).
- Conditions: T (satisfied), F (not satisfied), – (irrelevant for the outcome), N/A (infeasible for this rule). Actions: X (occurs), blank (does not occur). Other notations are acceptable if stated.
- Practice note: where condition or action names are long, use short codes (C1, A1) with a legend above the table, and keep every cell to a code or value; put test oracles and descriptions in the coverage item table, not in the decision table.
- Optional alternative (practice note): a transposed table (one row per rule, one column per condition and action) can help when the rules far outnumber the conditions and actions, or when the user's tool expects one row per item (e.g. a spreadsheet). Say that it is transposed. The coverage items stay the rules, which the syllabus calls columns.

**Procedure**

1. Identify the conditions and actions from the test basis. Practice note: for a numeric condition, use its EP partitions as condition values and cover its boundary values separately with BVA. Leave out values that are rejected before the rules apply (test them as invalid partitions with EP) and say so.
2. Build the full table. Its number of rules is the product of the number of values of each condition; for n Boolean conditions this is 2ⁿ.
3. Fill in the actions for every rule from the test basis. A rule whose actions the test basis does not determine is a gap; two rules with the same condition values but different actions are a contradiction. Record both as test basis defects and assumptions (practice note).
4. Identify infeasible rules (combinations of condition values that can never occur) and remove them from the table (CTFL 4.2.3); CTAL-TA 3.3.1 recommends disregarding them when merging. Keep N/A for its own meaning: a condition that is infeasible within a given rule.
5. Minimise only if the risk level permits (see step 8). Merge rules that have identical actions, differ in exactly one condition, and together cover all values of that condition; replace that condition's value with "–". Repeat until no further merge is possible. Leave infeasible rules out of the merging. The result can depend on the order of merging, so check whether any further merge is still possible. Practice notes: when several merge orders are possible, keep the one that leaves the fewest rules; never merge a rule whose actions are assumed (A-n) rather than given by the test basis, so that the assumption gets its own test case.
6. Review the table for consistency (rules that apply to the same combination have identical actions), feasibility (no infeasible rules), completeness (no feasible combination missing) and correctness (the rules model the intended behaviour). Rules should also not overlap: at most one rule applies to any combination.
7. Verify minimisation with the checksum. Score each rule of the minimised table: 1 if it has no "–"; each "–" multiplies the score by the number of values of that condition. The checksum is the sum of the scores. Compare it with the checksum of the table you minimised from:
    - lower → the minimised table is incomplete;
    - higher → rules overlap or extra rules are present (e.g. a "–" now also stands for infeasible combinations);
    - equal → consistent with a correct minimisation, but not proof that the two tables are equivalent.
8. Coverage items are the columns with feasible combinations. Coverage = columns exercised ÷ feasible columns × 100%. If the risk level of the decision table is high, do not minimise; measure coverage against the feasible columns of the full table.
9. Derive one test case per coverage item. Set up every condition and verify every action, including actions that must not occur. A "–" stands for at least two values: choose a concrete one and state it. Practice note: prefer the value most likely to reveal a defect, or vary the choice across test cases.

When there are many conditions, the number of rules grows exponentially; use a minimised table or a risk-based selection of rules (CTFL 4.2.3).

**Illustration** (limited-entry, two conditions, three actions)

| | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| C1 | T | T | F | F |
| C2 | T | F | T | F |
| A1 | X | | | |
| A2 | | X | | |
| A3 | | | X | X |

R3 and R4 have identical actions, differ only in C2 and cover both its values, so they merge into R3' (C1 = F, C2 = –). Minimised table: R1, R2, R3'. Checksum: 1 + 1 + 2 = 4, equal to the 4 rules of the full table. Coverage items: 3 feasible columns (minimised) or 4 (full table, high risk). The test case for R3' must state which value of C2 it uses.

## 2. State transition testing — CTFL 4.2.4, CTAL-TA 3.2.2, FL-4.2.4, TA-3.2.2

Use state transition testing when the reaction to an event depends on the current state: modes, lifecycles of entities, dialogs, protocols, controllers.

**Model**

- A state diagram shows states and valid transitions. A transition is triggered by an event, optionally qualified by a guard condition, and may cause an action. Label: `event [guard condition] / action`; omit guard or action when absent or irrelevant. Transitions are treated as instantaneous.
- A state table is equivalent to the diagram: rows are states, columns are events (with guard conditions where they exist), each cell holds the target state and any action. Empty cells are invalid transitions, which the table shows explicitly and the diagram does not.
- Optional compact form (practice note): for a sparse table (many events, few valid transitions per state), you may instead write one row per state with three columns: state, its valid transitions ("event [guard] / action → target"), and its invalid events. Every state × event cell must appear exactly once, so the invalid transitions stay explicit. Say that the compact form is used.
- If the test basis already contains a model, check that it represents the expected behaviour at the detail needed for testing and contains the test conditions; adapt it or build a new one if not (CTAL-TA 3.2.2). Variants such as extended finite state machines, Harel statecharts or UML state machines can be used.

**Procedure**

1. Build or verify the model; convert it to a state table. State the initial state.
2. For every invalid transition, find the expected behaviour (for example event ignored, error reported, state unchanged). If the test basis is silent, record a test basis defect and an assumption (practice note).
3. Choose the coverage criterion and enumerate its coverage items:

| Criterion | Coverage items | Coverage = |
|---|---|---|
| All states | states | states exercised ÷ all states |
| Valid transitions (0-switch) | single valid transitions | valid transitions exercised ÷ all valid transitions |
| All transitions | every transition in the state table, valid and invalid (i.e. every cell) | valid transitions exercised plus invalid transitions attempted ÷ all valid and invalid transitions |
| N-switch (CTAL-TA) | valid sequences of N+1 consecutive transitions; a 1-switch is an incoming and an outgoing transition at the same state | N-switches exercised ÷ all N-switches |
| Round-trip (CTAL-TA) | loops that start and end in the same state with no other state occurring twice | round trips exercised ÷ all round trips |

4. Derive test cases as event sequences from the initial state. For each step give the event (with data that satisfies or violates the guard), the expected action and the expected resulting state. One test case usually covers several transitions.
5. Attempt at most one invalid transition per test case, to avoid defect masking (one defect preventing detection of another). Practice note: reach the source state through valid transitions, attempt the invalid event, check the expected behaviour and end the test case.
    - Practice note: an invalid transition that the test basis states explicitly (e.g. "event E is not allowed in state S") gets a test case under any criterion. Report it as partial all transitions coverage (cells exercised or attempted ÷ all cells), not as a criterion of its own.
6. Apply BVA to guard conditions with numeric thresholds (CTAL-TA 3.5.1).

**Strength of criteria**

- Full valid transitions coverage guarantees full all states coverage; full all transitions coverage guarantees both. Valid transitions coverage is the most widely used criterion.
- All transitions coverage should be the minimum for mission- and safety-critical software.
- 0-switch and 1-switch coverage are common in practice. Require 2-switch or higher only when unexpected event sequences are a high risk, because the count of N-switches may rise exponentially as N increases.
- Round-trip coverage has been found highly effective at detecting defects. It also suits cyclical processes when combined with scenario-based testing (CTAL-TA 3.5.1).

**Counting rules (derived from the definitions)**

- All transitions: total coverage items = number of states × number of event (and guard) columns; invalid transitions = empty cells.
- 1-switch: for each state, (number of incoming valid transitions) × (number of outgoing valid transitions); sum over all states.
- Practice note: say whether you count an initial pseudo-transition into the initial state, and whether events in a final state are meaningful.

**Illustration**

| State \ Event | E1 | E2 | E3 |
|---|---|---|---|
| S1 (initial) | S2 / A1 | | |
| S2 | | S3 | S1 |
| S3 | | | S1 / A2 |

The same state table in the optional compact form:

| State | Valid transitions | Invalid events |
|---|---|---|
| S1 (initial) | E1 / A1 → S2 | E2, E3 |
| S2 | E2 → S3; E3 → S1 | E1 |
| S3 | E3 / A2 → S1 | E1, E2 |

- States: 3. Valid transitions: 4 (S1–E1, S2–E2, S2–E3, S3–E3). Cells: 9, so invalid transitions: 5.
- One test case E1, E2, E3, E1, E3 (S1 → S2 → S3 → S1 → S2 → S1) achieves 100% valid transitions coverage and therefore 100% all states coverage.
- All transitions coverage additionally needs the 5 invalid transitions, each attempted in a separate test case.
- 1-switches: S1 has 2 incoming × 1 outgoing = 2; S2 has 1 × 2 = 2; S3 has 1 × 1 = 1; total 5.

## 3. CRUD testing — CTAL-TA 3.2.1, TA-3.2.1

Use CRUD testing when several functions create, read, update or delete the same data entities. It targets data integrity violations, access control defects and data inconsistencies, and is used mainly at system level.

**Procedure**

1. Build the CRUD matrix: one column per entity, one row per function; in each cell, the operations (C, R, U, D) the function performs on that entity. Pay special attention to reads, which are often implicit in creates, updates and deletes.
2. Completeness testing (static): check that every entity has all four operations somewhere in the matrix, i.e. its whole lifecycle is implemented. A missing operation is an anomaly to investigate; record it as a test basis defect unless it is justified.
3. Consistency testing (dynamic): design test cases per entity that chain functions to cover its whole lifecycle, so that every operation in the matrix is executed. Include negative test cases, such as reading, updating or deleting an entity that has not been created or has already been deleted.
4. Coverage = operations in the matrix executed by the test suite ÷ all operations in the matrix × 100%. For more rigour, use combinations of operations as coverage items (e.g. after every U, each R that can observe it).

**Template**

| Function \ Entity | Entity 1 | Entity 2 |
|---|---|---|
| F1 | C | R |
| F2 | RU | |
| F3 | D | CRUD |

## 4. Scenario-based testing — CTAL-TA 3.2.3, TA-3.2.3

Use scenario-based testing for workflows, use cases, user journeys and processes. It is typical of system and acceptance testing (end-to-end, from the user's perspective) but also applies at other test levels and to non-functional testing.

**Model**

- Activity diagram: start and end nodes, actions, transitions, decision and merge nodes, fork and join nodes (concurrency), swim lanes.
- Use case: one main scenario (the typical sequence that reaches the user's goal); extensions or alternative scenarios (other sequences that still reach that goal); exceptions (sequences that cannot reach the goal, e.g. due to abnormal use or invalid input).

**Procedure**

1. Build or verify the scenario model; record missing alternatives or exceptions as test basis defects.
2. Identify the scenarios; they are the coverage items. Without loops, every scenario can be tested by its own test case.
3. With loops the number of paths may be infinite; apply simple loop coverage to each loop: skipped (zero iterations), exactly one iteration, more than one (a typical number of) iterations, and the maximum number of iterations where one exists.
4. Prioritise scenarios by risk.
5. Where a scenario contains variables, add EP or BVA coverage for them; one scenario may then need several test cases.
6. Coverage = scenarios executed ÷ scenarios identified × 100%.
7. Combine with round-trip coverage for cyclical processes (CTAL-TA 3.5.1).

## 5. Metamorphic testing (MT) — CTAL-TA 3.3.2, TA-3.3.2

Use MT when expected results are hard to determine (the test oracle problem), and to multiply test cases cheaply when test design and execution are automated. It applies to most test items, to functional and non-functional testing, and is a preferred technique for AI-based systems.

**Concepts**

- A metamorphic relation (MR) is a property of the test item that states how a change to a test case's inputs should be reflected in its expected result.
- A source test case is the test case that follow-up test cases are based on; normally it has been run and has passed, but under the test oracle problem its own expected result may be unknown. Follow-up test cases are derived from it by changing its inputs according to an MR. Several MRs can be combined.

**Procedure**

1. Identify MRs from the test basis or domain properties. Neutral illustrations: for a sorting function, any permutation of the input gives the same output; for a search or filter, adding a further AND-ed criterion can never increase the number of results.
2. Design source test cases; the expected result of a source test case may be unknown.
3. Derive follow-up test cases with each MR.
4. Put each MR's source test case and its follow-up test cases into one test procedure and evaluate them together: pass if the relation holds, fail otherwise. After a failure, debugging must determine which of the individual test cases failed.
5. No recognised coverage measure yields useful exit criteria for MT. Exercising each MR a single time is not enough, since it only partly verifies the expected results. Combine MT with random testing to generate many source and follow-up test cases per MR, and report the MRs and the number of test cases per MR.
