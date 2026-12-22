# Error guessing and fault attacks

Read at Step 4 of the workflow when you add anticipated errors to the charters. Citations: [FL-4.4.1] error guessing. Statements marked "(practice note)" go beyond the syllabi.

## 1. What the technique is

Error guessing anticipates errors, defects and failures from what the tester knows: how the application behaved in the past, the errors developers tend to make and the defects they cause, and the failures seen in similar applications [FL-4.4.1]. A fault attack is a way to apply it: make a list of the errors, defects and failures you think are possible, then design tests that identify the defects, expose them or provoke the failures [FL-4.4.1]. The list can come from experience, defect and failure data, or common knowledge of why software fails [FL-4.4.1].

Practice note: as an AI agent your knowledge is generic. Rank the test object's own defect history above it, and mark each item `source: history`, `source: similar systems` or `source: generic`.

## 2. Build the list in five steps (practice note)

1. Collect sources: defect reports and failure data of this and earlier versions, support questions, post-release incidents, review findings, known weak spots, defects reported against similar products.
2. Pull out the error patterns, not the single defects (for example "boundary of length limits not enforced", "second submit creates a duplicate").
3. Phrase each item as an anticipated error, defect or failure plus the place where it could occur.
4. Give each item an ID (EG-n), a priority from the risk of the area (practice note), and a link to a charter.
5. Remove duplicates and items covered by existing formal test cases; keep the list short enough to be used.

## 3. Error areas and attack ideas

The syllabus groups errors, defects and failures by area [FL-4.4.1]. The attack ideas below are practice notes; use only those that fit the test object.

| Area | What can go wrong | Attack ideas |
|---|---|---|
| Input | Correct input rejected; wrong or missing parameters accepted | Empty, blank, very long, very short; leading and trailing spaces; special and control characters; unusual encodings; values just outside limits; wrong type or format; duplicated, reordered or missing parameters |
| Output | Wrong format or wrong result | Rounding, truncation, locale-dependent separators, date and time formats, sorting order, empty results, results longer than the display space |
| Logic | Missing cases, wrong operator | Combinations of conditions never specified; negations; the "else" path; conditions at equality (less than versus less than or equal); order of rule evaluation |
| Computation | Incorrect operand, wrong calculation | Zero, negative and very large values; overflow and precision loss; repeated calculation giving drift; units mixed |
| Interfaces | Parameter mismatch, incompatible types | Missing or extra fields; changed field order; null where a value is expected; unexpected status or error responses; timeouts; partial responses |
| Data | Incorrect initialisation, wrong type | First use with no data; stale data from an earlier run; maximum record counts; data left over after delete; concurrent edits to the same record |

## 4. Common cross-cutting attacks (practice note)

- State and time: act in the wrong order; repeat an action; go back; double-submit; let a session expire half way; change the clock or time zone.
- Interruption: cancel at each step; lose the connection; close and reopen; run out of storage or memory.
- Environment: low resources, slow responses, unavailable dependency, a different configuration or locale.
- Rights: perform an action as a user with fewer rights or none; use another user's identifier.
- Volume: the largest record, file or list; the largest number of simultaneous actions the test environment allows.

Keep attacks inside the scope and constraints of the charter and the environment; do not attack systems you are not allowed to test (practice note).

## 5. Fault attack list template

| ID | Anticipated error, defect or failure | Area | Where | Source | Priority | Linked charter | Result |
|---|---|---|---|---|---|---|---|
| EG-1 | Second submit of the form creates a duplicate record | Logic | Order form | history | high | CH-2 | not run / pass / failure observed |

Rules:
- One item names one anticipated error, defect or failure; one attack may take several tests.
- The result column stays "not run" in design-only mode.
- A result of "failure observed" needs the evidence and a defect ID; a result of "pass" only means the attack did not provoke the failure in that run.

## 6. Reporting (practice note)

Error guessing has no recognised coverage measure. Report the number of items attacked out of the number listed, as a count without a percentage, and name the items not attacked. Use the same wording in the Summary of the output and in the coverage notes.
