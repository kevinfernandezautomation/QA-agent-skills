---
name: automotive-software-testing
description: Selects test methods, test techniques and XiL test environments (model-in-the-loop, software-in-the-loop, hardware-in-the-loop) for automotive electric/electronic and embedded software, driven by the ASIL of each safety requirement, the ISO 26262 method tables and the Automotive SPICE rules for verification strategy, regression criteria and traceability. Covers requirements review and requirements-based testing, MC/DC test cases, back-to-back testing, fault injection, MISRA-C static testing, closed-loop versus open-loop testing and release evidence. Use when asked "which tests does ASIL C need", "plan the testing of an ECU", "MiL vs SiL vs HiL", "apply the ISO 26262 method table", "ASPICE test strategy", "SWE.4 SWE.5 SWE.6 verification", "MC/DC test cases", "back-to-back test plan", "fault injection plan" or "automotive test strategy".
metadata:
  title: "Automotive Software Testing"
  activity: "Industry & platform"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CT-AuT v2.1.1"
  glossary: "ISTQB Glossary terminology"
  summary: "Picks ISO 26262 test methods by ASIL and the right MiL, SiL or HiL environment, and covers the test needs of Automotive SPICE."
---
# Automotive Software Testing

Plan the testing of automotive electric/electronic (E/E) and embedded software so that the test methods match the criticality of each requirement, the test environment matches the development phase, and the evidence satisfies the process standard. The result is a justified selection of methods and techniques per ASIL, an assignment of test objectives to MiL, SiL and HiL, and the traceability and regression rules the process model expects. The skill plans and designs; it does not decide an ASIL and does not certify conformity.

Citations in square brackets name a learning objective (for example [AUT-2.2.5] or [AUT-2.2.4.1]) or a syllabus section (for example [§3.2.4]). Statements marked "(practice note)" are practical guidance added beyond the syllabus.

## When to use

- A user asks which test methods, techniques, test types or test environments an ASIL requires, or how to read and apply an ISO 26262 method table.
- A user asks where to run a set of tests: on the model (MiL), on compiled code (SiL) or on the ECU (HiL), and why.
- A test strategy or test plan must satisfy Automotive SPICE verification processes (strategy, regression criteria, information items, traceability).
- A user wants MC/DC test cases, a back-to-back test plan, a fault injection plan or a requirements review for automotive requirements.
- A release needs a statement of what was tested and what evidence supports a release recommendation.

## When not to use

- General test case derivation (equivalence partitions, boundary values, decision tables, state models) once the method is chosen → **test-design**.
- Risk analysis beyond the ASIL (project risks, product risk workshops) → **risk-based-testing**.
- Detailed white-box design beyond MC/DC, or tool-based coverage analysis → **white-box-testing**; set-up and evaluation of static analysis tools → **static-analysis**.
- Choosing regression test sets in depth after a change → **regression-testing**.
- Cybersecurity testing of vehicle systems → **security-test-design**. Functional safety is not the same as cybersecurity [AUT-2.2.1.1].
- Deciding or lowering an ASIL, or declaring a product compliant: these belong to the safety manager and assessors.

## Inputs

Required: the requirements to be tested (system or software level), each with an ID.

| Input | Used in | If missing: record an assumption and continue (practice note) |
|---|---|---|
| ASIL or QM per safety requirement, from the hazard analysis | Steps 2, 4 | Mark the ASIL "unknown", plan at the highest level that could apply, raise a blocking question |
| Method tables of the ISO 26262 edition in force (parts 4, 5, 6, 8, 12) | Step 4 | Do not quote recommendation levels from memory as final; list the method categories to look up and mark every level "to confirm" |
| Test object and level: unit, component, integrated software, ECU, system of ECUs; variants and configurations | Steps 1, 6 | Infer from the requirements; state it |
| Available artefacts: executable model, source code, ECU prototype, vehicle, existing test benches | Step 6 | Assume only what is named; treat anything else as unavailable |
| Process scope: ASPICE processes and target capability level, contract clauses | Step 7 | Assume capability level 2 expectations (strategy, work product control) |
| Change and defect history | Step 7 | Use the requirements' risk only for regression criteria |

Execution mode (practice note). If you can run tools or code (for example compile and run unit tests, run a static analyser), run only what fits the environment you actually have, report real results, and never present a SiL or host result as a HiL result. If you can only design, produce the plan and test specifications and mark every expected result as "derived from requirement, not executed". Never invent measurement data, coverage figures or assessment ratings.

