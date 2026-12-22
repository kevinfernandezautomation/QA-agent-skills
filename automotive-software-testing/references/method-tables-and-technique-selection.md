# ISO 26262 criticality, method tables and technique selection

Read this in Steps 1, 2, 4 and 5 of the workflow. Source: ISTQB CT-AuT v2.1.1, sections 1.2, 2.2, 2.4 and 4.2.5. Citations in square brackets name learning objectives or sections; four-level objectives are written with a space (for example [AUT-2.2.4.1]). Statements marked "(practice note)" go beyond the syllabus. The method tables of the standard are not reproduced here: read the edition in force.

Sections: 1 ASIL · 2 Reading a method table · 3 Worked example · 4 Tailoring and deviations · 5 Context-dependent selection · 6 Standards and test levels · 7 Parts and phases of ISO 26262

## 1. ASIL and what it changes [AUT-2.2.4.1, AUT-2.2.4.2, AUT-2.2.1.1]

- The ASIL measures how much risk reduction the functional safety measures must deliver. Measures can be an independent monitoring function for an E/E system or the use of specifically defined methods. The higher the level, the more elaborate the measures.
- Early in the project, experts carry out a hazard analysis and risk assessment (HARA). Each hazard receives an ASIL; the safety goals and safety requirements derived from it carry the same ASIL.
- There are four levels, from A (low) to D (high). Requirements that fall below A are not safety relevant in the sense of the standard. Existing quality management covers them; they are usually marked "QM".
- The ASIL belongs to a safety goal and the requirements derived from it, not to the whole product. One product can hold requirements of different ASILs, so the test effort differs per requirement group. Plan the scope per group.
- The ASIL drives the extent of testing: more extensive and more detailed measures for higher levels, often optional ones for lower levels. It influences test techniques, test types, test environments and static testing.
- Functional safety means that E/E systems do not cause unreasonable risk through malfunctioning behaviour. It differs from cybersecurity, product safety and occupational safety. Cybersecurity is outside the focus of ISO 26262, but a security weakness can endanger functional safety: pass such findings to security testing (practice note).
- Never assign, lower or "round" an ASIL yourself (practice note). It comes from the safety analysis; a missing ASIL is an open question, planned at the highest level that could apply until answered.

## 2. Reading a method table [AUT-2.2.5]

The method tables are in parts 4, 5, 6, 8 and 12 of the standard. They list, per ASIL, the recommended methods: test techniques (for example equivalence partitioning, boundary value analysis), techniques for test execution (simulation, prototype), test types (for example performance and endurance testing), test environments (for example hardware-in-the-loop, vehicles) and static techniques (reviews, static analysis).

| Cell or row | Meaning | What the tester does |
|---|---|---|
| ++ | highly recommended | Apply it. Treat it as mandatory when claiming conformance. |
| + | recommended | Apply it, or document a rationale for leaving it out. |
| o | no recommendation for or against | Optional. May support the work but never replaces a ++ or + method. |
| Row numbers with letter suffixes (3a, 3b) | equivalent alternatives | Choose a combination that verifies the requirement in an ASIL-compliant way; justify the choice. Prefer the alternative with the highest recommendation for the ASIL. |
| Row without alternatives | no free choice | Apply every method marked ++ for that ASIL. |

## 3. Worked example (invented table)

| Row | Method | ASIL A | ASIL B | ASIL C | ASIL D |
|---|---|---|---|---|---|
| 1 | P | o | + | + | ++ |
| 2 | Q | o | o | + | ++ |
| 3a | R1 | o | + | ++ | ++ |
| 3b | R2 | ++ | ++ | + | o |

- Requirement with ASIL B: P is recommended (apply or justify), Q is optional, rows 3a/3b are alternatives; R2 has the highest recommendation (++), so choose R2 and record the reason.
- Requirement with ASIL D: P and Q are highly recommended and must be applied; among the alternatives R1 (++) is the choice, R2 (o) would need a justification.
- A software unit with ASIL A and another with ASIL D in the same component get different method sets from the same table.

## 4. Tailoring and deviations [AUT-2.2.5, AUT-4.2.5]

- The standard lets the project adapt safety activities (tailoring). For testing this means the test strategy and approach may be adjusted to the project.
- Methods not listed in the table are allowed if their usefulness and suitability are justified.
- Deviations from a recommendation must be weighed carefully and justified. Record each one with: requirement group and ASIL, table row, recommendation level, decision, rationale, approver (practice note).
- Running an optional method does not discharge a highly recommended one.

