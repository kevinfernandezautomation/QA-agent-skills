# Control flow and data flow analysis

Read section 1 at step 2 and section 2 at step 3. Citations in brackets name the syllabus section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

## 1. Control flow analysis and cyclomatic complexity

Control flow analysis studies the steps a program can follow by means of a control flow graph, usually with a tool [TTA-3.2.1].

### Build the graph
1. Split the unit into basic blocks: maximal sequences of statements with one entry and one exit (practice note).
2. Make each block a node. Draw an edge for every possible transfer of control: fall-through, jump, true and false outcome of a decision, loop back edge, call return where the analysis is inter-procedural.
3. Mark the entry node and each exit node. Count nodes (N), edges (E) and connected components (P). A single unit has P = 1; a set of separately analysed units has one component each.

### Cyclomatic complexity
- Complexity C = E − N + 2P [TTA-3.2.1].
- Cross-check (practice note): for structured code with one entry and one exit, C is the number of decision points plus one, where each case label beyond the first and each condition in a short-circuit operator counts as a decision point if the tool counts that way. Say which counting rule you used.
- Interpretation (practice note): a higher value means more independent paths, which makes the unit harder to understand, test and change, and more likely to contain defects. Use the project's threshold. Where none exists, mark any threshold you apply as provisional and report the value, not only a pass or fail.

Worked example:

```text
1  read n
2  total = 0
3  while n > 0:
4      if n is even:
5          total = total + n
6      n = n - 1
7  return total
```

| Node | Lines | Edges leaving it |
|---|---|---|
| B1 | 1–2 | B2 |
| B2 | 3 | B3 (true), B6 (false) |
| B3 | 4 | B4 (true), B5 (false) |
| B4 | 5 | B5 |
| B5 | 6 | B2 |
| B6 | 7 | exit |

E = 7, N = 6, P = 1, so C = 7 − 6 + 2 = 3. Decision points: the loop condition and the if, so 2 + 1 = 3, which agrees.

### Control flow anomalies to look for [TTA-3.2.1]
| Anomaly | How it shows in the graph | Typical consequence |
|---|---|---|
| Loop with several entry points | A jump into the middle of a loop body | Unpredictable state, hard to reason about |
| Loop that does not terminate | No path from the loop to an exit, or the loop condition cannot change | Hang or resource exhaustion |
| Ambiguous call target | A call whose target depends on the language's dispatch rules | The wrong routine may run |
| Incorrect sequencing of operations | A required step comes after the step that depends on it | Wrong state, missing initialisation |
| Unreachable code | A node with no incoming path from the entry | Dead code, or a condition that is wrong |
| Uncalled function or procedure | A routine with no caller | Dead code, or a missing call |

Each anomaly is a finding with the line range, the path or call involved and a status. Unreachable code can also mean the condition above it is wrong, so check the decision before recommending deletion (practice note).

## 2. Data flow analysis

Data flow analysis collects information about the use of variables. It follows the life of each variable along control flow paths: declared, defined, used, destroyed. Anomalies appear when these actions occur in an unusual order [TTA-3.2.2].

### Procedure
1. List the variables of the unit, including parameters, globals and fields it touches.
2. For each variable, write its action sequence along each relevant path: D (declared), F (defined, that is assigned a value), U (used, in a computation or in a decision) and K (destroyed or out of scope).
3. Check each adjacent pair of actions against the table below.
4. For each suspicious pair, decide whether the path is feasible. A path is feasible if some input drives execution along it.
5. Record the anomaly with variable, lines, path and status.

### Reading action pairs (practice note: the verdicts are a working classification)
| Pair on a path | Meaning | Verdict |
|---|---|---|
| declared, then used | Used before any value was assigned | Defect if the path is feasible |
| defined, then defined | The first value is overwritten and never used | Suspicious; often a lost update or leftover code |
| defined, then destroyed | The value is never used | Suspicious; dead assignment |
| destroyed, then used | Use after the variable's life ended | Defect if feasible |
| destroyed, then destroyed | Second release of the same variable or resource | Defect if feasible |
| defined then used; used then used; used then defined; used then destroyed; destroyed then defined | Ordinary life of a variable | No anomaly |

### Worked example
```text
1  declare a, b, c
2  a = read()
3  a = read()
4  b = a + c
5  c = 1
6  end of scope
```
- Variable a: defined on line 2, defined again on line 3 without a use between: redefinition anomaly (the first value is lost).
- Variable c: used on line 4 before any assignment on that path: use before definition. Line 5 defines it too late.
- Variable b: defined on line 4, destroyed at line 6 without use: dead assignment.

### Limits to state in the report [TTA 3.2.2]
- Tools cannot always tell whether a control flow path is feasible, because some paths depend on values assigned at run time; the tool may report anomalies that cannot occur. Mark these "needs confirmation" and explain what condition would make the path feasible.
- Data held in structures with dynamically assigned variables, such as records and arrays, is difficult for tools to follow. Do not report "no anomalies" for such data; report "not analysed reliably".
