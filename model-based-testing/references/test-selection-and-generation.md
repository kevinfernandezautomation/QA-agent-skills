# Test selection criteria and test case generation from a model

Read this during Steps 6 and 7 of the workflow. Sources: ISTQB CT-MBT v1.1 sections 3.1 to 3.2 and 1.1.2. The procedure for generating by hand and the worked example are practice notes, built on the coverage item definitions of the syllabus.

## 1. The six families — MBT-3.1.1, MBT-3.1.3, MBT-3.2.3

From one model, many test suites can be generated. A selection criterion picks a meaningful subset that fits the objectives [CT-MBT 3.1]. Coverage-based criteria relate generation to coverage items of the model; the others serve randomness, scenarios and project management.

| Family | Coverage items or basis | Full coverage means | Pros | Cons |
|---|---|---|---|---|
| Requirements coverage | Requirements linked to model elements | Every selected requirement is covered by at least one test case | Often mandated by regulation | The meaning must be defined: when a requirement links to several behaviors, is one enough or all? |
| Model coverage | Elements of the model structure, chosen by tester or manager | A chosen share (100% = all) of the defined items is covered | Shows exactly what in the model is not covered; shows completeness | Some structural criteria explode, for example all paths of a workflow |
| Data-related | Equivalence partitions, boundary values, and n-wise (such as pairwise) combinations | Each partition, boundary value or combination of the chosen strength appears | Often required to cover partitions of domains | Can be heavily combinatorial |
| Random | Walks through the model; all alternatives equally likely, or weighted (stochastic) | No fixed measure; stop by number, length or time | Finds unexpected sequences | Long tests with no business meaning |
| Scenario-based and pattern-based | A scenario: an explicit use case or user story; a pattern: a partly defined scenario applied to the model for several tests | Each given scenario or pattern instance is covered | Selects use cases, for example for regression | Extra effort to define and maintain the scenarios and patterns |
| Project-driven | Information added to the model: risks, priorities, equipment, other project aspects | All tests with the chosen attribute are selected | Supports test management | Extra effort to attach the information to the model |

Tools support at least one family, rarely all [CT-MBT 3.1.1].

## 2. Coverage items by kind of model — MBT-3.1.3

| Model | Coverage criterion | 100% means |
|---|---|---|
| Activity diagram or process model | Activity coverage | every activity covered |
| | Branch or gateway coverage | every branch covered |
| | Path coverage | every business scenario covered, with or without loops |
| State transition diagram | State coverage | every state covered |
| | Transition coverage | every transition covered |
| | Transition pair coverage | every consecutive pair of transitions covered |
| | Path coverage | all paths, typically without loops |
| Decision table | Every condition or decision | each covered |
| | Every action | each covered |
| Data domains in the model | Equivalence partition coverage | typically one representative per class |
| | Boundary value coverage | boundary values of ordered partitions |
| Textual model | Statement coverage | every executable statement |
| | Branch coverage | every branch |

Relation to the classic techniques [MBT-3.1.4]: state transition testing, equivalence partitioning, boundary value analysis and decision table testing are all available as criteria on a model. The model can contain their coverage items itself (partitions or boundary values in its data part) or be combined with another representation, such as a decision table or an extra diagram.

Always define "path" before using it (practice note): from which start to which end, whether loops are allowed, and how many times a transition may be repeated. Report the rule with the number.

## 3. Generating test cases by hand (practice note)

Use when no generator is available, or to check the result of a generator.

1. **Define the items.** For each chosen criterion list the coverage items with IDs (S-1, T-1, P-1, REQ-1).
2. **Mark infeasible items.** An item that no path can reach (due to guards, for example) is listed with the reason and excluded from the denominator only with that reason.
3. **Build candidate paths.** Enumerate start-to-end paths under your path rule, or use the paths needed to reach each item.
4. **Select.** Greedy rule: take the path that covers the most uncovered items, break ties by the shortest path and then by the lowest ID; repeat until all feasible items are covered. Write the rule down so that the selection is reproducible [MBT-3.2.3].
5. **Derive the expected results** from the model: state after each step, outputs, data. Do not use the implementation.
6. **Compute the coverage** per criterion: items covered ÷ items identified × 100%. Show both numbers.
7. **Trace** every test to the model elements and requirements it covers.
8. **Check the size.** If the count is far above the budget, change the criterion, add a filter (limit on path length or loops) or combine criteria. Do not drop tests without recording the effect on coverage [MBT-1.1.2, MBT-3.2.3].

## 4. Worked example (neutral): the request lifecycle

