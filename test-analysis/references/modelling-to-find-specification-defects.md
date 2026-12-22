# Modelling to find specification defects

Read this file at workflow step 5. Build a model whenever the test basis contains rules with combined conditions, state- or mode-dependent behaviour, value ranges or classes, entity lifecycles, multi-step flows, or its own models; nearly every test basis does. It is based on CTAL-TA 5.2.1, with the decision table and state table layouts of CTFL 4.2.3 and 4.2.4. Lines marked "(practice note)" are additions that go beyond the syllabus.

## Why model during test analysis

Specifications are usually informal text. Re-expressing that text as a model forces every case to be stated explicitly. Gaps, overlaps and conflicts that a reader skims over become visible. A review checks the text in its original form, while modelling transforms it, so the two approaches find different defects. Modelling also helps you propose solutions to the defects you find (CTAL-TA 5.2.1).

In this skill a model is **analysis evidence**: it exists to find defects in the test basis and to clarify test conditions. Do not derive test cases, coverage items or test data from it here. That is the job of test-design, which can reuse the model.

## Choose the model from what the text contains

The mapping of text signals to models is a practice note. The model families and the defects they reveal come from CTAL-TA 5.2.1.

| Signal in the test basis | Model to build | Defects it reveals |
|---|---|---|
| Inputs or outputs described by ranges, classes or categories | Domain (partition) model: a data-based model | Overlapping partitions, gaps in the domain, empty partitions, boundaries stated inconsistently |
| Several parameters whose values interact | Combinatorial model (parameters and their values): a data-based model | Missing or incorrect combinations of parameters; combinations that are unstated or infeasible |
| Business rules of the form "if A and B then X" | Decision table: a rule-based model | Missing combinations of conditions, missing actions, overlapping or inconsistent rules, infeasible rules, redundancy, overly complex logic |
| An entity that is created, viewed, changed and removed | CRUD matrix (entities × operations × actors or processes): a behaviour-based model | Incomplete or inconsistent entity lifecycles, such as an entity that can be created but whose deletion or retention is never stated, or one that is read before any operation creates it |
| Behaviour that depends on a status, mode or history | State model (states, events, transitions, guards, actions): a behaviour-based model | Missing or wrong states, missing or faulty transitions, incorrect guards or actions, unreachable or redundant states, nondeterminism, deadlocks |
| Step sequences, use cases or workflows | Scenario or activity model: a behaviour-based model | Missing, unreachable or dead-end steps, wrong order, decision guards that overlap or are incomplete, missing synchronisation, missing exception handling, endless loops |
| Outputs whose exact values are hard to know, but where it is known how a change to an input should change the output | Metamorphic relations: a rule-based model | Defects in the stated rules: omissions, inconsistencies, ambiguities or redundancies, for example no statement of how the output should change when an input changes |

Any model can also reveal inconsistent naming, inconsistent data values (for example boundaries), mismatched inputs and outputs, and missing, ambiguous or unnecessary information (CTAL-TA 5.2.1).

## Procedure

1. **Extract** the model elements from the text and link each one to its TB ID. This keeps the traceability that CTAL-TA 5.2.1 calls for.
2. **Build the smallest model** that covers the elements: a table or a short text notation is enough (practice note).
3. **Apply the completeness rules** for that model type (see the next section).
4. **Log each anomaly** as a finding (F-n). Put the model cell or element in the location field, choose the defect type, and propose a resolution.
5. **Turn decisions into questions** (Q-n) for the product owner where the model shows that a choice is missing.
6. **Append the model** to the output under "Traceability and coverage", so reviewers and the test designer can reuse it. Keep it in the natural form of its technique:
   - Decision table: the conditions and the actions form the rows, and each column is one decision rule (CTFL 4.2.3). Use "T", "F", "–" for irrelevant and "N/A" for infeasible conditions, and "X" for actions that occur (blank for actions that do not).
   - State table: the rows are states and the columns are events, with any guard conditions; each cell holds the target state and any action (CTFL 4.2.4). In CTFL an empty cell means an invalid transition, so mark a cell the test basis does not define with "?" and the finding ID, so that a gap is not mistaken for an invalid transition (practice note).
   - CRUD matrix: entities as rows and operations as columns, with the actor or process in each cell (practice note).
   - Keep cell contents to short codes, values or IDs, and explain longer content in notes under the model (practice note). For a very large model, splitting it by feature or listing one row per state and event pair is an optional alternative.

## Completeness rules per model (practice note)

The checks are drawn from the defect patterns in CTAL-TA 5.2.1.

- **Domain model.** The partitions of each input together cover the whole stated domain and do not overlap. No partition is empty. Each boundary is stated once, with an explicit inclusive or exclusive bound. Invalid partitions have defined behaviour.
- **Decision table.** List every condition and its possible values. The number of combinations is the product of the numbers of values. Every feasible combination has exactly one defined set of actions. Mark infeasible combinations as infeasible, with a reason; never leave them blank. Two rules that cover the same combination must have the same actions, or they are inconsistent.
- **State model.** Every state has a defined response, or a defined "ignored or invalid" response, to every relevant event. Every state is reachable from the initial state. The final states are intended. No state has two transitions on the same event whose guards are not mutually exclusive. Guards are complete.
- **CRUD matrix.** Each entity has at least one create and one read operation. Delete, archive or retention behaviour is stated or explicitly excluded. Each operation has an authorised actor.
- **Scenario or activity model.** Every decision has exhaustive and mutually exclusive outcomes. Every path reaches an end. Every step has an error or exception outcome where one can occur. Parallel branches state how they join.

## Defects in models that are part of the test basis

When the test basis already contains models, review them for these defect patterns (CTAL-TA 5.2.1):

- **State transition diagrams:** states that are missing or wrong; improper transitions; wrong guards or actions; unreachable or redundant states; nondeterminism.
- **Activity diagrams:** missing, unreachable or dead-end actions; actions in the wrong order; guard conditions in decision nodes that are wrong, not mutually exclusive or incomplete; missing synchronisation points; parallel flows synchronised in a way that allows unintended behaviour.
- **Decision tables:** overlapping, inconsistent or infeasible rules; incompleteness, such as missing combinations of conditions or a combination without actions.
- **All models:** syntax errors, typos, duplicate elements and inconsistent naming.

## Minimal illustrations

These neutral illustrations show the mechanics only.

**Domain overlap.** The text says that an input field accepts integers 1–100, that values 1–50 get treatment P, and that values 50–100 get treatment Q. A domain model with the partitions [1..50] → P and [50..100] → Q shows that 50 belongs to both. Log a finding, location TB-n, value 50: a Contradiction if P and Q cannot both apply, otherwise an Ambiguity. Ask the question "Does 50 receive P, Q or both?"

**Missing rule.** Two Boolean conditions, C1 and C2, give 2 × 2 = 4 combinations. The text defines actions for (T,T), (T,F) and (F,F) only. The decision table shows that (F,T) has no action. Log a finding: Omission, unless the text explains why (F,T) is infeasible.

**Missing transition.** The states are A, B and C. The text defines what event E does in A and in B, but says nothing about E in C. Log a finding: Omission, and ask whether E in C is ignored, rejected or causes a transition.
