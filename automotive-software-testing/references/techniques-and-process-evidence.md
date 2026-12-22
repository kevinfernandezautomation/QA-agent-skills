# Techniques, static testing and process evidence

Read this in Steps 3, 5, 7 and 8 of the workflow. Source: ISTQB CT-AuT v2.1.1, sections 1.3, 1.4, 2.1 and 4. Citations in square brackets name learning objectives; four-level objectives are written with a space (for example [AUT-2.1.2.5]). Statements marked "(practice note)" go beyond the syllabus.

Sections: 1 Requirements review · 2 Requirements-based testing · 3 MC/DC · 4 Back-to-back · 5 Fault injection · 6 MISRA-C · 7 ASPICE structure · 8 ASPICE test requirements · 9 Release evidence

## 1. Requirements review checklist [AUT-4.1.2]

Review the specification while doing test analysis, because defects found late in acceptance or operation are costly. Turn each quality characteristic into specific checklist questions; the bare characteristic names are too abstract.

| Characteristic | Meaning | Sample question (practice note) |
|---|---|---|
| Verifiable | Correct realisation can be proven | Which observable signal, value or reaction shows that this holds? |
| Unambiguous | Gives clear test conditions | Could two testers derive different expected results? |
| Consistent | No conflict inside itself or with other requirements | Are terms, units and signal names used the same way everywhere? |
| Complete | Leaves no room for interpretation, needs no hidden knowledge | Are limits, timing, error cases and initial values stated? |
| Singular | Cannot be split into meaningful partial requirements | Does it contain "and" joining two independently testable behaviours? |

The standard for requirements also lists feasible, appropriate, correct, conforming, comprehensible and necessary. A tester can rarely judge these; raise them only when evident.

## 2. Requirements-based testing [AUT-4.2.4]

- Analyse the textual requirement, split it into atomic requirements (each one a single behaviour or condition that can be verified on its own), derive test conditions, design test cases that exercise them, run them.
- Atomic decomposition prevents missed hidden or implicit expectations.
- Requirements coverage = atomic requirements covered by at least one test case ÷ all atomic requirements.
- The test cases are mostly positive. Negative cases come from complementary techniques (equivalence partitioning, error guessing, exploratory testing) unless the requirement itself states a negative condition.

## 3. Modified condition/decision testing (MC/DC) [AUT-4.2.1]

Terms: a decision is a Boolean expression made of one or more conditions; decision testing needs both outcomes (true, false). With one condition, decision and condition testing coincide.

| Technique | Objective | Weakness or cost |
|---|---|---|
| Condition testing | Each condition takes true and false | Can reach 100 % while the decision stays false in every test |
| Multiple condition testing | All combinations of condition values | Covers everything; the largest number of tests (2 to the power of n) |
| MC/DC | Only combinations in which each condition independently changes the decision outcome | Full condition and decision coverage with fewer tests than multiple condition testing |

Worked procedure (practice note for the general method; the AND case follows the syllabus example):

1. Write the truth table of the decision.
2. For each condition, find pairs of rows that differ only in that condition and give different outcomes (an independence pair).
3. Choose a smallest set of rows that contains one independence pair for every condition. Rows can be shared between pairs; n conditions typically need n + 1 tests.
4. Derive concrete input values for each chosen row and the expected decision outcome from the requirement, not from the code.

Examples:

- E = B1 AND B2. Tests: (T,T) gives T; (T,F) gives F; (F,T) gives F. The pair (T,T)/(T,F) shows B2, the pair (T,T)/(F,T) shows B1. The row (F,F) is not needed.
- E = B1 OR B2. Tests: (F,F) gives F; (T,F) gives T; (F,T) gives T.
- E = A AND (B OR C). Tests: (T,T,F) gives T; (T,F,T) gives T; (T,F,F) gives F; (F,T,F) gives F. A: rows 1 and 4; B: rows 1 and 3; C: rows 2 and 3. Four tests for three conditions.

Report the measure as conditions shown independent ÷ conditions in all decisions in scope, plus decision outcomes covered ÷ all outcomes (practice note).

## 4. Back-to-back testing [AUT-4.2.2]

- Run the same test case on two or more test objects and compare the results. Identical results mean pass; differences are analysed for their cause.
- The objects must implement the same requirements. The requirements supply the inputs but not the expected results; one object acts as pseudo-oracle for the other. Even slight unintended differences between objects or environments should show up.
- Simplest case: two versions of one software, the older as pseudo-oracle (like a regression test). Another case: an executable model against code generated from it (manually or automatically). That is model-based testing, suits automated test design, and the model supplies both expected results and test cases.
- In a chain MiL, SiL, HiL, run the same test inputs in each and compare traces (practice note). Agree tolerances for numeric signals in advance (practice note).

## 5. Fault injection testing [AUT-4.2.3]

