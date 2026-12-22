# State model construction

Read this in Steps 2–4 of state-transition-testing, while you find states, events, guards and actions, build the state table and check the model for defects. Sources: ISTQB CTFL v4.0.1 section 4.2.4 and ISTQB CTAL-TA v4.0 section 3.2.2. Statements marked "(practice note)" go beyond the syllabi.

## 1. Elements of the model

| Element | Meaning |
|---|---|
| State | a situation in which the test object reacts to events in its own particular way; it hides internal detail [TA-3.2.2] |
| Event | what initiates a transition: a user action, a message, a signal, a timeout |
| Guard condition | a condition that further qualifies an event; the transition happens only if it holds [FL-4.2.4] |
| Action | what the software does as a result of a transition [FL-4.2.4] |
| Transition | a change from one state to another, triggered by an event; treated as instantaneous [FL-4.2.4] |

- Label: `event [guard condition] / action`. Omit the guard or action when it does not exist or does not matter to the tester [FL-4.2.4].
- In the diagram the nodes are states and the edges are transitions [TA-3.2.2]. A transition may lead back to the same state (a self-transition).
- Stateful systems include embedded systems, dialog-based systems, control systems and systems that deal with entities and their lifecycles [TA-3.2.2].

## 2. Finding the elements in prose (practice note)

1. States: nouns and adjectives that name a situation or status ("draft", "locked", "waiting for payment"). Two situations are different states only when the same event produces different reactions in them.
2. Events: verbs and triggers ("submit", "cancel", "time limit expires", "message arrives"). Include system-internal events such as timeouts when the test basis defines them.
3. Guards: "if", "only when", "provided that" attached to an event. Split a rule such as "submit works when all fields are filled, otherwise an error is shown" into the same event with two guard outcomes.
4. Actions: outputs, messages, notifications, data changes and other effects of a transition that a test can observe.
5. Initial state: the state at creation or start. Final states: those the test basis says end the lifecycle.
6. Data that does not change behaviour is not a state. A counter that matters only when it reaches a limit belongs in a guard, not in a new state per value (practice note).
7. Too many states usually means data is being treated as state; too few means two situations with different reactions are merged.
8. Keep the model at the level of detail the tests need [TA-3.2.2]. If the test basis already has a model, check that it contains the test conditions and adapt it if not.

## 3. Building the state table

- Rows are states. Columns are events, each together with its guard condition if there is one. Cells represent transitions and hold the target state and the resulting action, if defined [FL-4.2.4].
- Fill a cell for each valid transition. Leave the others empty: an empty cell is an invalid transition [FL-4.2.4].
- Count: cells = states × columns. Valid transitions = filled cells. Invalid transitions = empty cells.
- Compact form (practice note): when many events are rarely valid, one row per state with the columns "valid transitions" (`event [guard] / action → target`) and "invalid events" holds the same information. Every cell must still be accounted for.

### Worked example

A request moves through four states. S1 Draft (initial), S2 Submitted, S3 Approved, S4 Closed (final). Events: E1 submit [all mandatory fields filled], E2 submit [a mandatory field is empty], E3 approve, E4 reject, E5 close. Actions: A1 notify the reviewer, A2 show an error, A3 record the approval, A4 return to the author with a reason, A5 archive.

Transitions, one per line:

- T1: `S1 --E1--> S2 / A1`
- T2: `S1 --E2--> S1 / A2` (self-transition)
- T3: `S2 --E3--> S3 / A3`
- T4: `S2 --E4--> S1 / A4`
- T5: `S3 --E5--> S4 / A5`

| State \ Event | E1 | E2 | E3 | E4 | E5 |
|---|---|---|---|---|---|
| S1 Draft (initial) | S2 / A1 | S1 / A2 | | | |
| S2 Submitted | | | S3 / A3 | S1 / A4 | |
| S3 Approved | | | | | S4 / A5 |
| S4 Closed (final) | | | | | |

20 cells: 5 valid transitions, 15 invalid transitions.

## 4. Expected behaviour of invalid transitions

The state table shows invalid transitions explicitly [FL-4.2.4]; the test basis may or may not say what happens. Record the expected behaviour per empty cell:

| Behaviour | Typical expected result |
|---|---|
| Ignored | no visible effect; state unchanged |
| Rejected | error message or code; state unchanged |
| Prevented | the event cannot be triggered at all (control disabled, interface refuses the call) |
| Undefined | the test basis says nothing: defect |

Practice note: where the test basis states a general rule ("events not listed are rejected"), use it for all empty cells and cite it. Where it is silent, record one test basis defect for the group of cells and one assumption, not one per cell. If an event cannot be sent in a state, the attempt is part of all transitions coverage only when it can be made at the test level in question.

## 5. Model defects to look for (practice note)

State transition testing helps prevent defects by revealing specification defects during modelling [TA-3.2.2]. Check:

- no initial state, or two;
- a state that cannot be reached from the initial state;
- a state without outgoing transitions that the test basis does not call final (a dead end);
- two transitions with the same state, event and overlapping guards but different targets or actions;
- guards of one event that leave a combination of data uncovered (for example `[amount ≤ limit]` and `[amount > limit + 1]`);
- a transition that the domain clearly needs but no statement defines (for example no way to leave a state);
- actions or states that cannot be observed by any test;
- a state or event named differently in two places.

Illustration on the worked example: if the test basis never says what a failed submission does, the action and target of T2 are a gap; if another paragraph mentions a "reopen" event that has no place in the table, S4 is not really final and a transition is missing. Record each as D-n and carry the assumption into the tests.