## 5. Context-dependent technique selection [AUT-4.2.5]

Candidate techniques and approaches named by the syllabus, grouped: requirements-based testing, equivalence partitioning and boundary value analysis (black-box); statement, branch and modified condition/decision testing (white-box); error guessing (experience-based); fault injection and back-to-back testing (approaches for robustness and for comparing test objects).

| Factor | Question | Rules that follow from the syllabus |
|---|---|---|
| State of the art | Is this the current practice for the purpose? | Standards for testing in general give a structured catalogue of techniques with coverage measures (black-box, white-box, experience-based). ISO 26262 narrows the choice by ASIL. |
| Test basis | Does it supply what the technique needs? | Equivalence partitions need parameters or variables whose values can be grouped. Boundary values need a value range that is defined linearly. |
| Risk | What happens if a defect stays undetected? | A boundary test pays off only when boundary violations are plausible and their impact is a real risk. |
| Test level | Can the technique run at this level? | White-box techniques fit when source code or internal structure is the basis and coverage is measurable. Black-box techniques need an available, observable test object. If a technique does not fit one level, move it to another level in line with the test strategy. |

Selection worksheet, one row per technique: recommended for the ASIL (++ / + / o / not listed) · test basis suitable (yes/no) · risk if not detected (high/medium/low) · reasonable at this test level (yes/no) · decision · rationale.

Illustration (practice note): a requirement states that a pedal-position signal of 0–100 % is plausible and others are rejected. The test basis has a linear range, so equivalence partitioning and boundary value analysis are suitable; wrong plausibility handling is a high risk, so both are selected. The decision logic in the code that combines the plausibility checks is covered by MC/DC at unit level when the ASIL asks for it. Error guessing is added for signals the specification does not mention.

## 6. Standards and test levels [AUT-1.2, AUT-2.4.1, AUT-2.4.2]

- Standards influence time, cost, quality, project risks and product risks. They raise process efficiency (uniform naming, transparency, collaboration, reuse, consolidated experience), help find risks and defects early, are the basis for audits and often are part of contracts or regulation.
- ISO 26262 aims to avoid risks from hardware and software failures and defines test processes and methods that depend on the ASIL. ASPICE determines the capability of the development process through assessable criteria that do not depend on the ASIL.
- In ISO 26262 and ASPICE, "system" and "item" mean a product of hardware and software; the generic ISTQB use of "system" means software only. Agree the vocabulary in the team.
- Neither ASPICE nor the generic test-level model assigns techniques to levels. ISO 26262 has separate method tables for each level.

| Generic test level | ISO 26262 (part-clause) | ASPICE process |
|---|---|---|
| Component testing (unit sense) | software unit verification (6-9) | SWE.4 |
| Component integration testing (component sense) | software integration and verification (6-10) | SWE.5 |
| System testing of the embedded software on target hardware | testing of the embedded software (6-11) | SWE.6 |
| System integration testing, system of systems testing | system and item integration and testing (4-7) | SYS.4, SYS.5 |
| Acceptance testing (only partly covered) | safety validation (4-8) | VAL.1 |

The alignment is approximate; the syllabus table is the reference. SWE.5 and part 6-10 also cover component testing in the sense of larger components; SWE.4 and 6-9 cover units.

## 7. Parts and phases of ISO 26262 [AUT-2.2.2, AUT-2.2.3.2]

- The standard has 12 parts. For testers: part 1 (vocabulary); parts 4 and 6 for verification measures at system level (including safety validation) and software level; part 5 for hardware aspects; parts 4–6 together for the hardware-software interface; part 8 for verification as a process at all levels plus configuration management and tool qualification; part 12 for method tables adapted to motorcycles, based on a motorcycle safety integration level (MSIL) instead of the ASIL.
- Safety lifecycle phases: concept; product development (ends with the release for production); production, operation, service and decommissioning. Testers work mostly in the first two. A change in the third phase sends the work back to the first or second phase depending on its size, so testers take part in modifications too.
- Test planning normally happens in the concept phase and is adjusted whenever needed. Test execution takes place mainly at the transitions between subphases (for example from implementation to software integration to hardware-software integration).