## Workflow

### 1. Frame the test object, the standards and the test levels

- Name the test object, its variants and configurations. Note the challenges: more models, functions and configurations and higher quality expectations compete with time, cost and scope [AUT-1.1]. Plan variant coverage explicitly (practice note).
- Locate the lifecycle stage: concept (test planning and strategy), development (analysis to completion), production (end-of-line testing), utilisation (normally no testing), support (maintenance testing), retirement (migration testing) [AUT-1.3].
- List the standards in force and what each contributes: ISO 26262 prescribes methods by ASIL, ASPICE assesses process capability independent of the ASIL, AUTOSAR shapes architecture and test access, MISRA-C governs coding rules. Standards influence time, cost, quality and risks [AUT-1.2, AUT-2.4.1].
- Map the test levels of the project to the ISO 26262 and ASPICE vocabulary (unit, component, software, system integration, system, validation) and note that "system" means hardware plus software there [AUT-2.4.2]. Mapping table: `references/method-tables-and-technique-selection.md`.

### 2. Determine the criticality of each requirement

- Take the ASIL or QM from the hazard analysis and risk assessment. Safety goals and safety requirements carry the ASIL of their hazard; levels run from A (low) to D (high), below A is QM [AUT-2.2.4.1].
- Record the ASIL per requirement, not per product. Different ASILs in one product mean different test effort, so group requirements by ASIL [AUT-2.2.4.2].
- Note the objective of functional safety (no unreasonable risk from malfunction of E/E systems) and the tester's part in the safety culture [AUT-2.2.1.1, AUT-2.2.1.2]. Security gaps that could endanger safety go to a separate security test activity.
- Place testing in the safety lifecycle: planning in the concept phase, execution at transitions of product development subphases, participation in modifications after release for production [AUT-2.2.2].

### 3. Review the requirements and decompose them

- Review each requirement as a test basis against the tester-relevant quality characteristics: verifiable, unambiguous, consistent, complete, singular. Write specific checklist questions rather than naming the characteristics [AUT-4.1.2].
- Split requirements into atomic requirements, each describing one verifiable behaviour or condition. Requirements coverage is atomic requirements with at least one test case ÷ all atomic requirements [AUT-4.2.4].
- Log each defect in a requirement as D-n and do not fix it silently. Keep the IDs needed for traceability to test cases and results [AUT-2.1.2.6].

### 4. Select methods from the ISO 26262 method tables

- Use the table for the test level (the tables sit in parts 4, 5, 6, 8 and 12 of the standard; parts 1, 4, 5, 6 and 8 matter most to testers) [AUT-2.2.3.2]. For each requirement group read the column of its ASIL. Methods include test techniques, execution techniques, test types, test environments and static techniques [AUT-2.2.5].
- Apply the rules: "++" is applied; "+" is applied or its omission is justified; "o" is optional and never replaces a "++" or "+" method. Alternatives marked with letter suffixes are chosen as a justified combination, preferring the highest recommendation for the ASIL. Rows without alternatives need every "++" method [AUT-2.2.5, AUT-2.2.4.2].
- Higher ASIL means more extensive and more detailed measures; for lower ASIL the measures are often optional [AUT-2.2.4.2]. Do not give lower-ASIL requirements the effort of higher ones, nor the reverse (practice note).
- Methods outside the table are allowed if justified; the test strategy may be tailored to the project. Record every deviation with a rationale [AUT-2.2.5].
- Worked example and the tailoring record: `references/method-tables-and-technique-selection.md`.

### 5. Choose techniques and design the dynamic tests

- For each requirement group decide per candidate technique (requirements-based, equivalence partitioning, boundary value analysis, statement, branch, MC/DC, error guessing, fault injection, back-to-back) using four factors: state of the art, test basis, risk, test level [AUT-4.2.5]. Record the decision worksheet in the output.
- Design MC/DC test cases where the method table or risk asks for it: choose test cases in which each condition independently changes the decision outcome, fewer than all combinations [AUT-4.2.1].
- Use back-to-back testing when two test objects built from the same requirements exist (versions, or model and generated code); the second one is a pseudo-oracle, not the requirements [AUT-4.2.2].
- Plan fault injection for each fault-handling requirement: injection point (external component, interface, application) and way (physical, fault insertion unit, software-based) [AUT-4.2.3].
- Planned static testing: coding guideline checks (rules by tool, directives by review) and reviews [AUT-4.1.1].
- Procedures, worked MC/DC examples and plan fields: `references/techniques-and-process-evidence.md`.

