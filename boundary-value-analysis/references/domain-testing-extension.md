# Domain testing: when partitions involve more than one variable

Read this in Step 2 or 3 of boundary-value-analysis when the partitions are defined by an expression over one or more interacting variables, for example "a + b is at most 10" or "height above 1.29 AND weight ÷ height² at least 30". Source: ISTQB CTAL-TA v4.0 section 3.1.1 [TA-3.1.1]. Statements marked "(practice note)" go beyond the syllabi.

Domain testing generalises equivalence partitioning and BVA to such domains and can be applied at any test level [TA-3.1.1]. It looks for defects in how the partitions are implemented, such as a wrong comparison operator or a wrong constant. Plain BVA on each variable separately cannot do this, because the border depends on several variables at once.

## 1. Borders

- The partition is written as atomic conditions joined by AND, OR and NOT. Every atomic condition defines one **border**.
- A **closed border** comes from ≤, ≥ or =; an **open border** comes from <, > or ≠.
- The example above has two borders: height > 1.29 is open and weight ÷ height² ≥ 30 is closed.

## 2. Types of points

Each type of point is defined relative to one border, so the same value can be an ON point for one border and an IN point for another.

| Point | Closed border | Open border |
|---|---|---|
| ON | lies on the border | lies inside the partition, closest to the border at the given precision |
| OFF | lies outside the partition, closest to the border at the given precision | lies on the border |
| IN | belongs to the partition and is not an ON point | same |
| OUT | lies outside the partition and is not an OFF point | same |

## 3. Coverage criteria

| Border operator | Simplified domain coverage | Reliable domain coverage |
|---|---|---|
| <, ≤, >, ≥ | one ON and one OFF point | one ON, one OFF, one IN and one OUT point |
| = | one ON point and two OFF points on different sides of the border | same as simplified |
| ≠ | one OFF point and two ON points on different sides of the border | same as simplified |

- Each OFF point must be as close as the precision allows to its ON point.
- The number of coverage items grows linearly with the number of borders. Reduce it by sharing: all borders of one partition can use a common IN point, and the ON and OFF points of one border can serve as OFF and ON points of the border of the adjacent partition [TA-3.1.1].
- Reliable domain coverage needs somewhat more coverage items than simplified coverage and finds considerably more domain defects [TA-3.1.1]. Practice note: use it for high-risk domains and simplified coverage for medium risk.
- Coverage = points exercised ÷ points required (the general coverage definition applied to these items) (practice note).

## 4. Procedure (practice note)

1. Write each partition as a Boolean expression and list its borders, marking each open or closed.
2. Fix the precision of each variable.
3. For each border, choose the points the selected criterion requires. For several variables, keep every variable not named in that border at a value that satisfies the rest of the expression, so that the border under test is the only one in question.
4. Share points where the rules above allow, and keep a note of which border each point serves.
5. Take the expected result of each point from the test oracle: inside or outside the partition, and the processing that follows.
6. Test invalid partitions in separate test cases, one invalid condition at a time, as in BVA.

## 5. Illustrations (neutral, integer precision)

- **One variable, closed borders.** Partition 1 ≤ x ≤ 100 has borders x ≥ 1 and x ≤ 100, both closed. Simplified coverage: ON 1 with OFF 0, and ON 100 with OFF 101. These are the same values as 2-value BVA, which shows that BVA is the one-variable case. Reliable coverage adds an IN point such as 50, shared by both borders, and an OUT point per border, for example −20 and 150.
- **One variable, open border.** Partition x > 0 has an open border. ON is 1 (inside, closest to the border) and OFF is 0 (on the border).
- **Equality border.** Partition x = 7: ON 7, OFF 6 and 8 on both sides.
- **Two variables.** Partition a + b ≤ 10 (closed border). ON point (4, 6); the closest OFF point to it is (4, 7). IN point (2, 3); OUT point (9, 9). The same sum could be reached with other pairs; fix one pair per point and say which. To expose a defect that uses the wrong variable in the sum, add a second ON and OFF pair that moves the other variable, for instance ON (7, 3) and OFF (8, 3) (practice note).

## 6. Choosing between BVA and domain testing (practice note)

| Situation | Use |
|---|---|
| Limits stated on one variable at a time | BVA in the main workflow |
| A border defined by a relation between variables (sum, ratio, difference, product) | Domain testing |
| Several borders of one partition, shared with its neighbour | Domain testing with shared points |
| A derived value whose computation must be checked | Partition the derived value, then use domain testing on the source variables |