Model: the state table in modeling-and-model-quality.md section 2.2. States Draft (initial), Submitted, Approved, Rejected, Closed (final). Transitions: T1 Draft to Submitted (submit), T2 Submitted to Approved (approve), T3 Submitted to Rejected (reject), T4 Rejected to Draft (revise), T5 Approved to Closed (close), T6 Draft to Closed (cancel).

Coverage items:

| Criterion | Items | Count |
|---|---|---|
| State coverage | Draft, Submitted, Approved, Rejected, Closed | 5 |
| Transition coverage | T1, T2, T3, T4, T5, T6 | 6 |
| Transition pair coverage | (T1,T2), (T1,T3), (T2,T5), (T3,T4), (T4,T1), (T4,T6) | 6 |
| Path coverage, no transition repeated, start to final state | P0 = T6; P1 = T1 T2 T5; P2 = T1 T3 T4 T6 | 3 |

Selected test cases:

| Test | Transition sequence | Visited states |
|---|---|---|
| TC-1 | T1 T3 T4 T1 T2 T5 | Draft, Submitted, Rejected, Draft, Submitted, Approved, Closed |
| TC-2 | T6 | Draft, Closed |
| TC-3 | T1 T3 T4 T6 | Draft, Submitted, Rejected, Draft, Closed |
| TC-4 | T1 T2 T5 | Draft, Submitted, Approved, Closed |

Result by criterion:

| Criterion | Test cases used | Covered / identified |
|---|---|---|
| State coverage | TC-1 | 5 / 5 = 100% |
| Transition coverage | TC-1, TC-2 | 6 / 6 = 100% (T1 to T5 by TC-1, T6 by TC-2) |
| Transition pair coverage | TC-1, TC-3 | 6 / 6 = 100% (TC-1 gives five pairs, TC-3 adds (T4,T6)) |
| Path coverage | TC-2 (P0), TC-4 (P1), TC-3 (P2) | 3 / 3 = 100% |

Reading the table: one test is enough for state coverage, two for transition coverage and for pair coverage, three for path coverage; a stronger criterion costs more tests. TC-1 is not one of the three paths because it repeats T1.

Expected results of TC-3 from the model (high-level):

| Step | Event | Expected state | Expected output |
|---|---|---|---|
| 0 | start | Draft | none |
| 1 | submit | Submitted | approver notified |
| 2 | reject | Rejected | requester notified |
| 3 | revise | Draft | none |
| 4 | cancel | Closed | none |

Combining criteria [MBT-3.2.3]:

- Addition (union): all transitions plus the path through the Rejected state gives {TC-1, TC-2} together with TC-3: three tests.
- Composition (intersection): of the three paths P0, P1 and P2, keep only the ones that also pass through Rejected: P2, which is TC-3 alone.

Requirements coverage added on top: with REQ-1 to REQ-5 linked to the transitions as in the table of the model, TC-1 and TC-2 cover REQ-1 to REQ-5 (checked by following the links). Define whether a requirement tied to two transitions needs one or both before you count it as covered [MBT-3.2.2].

## 5. Choosing criteria in practice — MBT-3.1.2, MBT-3.2.3

Questions that decide the choice (practice note):

1. Does a regulation, contract or the test objective name a criterion? Use it.
2. What is the risk of the area? Stronger criteria (pairs, all paths) for high risk, weaker (states, transitions) for low risk.
3. Does the model carry data domains? Add a data-related criterion for the data fields.
4. Is the behavior a known set of user journeys? Add scenario-based selection.
5. Is there time left to look for the unexpected? Add a bounded random walk.
6. Does the plan need ordering by priority or by equipment? Add project-driven selection.

Constraints that also matter: what the tool offers, how the model is built, and how much experience the tester has with the criteria. A model that is formally correct can still explode in size with some generator algorithms [CT-MBT 3.1.2]. A single criterion or a combination is the main means to keep the number of tests in check [CT-MBT 3.2.3].

Small changes to the model can give a completely different set of paths for the same criterion. Therefore the model is the master, the generated tests are derived, and the criteria and reasons are documented so that a reviewer can reproduce the selection [CT-MBT 3.2.3].

## 6. Degree of automation — MBT-3.2.1

| Degree | Meaning | Remark |
|---|---|---|
| Manual | The tester follows paths in the model and writes the tests by hand | Lowest maturity; misses the efficiency and effectiveness gains of generation |
| Semi-automated | A tool generates, manual steps are needed in between or at the end, for example to select tests | Common in practice |
| Automated | A tool generates the tests and they can be used as they are | Highest gain; requires a complete model and a suitable generator |

State which degree was used in the Summary of the output.
