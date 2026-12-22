# Coverage criteria and test sequences

Read this in Steps 5–7 of state-transition-testing, when you count coverage items for the chosen criterion and derive short event sequences. Sources: ISTQB CTFL v4.0.1 section 4.2.4 and ISTQB CTAL-TA v4.0 section 3.2.2. Statements marked "(practice note)" go beyond the syllabi. The example is the request lifecycle in `state-model-construction.md` section 3 (states S1–S4, valid transitions T1–T5, events E1–E5).

## 1. Counting rules

| Criterion | Number of coverage items | Example (4 states, 5 events, 5 valid transitions) |
|---|---|---|
| All states | number of states | 4 |
| Valid transitions (0-switch) | number of filled cells | 5 |
| All transitions | states × event columns (filled and empty cells) | 4 × 5 = 20 (5 valid + 15 invalid) |
| 1-switch | for each state, incoming valid transitions × outgoing valid transitions; add up | S1 2×2, S2 1×2, S3 1×1, S4 1×0 = 4 + 2 + 1 + 0 = 7 |
| N-switch | valid sequences of N+1 consecutive transitions; each (N−1)-switch extended by every valid outgoing transition | 2-switch: 11 |
| Round trip | loops with equal start and end state in which no other state occurs twice | 2 (T2 alone; T1 followed by T4) |

- The counts for 1-switch, N-switch and round trip are derived from the definitions (practice note). Counting by state works as long as a self-transition counts as both an incoming and an outgoing transition of its state (T2 does at S1).
- The entry into the initial state is not a transition; it is not counted as incoming (practice note).
- Counts of N-switches grow quickly: 5 valid transitions, 7 1-switches, 11 2-switches in this tiny model. A complete 2-switch or higher suite is indicated only where unexpected event sequences are a high risk [TA-3.2.2].
- Implications stated by the syllabus: full valid transitions coverage guarantees full all states coverage; full all transitions coverage guarantees both [FL-4.2.4]. 0-switch coverage equals valid transitions coverage [TA-3.2.2].
- All transitions coverage counts exercised valid transitions plus attempted invalid transitions, over all valid and invalid transitions [FL-4.2.4].

## 2. Deriving sequences (practice note)

### 2.1 Valid transitions and all states

1. Start at the initial state with an empty sequence. Mark all valid transitions as uncovered.
2. Take an uncovered transition that leaves the current state and append its event. If none leaves the current state, find the shortest path of valid transitions to a state that has one (breadth-first search over the model) and append that path first.
3. Stop the sequence when you reach a final state or a state with no uncovered transition within reach. Start the next test case from the initial state.
4. Continue until all valid transitions are covered. All states are then covered too.
5. Check the total length. Long sequences hide the point of failure; split a sequence where a failure would be hard to localise.

### 2.2 Invalid transitions (all transitions coverage)

1. For each empty cell, find the shortest valid path from the initial state to the source state.
2. Apply the invalid event, with data that satisfies or violates the guard as the column requires.
3. Check the specified rejection behaviour and that the state did not change; end the test case.
4. One invalid transition per test case, so one defect cannot hide another [FL-4.2.4]. Identical prefixes may be reused by running one setup per test case or by a shared precondition; do not append a second invalid event to a test case.

### 2.3 N-switch and round trips

- For 1-switch, list all pairs of consecutive valid transitions and chain overlapping pairs into one sequence: a sequence of length L covers L−1 pairs. Mark pairs as you cover them. A 2-switch uses triples in the same way.
- For round trips, list the loops of the model (for example by depth-first search that stops when a state repeats); each loop with equal first and last state and no other repeat is a coverage item. Reach its start state, run the loop once and check each step.

### 2.4 Guards and data

- Each guard outcome is its own column and its own coverage item. Choose input data that makes the guard true or false.
- A guard on a number gets boundary values by boundary-value-analysis [FL-4.2.2]; use them as the data of the steps that exercise that guard.
- Where the test object keeps history that the state does not capture, note the precondition needed to start from the initial state each time.

## 3. Worked example

Valid transitions and all states: one sequence TC-1.

| Step | Event | Transition | Expected action | Expected state |
|---|---|---|---|---|
| 1 | E2 | T2 | A2 | S1 |
| 2 | E1 | T1 | A1 | S2 |
| 3 | E4 | T4 | A4 | S1 |
| 4 | E1 | T1 | A1 | S2 |
| 5 | E3 | T3 | A3 | S3 |
| 6 | E5 | T5 | A5 | S4 |

It covers T1–T5 (5/5 = 100% valid transitions) and S1–S4 (4/4 = 100% all states). T1 is used twice because T3 needs S2 again after T4.

All transitions: add one test case per invalid cell, each with a shortest prefix to the source state:

| Source state | Prefix (events) | Invalid events, one test case each | Count |
|---|---|---|---|
| S1 | none | E3, E4, E5 | 3 |
| S2 | E1 | E1, E2, E5 | 3 |
| S3 | E1, E3 | E1, E2, E3, E4 | 4 |
| S4 | E1, E3, E5 | E1, E2, E3, E4, E5 | 5 |

Total 15 invalid-transition test cases; with TC-1, all transitions coverage is 20/20.

1-switch: one sequence of events E2, E2, E1, E4, E2, E1, E4, E1, E3, E5 passes through S1, S1, S1, S2, S1, S1, S2, S1, S2, S3, S4 and covers the consecutive pairs (T2,T2), (T2,T1), (T1,T4), (T4,T2), (T4,T1), (T1,T3), (T3,T5): all 7. It also exercises both round trips, T2 alone and T1 followed by T4.

## 4. Coverage reporting

| Criterion | Exercised / identified | Coverage | Not covered (reason) |
|---|---|---|---|
| All states | 4/4 | 100% | none |
| Valid transitions | 5/5 | 100% | none |
| All transitions (TC-1 and 8 invalid tests) | 13/20 | 65% | 7 invalid cells deferred (listed) |
| 1-switch | 7/7 | 100% | none |

- Report each criterion with numerator and denominator and list every skipped cell.
- Do not state a criterion as met because a larger one is met unless the syllabus statement above covers it.
- Trace each coverage item to the test cases that exercise it, for example "T4: TC-1 step 3, TC-9 step 5".
- Priority (practice note): order the invalid-transition tests by risk of the source state, for example states in which data would be lost or money moved.
