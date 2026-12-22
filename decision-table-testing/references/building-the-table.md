# Building the decision table

Read this in Steps 2–5 of decision-table-testing, while you extract conditions and actions, enumerate the full table and look for defects in the rules. Sources: ISTQB CTFL v4.0.1 section 4.2.3 and ISTQB CTAL-TA v4.0 section 3.3.1. Statements marked "(practice note)" go beyond the syllabi. The illustrations are neutral.

## 1. Notation

| Item | Symbol | Meaning |
|---|---|---|
| Condition | T | the condition is satisfied [FL-4.2.3] |
| Condition | F | the condition is not satisfied [FL-4.2.3] |
| Condition | – | the value is irrelevant for the outcome of that rule [FL-4.2.3] |
| Condition | N/A | the condition is infeasible for that rule [FL-4.2.3] |
| Action | X | the action should occur [FL-4.2.3] |
| Action | blank | the action should not occur [FL-4.2.3] |

- Rows are conditions, then actions. Each column is one decision rule: a unique combination of condition values together with its actions [FL-4.2.3].
- Limited-entry: all values Boolean. Extended-entry: some conditions or actions take several values, such as ranges, partitions or discrete values [FL-4.2.3]. For an extended-entry action, write the value (for example 10%) in the cell instead of X.
- Practice note: with long names, use C1, A1 in the table and a legend above it. Keep cells to a code or value; put descriptions and oracles in the coverage item list.

## 2. Extracting conditions and actions from prose (practice note)

1. Read each B-n and underline what must be true ("if the order is at least …", "for members", "unless a voucher is presented").
2. Write each as a neutral yes/no condition, or as a short list of values when there are more than two. Phrase conditions positively; avoid pairs such as "is a member" and "is not a member".
3. Read again for outcomes: amounts, messages, state changes, flags set, items shipped or withheld. Each distinct outcome is an action; a variable outcome (a discount percentage) can be one extended-entry action.
4. Watch for hidden conditions: "otherwise", "except", "by default", "in all other cases". An implicit "otherwise" is a rule that must be written out.
5. Watch for conditions mentioned in only one place. A condition that no rule distinguishes is not part of the table; one that the rules use inconsistently is a defect.
6. Split a numeric condition into partitions (for example below, at or above a threshold). Decide whether each value is a partition of its own; the number of values drives the rule count.

## 3. Enumerating the full table

- Count: number of rules = product of the number of values of all conditions [TA-3.3.1]. Three Boolean conditions give 8; two Boolean conditions plus one with three values give 12.
- Enumerate in a fixed order so nothing is skipped: the first condition changes slowest, the last fastest. For Boolean conditions this is a binary count.
- Before going on, check that the number of columns equals the product. A mismatch means a missing or duplicated rule.
- If the test basis contains a table, analyse it the same way: count its rules, check for combinations not covered and for combinations covered twice [TA-3.3.1].

### Worked example (full table)

Test basis:

- B-1: a member whose order reaches the threshold gets a 10% discount.
- B-2: a member whose order is below the threshold gets a 5% discount.
- B-3: a non-member whose order reaches the threshold gets a 5% discount.
- B-4: a non-member whose order is below the threshold gets no discount.
- B-5: a voucher gives free shipping when the order reaches the threshold; below the threshold the voucher has no effect.

Conditions: C1 customer is a member; C2 order reaches the threshold; C3 voucher presented. Actions: A1 10% discount; A2 5% discount; A3 free shipping. Rules: 2 × 2 × 2 = 8.

| | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
|---|---|---|---|---|---|---|---|---|
| C1 | T | T | T | T | F | F | F | F |
| C2 | T | T | F | F | T | T | F | F |
| C3 | T | F | T | F | T | F | T | F |
| A1 | X | X | | | | | | |
| A2 | | | X | X | X | X | | |
| A3 | X | | | | X | | | |

Every rule has an action set determined by B-1 to B-5, so there is no gap. All 8 combinations are feasible.

## 4. Defect patterns in the rules (practice note)

Decision tables help find gaps and contradictions in the requirements [FL-4.2.3].

| Pattern | How it shows in the table | Record as |
|---|---|---|
| Gap | a feasible rule whose actions no B-n determines (the case nobody wrote down) | test basis defect; assumed action tagged A-n |
| Contradiction | two statements give one combination different actions | test basis defect; ask which statement wins |
| Overlap | two rules of a given table apply to one combination (often after careless merging or in a source table that is already collapsed) [TA-3.3.1] | test basis defect or correction of your own merge |
| Implicit rule | an "otherwise" or default whose behaviour is not stated | gap, until stated |
| Unused condition | a condition that changes no action in any rule | question: is it irrelevant, or is an action missing? |
| Always-true or always-false condition | a condition value that the other conditions rule out | candidate infeasible rule |
| Unobservable action | an action that cannot be checked | test design problem; ask for an observable effect |

Examples on the worked table above:

- If B-4 were missing, R7 and R8 would be gaps: nothing says what a non-member below the threshold receives.
- If a further paragraph said "non-members receive a discount only when they present a voucher", it would contradict B-3 for R6: B-3 gives a 5% discount, the paragraph gives none.

## 5. Infeasible rules

- A rule is infeasible when its combination of condition values can never occur. Remove such columns or mark their conditions N/A [FL-4.2.3].
- Typical causes: conditions that exclude one another (age under 18 and age 65 or over cannot both be true); a value that logically implies another; a state the system cannot reach.
- Each removal needs a one-line reason from the test basis or from the domain, and you record the number removed. Without that evidence an apparently impossible rule is a gap in your knowledge, not an infeasible rule; ask or assume and record (practice note).
- Practice note: list removed rules in the output so a reviewer can disagree.
- Infeasible rules are normally disregarded when merging rules [TA-3.3.1].

## 6. Extended-entry tables (practice note)

- A condition with k values contributes a factor k to the rule count. Do not collapse k values into Boolean unless the test basis treats them alike.
- Example: C1 Boolean, C2 with values low, mid, high, C3 Boolean: 2 × 3 × 2 = 12 rules.
- Express the values of a numeric condition as partitions; test the borders of those partitions with boundary-value-analysis.
- An action with several values (for example the discount percentage) is written as the value in the cell; a rule with no discount shows 0% or blank, and the legend says which.