### 6. Assign the test scope to XiL test environments

- State why an environment is needed: test early and still realistically, and reproduce situations that are hard to create in a vehicle [AUT-3.1.1]. List its parts and its points of control and observation [AUT-3.1.2].
- Classify the test object as closed-loop (controllers) or open-loop (reactive, state-machine behaviour) [AUT-3.1.3]. Note the signals, databases and protocols the ECU uses [AUT-3.1.4].
- For each test objective compare MiL, SiL and HiL using the criteria (closeness to reality, debugging effort, build and maintenance effort, test preparation, maturity of the test object, detail of the test basis, access) and the objective ratings [AUT-3.2.4.1, AUT-3.2.4.2]. Know structure and limits of each: MiL [AUT-3.2.1.1, AUT-3.2.1.2], SiL [AUT-3.2.2.1, AUT-3.2.2.2], HiL [AUT-3.2.3.1, AUT-3.2.3.2].
- Place the choice in the V-model, minimise cost by moving tests to earlier virtual levels where the failure type still shows, and respect environments the method tables recommend [AUT-3.2.4.3]. Consider AUTOSAR effects on access and test levels [AUT-2.3.1, AUT-2.3.3].
- Details, tables and a selection procedure: `references/xil-test-environments.md`.

### 7. Apply the process-model (ASPICE) requirements

- Identify the test-specific processes in scope (SWE.4, SWE.5, SWE.6, SYS.4, SYS.5) and their purpose [AUT-2.1.2.1]. State the two dimensions and the target capability level (0–3) [AUT-2.1.1.1, AUT-2.1.1.3].
- Define the test strategy (required from capability level 2) and the criteria for regression verification (risk-based with impact analysis, or repeat all automated tests per release), including which tests run in which environment [AUT-2.1.2.3].
- Plan the information items (verification measures, verification results) and the traceability scheme: bidirectional, vertical and horizontal, plus change requests to defect reports [AUT-2.1.2.4, AUT-2.1.2.6].
- For software units choose the verification measures: test cases with data, static analysis against coding guidelines, reviews, and regression verification after changes [AUT-2.1.2.5].
- Phrase process findings as capability indicators and rating levels (N, P, L, F) only when the user supplies assessment data [AUT-2.1.2.2]. Do not assign ratings yourself.

### 8. Plan the evidence and the release contribution

- Define exit criteria per requirement group: atomic requirements covered, structural coverage where a method asks for it, results per environment, open defects, justified deviations.
- Plan the final test report content: tested items, evaluated quality characteristics, known defects, product metrics and the information for a release recommendation at the agreed release level [AUT-1.4].
- Note how the tester takes part in prioritising changes and features, and that responsibility lasts until the end of the safety lifecycle [AUT-1.4, AUT-2.2.1.2].

### 9. Cross-check and write the output

- Check that every requirement has an ASIL (or an open question), methods with rationale, a technique decision, an environment and a trace to test cases or planned test cases.
- Check that every "++" method is applied or a deviation is recorded, and that no environment is chosen against a "-" rating without reason.
- Then produce the output below. Set the status line so a safety manager reviews it.

## Output format

