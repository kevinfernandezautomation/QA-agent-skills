# Test oracles

Read this file at workflow step 10. It matters most when the test basis does not state an expected result, or when the behaviour is non-deterministic, probabilistic, data-intensive or hard to calculate in advance. It is based on CTAL-TA 1.3.4. Lines marked "(practice note)" are additions that go beyond the syllabus.

## 1. What you are deciding

A **test oracle** is a source for determining the expected result that is compared with the actual result. Dynamic testing needs test oracles to determine expected results (CTAL-TA 1.3.4), and during test analysis the test analyst determines which test oracles are needed (CTAL-TA 1.2.1). In this skill you therefore record, for every test condition, **where its expected result will come from**, and you flag conditions for which no cost-effective source exists (practice note). You do not calculate concrete expected values; test design does that.

## 2. Oracle types

The oracle types and their limitations come from CTAL-TA 1.3.4. The "Typical use" column is a practice note.

| Oracle type | What it is | Typical use | Watch out for |
|---|---|---|---|
| Test basis | The textual or formal specification states the expected result. This is the ideal case. | Most functional conditions | Ambiguity or omissions in the basis. Log these as findings. |
| Human oracle | People with experience or knowledge of the test object judge the result. | Exploratory testing; appropriateness and usability; judgement calls | Cost and availability. Name the role (product owner, domain expert), not a person. |
| Pseudo-oracle | An independently developed system that meets the same specification, such as a legacy system or a simplified version of the test object | Re-implementations, migrations, critical calculations | Building a dedicated pseudo-oracle is expensive. It is typical for critical systems. |
| Model-based oracle | A test model formalises the expected behaviour, so expected outputs can be generated from it. | State-, scenario- or rule-heavy behaviour; model-based testing | The model itself must be reviewed (see `modelling-to-find-specification-defects.md`). |
| Property-based oracle | Specified properties relate each input to its expected result. A test fails when a property does not hold. | Automated testing with many generated inputs | It is only as effective as the properties chosen, and good properties can be hard to find. |
| Metamorphic relations | A metamorphic relation states how a change to a test case's inputs is reflected in its expected result. Source and follow-up test cases are evaluated together, so the technique also works when individual expected results are unknown (CTAL-TA 3.3.2) | Complex calculations, search, ranking, simulation, AI-based behaviour | Defining the relations is test design work. Here, only note that they are needed. |
| Assertions | Executable checks of state or behaviour, built into test automation code or into the test object | Automated oracles; internal consistency checks | Assertions built into the test object usually check only what the task needs to continue. |

An automated test oracle may be needed for cost reasons, for example when inputs are generated automatically or when human oracles are too costly (CTAL-TA 1.3.4).

## 3. The test oracle problem

The ISTQB Glossary describes the test oracle problem as the difficulty of deciding whether a test passed or failed for given inputs and state. CTAL-TA 1.3.4 explains that it arises when no cost-effective test oracle is available. It depends on how good and complete the test basis is, and on the characteristics of the system (CTAL-TA 1.3.4). For each test condition, check for these typical contributing factors:

- [ ] complex data: large volumes, many interdependent fields, results derived from many sources;
- [ ] non-determinism: the same input can give different outputs, as in AI-based systems or with concurrency and timing;
- [ ] probabilistic behaviour: correctness can only be judged statistically;
- [ ] missing or ambiguous requirements: the expected result is not specified, or can be read in more than one way.

When a factor is present:
1. Mark "Oracle problem: yes" and the factor in the oracle record (section 4).
2. If the cause is a missing or ambiguous requirement, also log a finding (Omission, Ambiguity or Untestable statement) and a question. Never fill the gap yourself.
3. Propose one or more solution types from section 2, with a short reason.
4. Where no full oracle is feasible, propose a **partial oracle** (practice note): checks that can be decided even though the exact output cannot. Examples are value ranges, invariants, output format, consistency between related outputs, comparison with a previous version, or statistical acceptance thresholds agreed with the product owner.
5. Where a non-functional target is missing, such as a response time or the layouts and devices to support, propose an **interim human oracle** (practice note): a named role judges the result in an exploratory session or a usability review, optionally against an agreed reference such as an approved design or a tailored usability checklist (CTAL-TA 4.2). Human oracles are preferred in approaches such as exploratory testing (CTAL-TA 1.3.4). Pass/fail tests still wait for the target, so the condition stays Blocked; the handoff lists it as a candidate for exploratory testing.

## 4. Oracle record

Use one entry per distinct oracle (practice note): a list entry, as below, or a table row with the same fields (ID, used by, oracle type and source, oracle problem, proposed solution) when the record goes to a table, spreadsheet or test management tool. Several test conditions can share an oracle, and every test condition appears in at least one entry.

- **OR-1** (COND-1 to COND-4): test basis: TB-2 states the formula. Oracle problem: no.
- **OR-2** (COND-5): human: product owner. Oracle problem: yes, the expected result is unspecified (F-3). Solution: answer Q-2; meanwhile a partial oracle: the result stays within the stated range.
- **OR-3** (COND-8): pseudo-oracle: the existing implementation being replaced. Oracle problem: no. Solution: compare outputs for the same inputs; the product owner reviews differences.

## 5. Rules

- Never invent an expected result. If the test basis is silent, the oracle is "unknown", and you log a finding and a question.
- Do not treat the current behaviour of the test object as the oracle unless the test basis says that it is the reference, as in a like-for-like migration. Otherwise it would turn existing defects into "expected" results (practice note).
- Record an oracle for every test condition, including non-functional ones. For those, the oracle is usually a measurable target plus a measurement method. If the target is missing, log an omission.