- Purpose: assess how a component or system reacts to adverse conditions, such as a defect (a "fault" in this context). Error handling exists to make internal and external defects end in robust, safe behaviour.
- Injection points: external components (for example an implausible sensor value); interfaces (short circuit, lost message); the application itself (internal defects and their handling).
- Ways to inject, by environment: classic fault injection manipulates the physical test object; external and interface faults are simulated at run time on HiL with the fault insertion unit; software-based faults are simulated on SiL or in the development environment, for example with a debugger or a measurement and calibration protocol.
- Plan (practice note): list each safety mechanism or error-handling requirement, the fault that should trigger it, the injection point and way, the expected reaction (including transition to a safe state and fault memory entry) and the environment.

## 6. Static testing and MISRA-C [AUT-4.1.1]

- Static testing examines work products without running them: reviews and tool-supported static analysis. Following coding guidelines is state of the art; ISO 26262 also recommends it for safety-relevant software. Guidelines help avoid code anomalies and support maintainability and portability.
- MISRA-C targets the C language and distinguishes rules (verifiable by static analysis tools) from directives (not fully tool-verifiable; they concern the process or documents outside the software).
- Obligation levels: advisory (follow if effort is reasonable), required (follow; an exception needs official approval, for example by quality management), mandatory (follow; no exceptions). An organisation may raise the level of a guideline but never lower it.

## 7. ASPICE structure [AUT-2.1.1.1, AUT-2.1.1.3, AUT-2.1.2.2]

- Two dimensions: the process dimension (process reference model: purpose, results, base practices, information items per process) and the capability dimension (process attributes that define capability levels; generic and process-specific). ISO/IEC 33020 underlies the assessment. Process groups of most interest to testers: SYS and SWE, possibly also MLE, VAL and HWE.
- Capability levels used in automotive practice: level 0 incomplete (process missing or purpose not achieved); level 1 performed (purpose achieved, perhaps inconsistently); level 2 managed (planned, monitored, adjusted; work products defined, reviewed, approved); level 3 established (standardised process, findings used for improvement). Levels 4 and 5 are not in focus.
- Process attributes for levels 1–3: PA 1.1 process performance; PA 2.1 performance management; PA 2.2 work product management; PA 3.1 process definition; PA 3.2 process deployment.
- Indicators: base practices and information items for process execution, generic practices for the attributes. Rating of an attribute: N not fulfilled (0 to 15 %), P partly (above 15 to 50 %), L largely (above 50 to 85 %), F fully (above 85 to 100 %). A level is reached when the indicators of its attributes are rated L or F.

## 8. ASPICE requirements for testing [AUT-2.1.2.1 to AUT-2.1.2.6]

| Topic | Requirement or meaning |
|---|---|
| Test processes | SWE.4 unit verification (static and dynamic, against detailed design); SWE.5 component verification and integration verification (against software architecture); SWE.6 software verification (against software requirements); SYS.4 system integration and integration verification (against system architecture); SYS.5 system verification (against system requirements); VAL.1 evidence of intended use in the target environment |
| Test strategy | Required per test process starting at capability level 2: verification measures, level-specific test environments and which tests run where; base is test guidelines, project objectives, contract and regulation. Early testing is balanced against the high cost of higher-level environments |
| Regression criteria | Part of the strategy: objective and approach for choosing regression tests, for example risk-based with impact analysis, or repeating all automated tests each release; the challenge is the added value of each test case |
| Testware | No testware requirements as such; information items instead: verification measures (08-60, typically in a test plan) and verification results (15-52: logs, test reports, defect reports). Examples of item characteristics are defined; the test documentation standard can structure them |
| Unit verification measures | Unit test cases with test data; tool-supported static analysis against coding guidelines; reviews for what tools cannot assess. After a change: verify the changed code, confirm the fix, repeat verification of unchanged parts (static and dynamic regression) |
| Traceability | Bidirectional, to analyse impact, evaluate coverage, track status and keep linked elements consistent in text and meaning. Vertical: stakeholder requirements down to software units. Horizontal: development work results to test specifications and results. Change requests to affected work products and, as defects often trigger them, to defect reports |

## 9. Release evidence and lifecycle stages [AUT-1.3, AUT-1.4, AUT-2.2.1.2]

- Six generic lifecycle stages and their typical test activity: concept (test planning, strategy, objectives); development (analysis, design, implementation, execution, monitoring, control, completion); production (end-of-line testing); utilisation (normally none); support (maintenance testing); retirement (migration testing). Milestones with entry and exit criteria structure the lifecycle. The safety lifecycle has similar phases.
- A release declares that a release item (software configuration including parameters, hardware and mechanics where needed, and documentation) has the maturity for its intended use. The final test report supplies: tested items, evaluated quality characteristics (for example response time, resource usage), known defects, product metrics and the information for a release recommendation at the release level defined in the best-practice guidelines (for example testing on closed terrain, on public roads, installation recommendation).
- Testers also help prioritise changes and the order of feature implementation.
- Safety culture: everyone, including partners and suppliers, must understand how their work affects the safety of the product across process boundaries; the responsibility lasts until the end of the safety lifecycle, not just until market launch.