```markdown
# Automotive test approach — <test object>

## Summary
- Test object, level and lifecycle stage: <...>
- Requirements: <n> atomic (ASIL D: <n>, C: <n>, B: <n>, A: <n>, QM: <n>, unknown: <n>)
- Methods: <n> "++" applied, <n> "+" applied, <n> "+" omitted with rationale, <n> alternatives chosen
- Environments: MiL <n> · SiL <n> · HiL <n> test objectives
- Process scope: <ASPICE processes, target capability level, traceability scheme>
- Open questions: <n> (<n> blocking); requirement defects: <n>
- Status: AI-generated draft; review by the safety manager before use

## 1. Context, standards and test levels
## 2. Requirements and criticality
| Req | Atomic requirement | ASIL | Review finding |
## 3. Method selection
| Requirement group (ASIL) | Method (table row) | Recommendation | Decision | Rationale or deviation |
## 4. Techniques and test design
| Technique | Applied to | Suitable basis | Risk | Level | Decision | Coverage measure |
(MC/DC, back-to-back and fault injection plans follow as labelled lists.)
## 5. Test environment assignment
| Test objective | Requirement group | MiL | SiL | HiL | Chosen | Reason |
## 6. Process requirements
- Test processes, strategy, regression criteria, information items, traceability, unit verification measures
## 7. Evidence and release reporting
## 8. Requirement defects found
- D-1 (Req): <defect>. Effect on testing: <...>

## Assumptions & open questions
- **A-1**: <assumption>. Affects: <sections>. Blocking: no
- **Q-1** (confirms A-1): <question>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] Each requirement shows its ASIL or QM, or is marked unknown with a blocking question and a conservative plan.
- [ ] No ASIL was assigned, changed or rounded by the skill.
- [ ] Every "++" method is applied or has a recorded deviation; every "+" method is applied or has a rationale; "o" methods never stand in for them.
- [ ] Alternatives are chosen as a combination with the highest available recommendation, with a reason.
- [ ] Recommendation levels come from the supplied method tables, or are marked "to confirm".
- [ ] Technique choices show all four factors (state of the art, test basis, risk, test level).
- [ ] MC/DC cases show one independence pair per condition, with expected outcomes taken from the requirement.
- [ ] Back-to-back plans name both test objects and say which acts as pseudo-oracle, and that requirements are not the oracle.
- [ ] Each environment choice cites criteria and objective ratings; nothing is placed in an environment rated "not sensible" without a reason.
- [ ] Strategy, regression criteria, information items and bidirectional traceability are covered; no capability rating is invented.
- [ ] Results are marked executed or designed only; no HiL claim rests on a MiL or SiL run.
- [ ] After the title, the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Frame, standards, levels | 1.1–1.3, 2.4 | AUT-1.1, AUT-1.2, AUT-1.3, AUT-2.4.1, AUT-2.4.2 |
| 2 Criticality, safety lifecycle | 2.2.1, 2.2.2, 2.2.4 | AUT-2.2.1.1, AUT-2.2.1.2, AUT-2.2.2, AUT-2.2.4.1 |
| 3 Requirements review | 4.1.2, 4.2.4, 2.1.2.6 | AUT-4.1.2, AUT-4.2.4, AUT-2.1.2.6 |
| 4 Method tables | 2.2.3.2, 2.2.4.2, 2.2.5 | AUT-2.2.3.2, AUT-2.2.4.2, AUT-2.2.5 |
| 5 Techniques | 4.1.1, 4.2.1–4.2.5 | AUT-4.1.1, AUT-4.2.1, AUT-4.2.2, AUT-4.2.3, AUT-4.2.4, AUT-4.2.5 |
| 6 XiL environments | 2.3, 3.1, 3.2 | AUT-2.3.1, AUT-2.3.3, AUT-3.1.1, AUT-3.1.2, AUT-3.1.3, AUT-3.1.4, AUT-3.2.1.1, AUT-3.2.1.2, AUT-3.2.2.1, AUT-3.2.2.2, AUT-3.2.3.1, AUT-3.2.3.2, AUT-3.2.4.1, AUT-3.2.4.2, AUT-3.2.4.3 |
| 7 Process requirements | 2.1 | AUT-2.1.1.1, AUT-2.1.1.3, AUT-2.1.2.1, AUT-2.1.2.2, AUT-2.1.2.3, AUT-2.1.2.4, AUT-2.1.2.5, AUT-2.1.2.6 |
| 8 Evidence and release | 1.4, 2.2.1.2 | AUT-1.4, AUT-2.2.1.2 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **test-design**: derive the concrete test cases (equivalence partitions, boundary values, decision tables, state models) for the techniques selected here.
- **risk-based-testing**: product and project risk analysis that complements the ASIL when setting depth and priority.
- **white-box-testing**: statement, branch and condition coverage in depth, beyond the MC/DC design done here.
- **static-analysis**: set up and evaluate the static analysis that checks coding guidelines.
- **regression-testing**: select and maintain regression sets after changes, using the criteria defined in Step 7.

## References

| File | Read when |
|---|---|
| references/method-tables-and-technique-selection.md | Steps 1, 2, 4 and 5: ASIL, reading a method table, worked example, tailoring, context-dependent technique selection, standards and test levels. |
| references/xil-test-environments.md | Step 6: control loops, ECU interfaces, MiL, SiL and HiL structure and limits, comparison criteria, objective ratings, V-model mapping, AUTOSAR, assignment procedure. |
| references/techniques-and-process-evidence.md | Steps 3, 5, 7 and 8: requirements review checklist, MC/DC procedure, back-to-back, fault injection, MISRA-C, ASPICE structure and test requirements, release evidence. |
