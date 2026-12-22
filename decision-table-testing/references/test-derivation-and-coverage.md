# Test derivation and coverage

Read this in Steps 7–9 of decision-table-testing, when you turn columns into test cases, decide the concrete value behind each –, handle extended-entry tables and report coverage. Sources: ISTQB CTFL v4.0.1 section 4.2.3 and ISTQB CTAL-TA v4.0 section 3.3.1. Statements marked "(practice note)" go beyond the syllabi.

## 1. From column to test case

- The coverage items are the columns with feasible combinations of conditions; exercising all of them gives 100% coverage [FL-4.2.3].
- One column becomes one test case. Implement every condition as concrete test data and every action as an observable check [TA-3.3.1].
- Fields of a test case (practice note): ID, title that names the rule, covered coverage item, preconditions, input values (one per condition), expected result per action, oracle (B-n), priority.
- Expected result: list every action of the column that must occur, and every action of the table that must not occur. Missing "must not" checks let a defect that triggers an extra action pass.
- Make conditions observable. A condition such as "voucher presented" needs data that creates it; an action such as "free shipping" needs a place to read it. If an action cannot be observed, record the limit in the test basis defects.

## 2. Values behind a –

A – stands for at least two values, so you must decide how to implement it in each test case [TA-3.3.1]. Practice note:

1. Choose a concrete value and state it in the test case, so that the test is repeatable.
2. Prefer the value most likely to expose a defect: the one where a wrongly implemented dependence would show. For example, if a voucher should have no effect below the threshold, the value "voucher presented" tests that claim, and "no voucher" does not.
3. Vary the choice between test cases when several rules have a –, so different values are exercised over the suite.
4. Where a wrong dependence would be costly, use every value of the – in separate test cases. That is the same as not minimising; at high risk, return to the full table [TA-3.3.1].

## 3. Extended-entry tables

- Each value of a multi-valued condition is a rule dimension. Choose one concrete representative value per value or partition (practice note).
- Partitions of a numeric condition: use boundary-value-analysis to find the boundary values; put them into the test cases as the input for that condition. One test case may then carry the coverage item of its column and a boundary value item, and the title names both.
- Do not multiply the table by boundary values; they test the threshold, not the combination logic (practice note).

## 4. When there are too many rules

- If minimisation is not allowed and the full table is large, select rules by risk and say so [FL-4.2.3]. Practice note on selection criteria: rules with high-impact actions, rules for the most frequent situations, rules where the test basis is unclear, rules next to known defect-prone areas.
- List every rule not exercised with the reason. Coverage stays measured against all feasible columns, so a selected subset shows a figure below 100%.
- Practice note: a pairwise selection of condition values (see combinatorial-testing) is not a decision table coverage criterion; use it only for conditions that the rules do not distinguish, and say so.

## 5. Worked test cases

Using the minimised table in `minimisation-and-checksum.md` (6 columns). The threshold is a boundary value of the order value. Order value T = at the threshold, F = one step below it (boundary-value-analysis, 2-value items).

| Test case | Covers | C1 member | C2 value | C3 voucher | Expected |
|---|---|---|---|---|---|
| TC-1 | R1 | T | at threshold | T | A1 and A3 occur; A2 does not |
| TC-2 | R2 | T | at threshold | F | A1 occurs; A2 and A3 do not |
| TC-3 | R3-4 | T | one step below | T (chosen for –) | A2 occurs; A1 and A3 do not |
| TC-4 | R5 | F | at threshold | T | A2 and A3 occur; A1 does not |
| TC-5 | R6 | F | at threshold | F | A2 occurs; A1 and A3 do not |
| TC-6 | R7-8 | F | one step below | T (chosen for –) | no action occurs |

- The voucher is presented in TC-3 and TC-6 because the risk is that a voucher wrongly gives free shipping below the threshold.
- The values "at threshold" and "one step below" are the two 2-value items of the threshold boundary; name them in the titles of the test cases that carry them.
- Test data requirements: customers with and without membership, orders at the threshold and one step below, a valid voucher. Use synthetic data (practice note).

## 6. Coverage report

Coverage = feasible columns exercised ÷ feasible columns identified [FL-4.2.3, TA-3.3.1]. Report it per table.

| Table | Exercised / feasible | Coverage | Not covered (reason) |
|---|---|---|---|
| Minimised (medium risk) | 6/6 | 100% | none |
| Full (if high risk) | 8/8 | 100% | none |
| Full, two rules left out for time | 6/8 | 75% | R4, R8: deferred by risk, listed |

- Do not mix tables: coverage of the minimised table is not coverage of the full table.
- Show the removed infeasible rules next to the figures, so the denominator can be checked.
- Trace each coverage item to its test case and each test case to its B-n; every B-n in scope should appear in at least one column's actions.

## 7. Execution and results

- If you can run the tests, execute each against the test object and compare every action with the expected result. On a mismatch, first confirm the oracle in the test basis; if the oracle is right, describe the failure for **defect-reporting** and name the rule (column) that failed.
- A failure that appears only for one value of a – tells you the – was not irrelevant. Report it as such and add the other value as a test case.
- If you cannot run the tests, give the test cases as a table of input values and expected actions that someone else can execute (practice note).
