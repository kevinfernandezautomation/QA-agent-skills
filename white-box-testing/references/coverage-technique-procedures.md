# Coverage technique procedures

Read this at steps 3–5 and 7 of the workflow. Citations in brackets name the syllabus section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

## 1. Control flow model

1. Number every executable statement (S-n). A decision is a statement too.
2. Mark each decision (D-n): if, case/switch, loop condition, conditional expression, and short-circuit operators inside a predicate. Write its predicate and split it into atomic conditions (C-n), the smallest Boolean parts that contain no further logical operator.
3. Build the control flow graph. Choose the node convention (practice note: one node per maximal straight-line sequence, called a basic block) and write it down. The number of branches depends on that choice, so every coverage denominator must be computed with the same convention [CTFL 4.3.2].
4. A branch is a transfer of control between two nodes, either unconditional (straight-line code) or conditional (a decision outcome) [CTFL 4.3.2]. List every branch with an ID.
5. List the decision outcomes: true and false for an if, one per label for a case statement, and for a loop one flow when the loop condition is true and one when it is false [TTA 2.3]. A case statement without a default still has an implicit "no label matched" outcome (practice note).

Worked example used below (neutral illustration). A = amount greater than 100, B = account holder is a member, C = account is not overdue.

```text
1  result = "standard"
2  if A and (B or C):        # D-1, atomic conditions A, B, C
3      result = "reduced"
4  return result
```

Blocks: N1 = lines 1–2, N2 = line 3, N3 = line 4. Branches: b1 = N1→N2 (true), b2 = N1→N3 (false), b3 = N2→N3 (unconditional). Statements: 4. Decision outcomes: 2.

## 2. Statement testing

- Coverage items are the executable statements [TTA-2.2.1, FL-4.3.1].
- Procedure: pick a path, mark the statements it exercises, pick the next path through the unmarked statements, stop at the target or when no unmarked statement is reachable.
- Example: one test with A true and (B or C) true exercises lines 1–4, so statement coverage is 4/4 = 100%.
- Weakness shown by the example: the false outcome of D-1 was never taken, so a missing else-behaviour or a wrong predicate that always evaluates true goes unnoticed.

## 3. Decision and branch testing

- Coverage items are the decision outcomes (decision testing) or all branches, unconditional and conditional (branch testing) [TTA-2.3.1, FL-4.3.2].
- Procedure: for each decision, write one test that takes the true outcome and one that takes the false outcome; for case statements one test per label and the default; for loops one test that enters the body and one that skips or leaves it. One test case may exercise several outcomes [TTA 2.3].
- Example: the test above exercises b1 and b3 = 2/3 branches (67%) and 1/2 decision outcomes (50%) while reaching 100% of the statements. A second test with A false takes b2: 3/3 and 2/2.
- Branch and decision testing are often used interchangeably because the same tests achieve both. They differ for a program with no decisions: decision coverage is 0/0 and undefined, whereas the one branch from entry to exit gives 100% branch coverage with a single test [TTA 2.3]. Some standards require one test for such code so the two measures agree [TTA 2.3].
- Branch coverage subsumes statement coverage; the reverse does not hold [CTFL 4.3.2].
- Loops (practice note): the criterion needs one entry and one exit. Add a test with more than one iteration when the loop body updates state that the condition reads.

## 4. Modified condition/decision testing (MC/DC)

The criterion: every atomic condition has been shown to independently affect the decision outcome [TTA-2.4.1]. It is more rigorous than decision testing and needs far fewer tests than multiple condition testing when a decision has several atomic conditions [TTA 2.4]. For N independent atomic conditions, N+1 tests is the minimum and 2N the maximum (practice note).

Procedure:
1. Write the truth table of the decision over all combinations of its atomic conditions (practice note: for decisions with many conditions, generate the table with a tool or split the decision first).
2. For each atomic condition, list the independence pairs: two rows that differ in that condition only and have different decision outcomes.
3. Select the smallest set of rows that contains at least one pair for every condition. Rows can serve several pairs.
4. Convert the rows into concrete inputs and expected results (step 5 of the workflow).

Example, `A and (B or C)`:

| Row | A | B | C | Decision | Pairs it belongs to |
|---|---|---|---|---|---|
| 1 | T | T | T | T | A with row 5 |
| 2 | T | T | F | T | A with row 6; B with row 4 |
| 3 | T | F | T | T | A with row 7; C with row 4 |
| 4 | T | F | F | F | B with row 2; C with row 3 |
| 5 | F | T | T | F | A with row 1 |
| 6 | F | T | F | F | A with row 2 |
| 7 | F | F | T | F | A with row 3 |
| 8 | F | F | F | F | none |

B and C each have exactly one pair, so rows 2, 3 and 4 are mandatory; A needs one more row, 6 or 7. A minimal MC/DC set is rows 2, 3, 4, 6: four tests, which is N+1 for N = 3. Row 8 is never needed.

Concrete values for rows 2, 3, 4, 6: (amount 150, member, overdue), (150, not member, not overdue), (150, not member, overdue), (50, member, overdue).

Difficulties [TTA 2.4]:
- Coupled conditions: when one variable occurs more than once in a decision, changing one occurrence may change another, so a clean independence pair may not exist. Record the coupling; options are to rewrite the decision with distinct conditions, to use the variant of the criterion that the applicable standard allows, or to document the condition as not demonstrable (practice note).
- Short-circuit evaluation: if a condition is not evaluated in a row, that row cannot show its influence. Check each pair against the evaluation order of the language.

## 5. Multiple condition testing

- Coverage items are the combinations of atomic condition values per decision. With N unique, mutually independent atomic conditions, full coverage of one decision needs 2^N combinations [TTA-2.5.1]. One test case may exercise several combinations across different decisions, so 2^N separate tests are not always needed [TTA 2.5].
- Procedure: the truth table is the list of coverage items. Tick each row exercised by a test. Coverage = exercised combinations ÷ all combinations over all decisions in the test object [TTA 2.5].
- Applicability: high-risk software and embedded software expected to run reliably for long periods [TTA 2.5]. The number of tests grows quickly, so MC/DC is the practical choice for decisions with several conditions [TTA 2.5].
- Short-circuit evaluation reduces the combinations that can actually be exercised, depending on order and grouping [TTA 2.5]. Example: with left-to-right short-circuit evaluation, `A and (B or C)` has four distinct evaluated outcomes (A false; A true and B true; A true, B false, C true; A true, B false, C false), not eight. State which combinations are unreachable for this reason and compute the denominator accordingly.

Test counts for the example: statement 1, decision or branch 2, MC/DC 4, multiple condition 8 (4 when short-circuit evaluation removes the unevaluated combinations).

## 6. Measuring and reading coverage

| Measure | Formula | Source |
|---|---|---|
| Statement coverage | statements exercised ÷ total executable statements | [FL-4.3.1] |
| Decision coverage | decision outcomes exercised ÷ total decision outcomes | [TTA 2.3] |
| Branch coverage | branches exercised ÷ total branches | [FL-4.3.2] |
| MC/DC | atomic conditions with an exercised independence pair ÷ atomic conditions (practice note: report as k of N) | [TTA-2.4.1] |
| Multiple condition coverage | atomic condition combinations exercised ÷ combinations over all decisions | [TTA 2.5] |

Reading a figure:
- Show numerator and denominator and the node convention. "80%" without them is not checkable.
- Coverage items exercised are those a listed test case exercises; do not assume.
- With a coverage measuring tool, record the tool's configuration (which criterion, which files); different tools count the same code differently (practice note).
- High coverage says the structure was exercised, not that the expected results were checked or that the requirements are met (practice note).
