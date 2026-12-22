# Business process and business rule models as an acceptance test basis

Read this during Steps 4 to 6 of the workflow. Sources: ISTQB CT-AcT v1.0 (2019) sections 3.1 to 3.3 and 2.2.1. The syllabus uses a small subset of the process notation (BPMN) and the decision notation (DMN) that is defined in its appendix and not repeated here. The element descriptions below are generic and mark where they go beyond the syllabus text: "(practice note)".

## 1. What the models are for — CT-AcT 3.1, ACT-3.1.1

- Business process assurance, meaning confidence that critical business processes run without disruption, is an essential objective of acceptance testing [CT-AcT 3.1].
- A process model shows the business flow: tasks, alternative paths and events at the start, the end or during the flow. A rule model shows the explicit criteria that guide behavior, judgements and decisions [CT-AcT 3.1].
- Process notation represents workflows; decision notation represents the decisions, rules and outcomes inside those workflows. They complement each other [CT-AcT 3.1].
- A model supports the design of tests and helps to set execution priority [CT-AcT 3.1]. It gives a precise definition of the scenarios to test, including those that come from business rules [CT-AcT 3.2].

## 2. Building a simple model — ACT-3.1.1 (fewer than twenty elements)

Element types (practice note; use the subset your team has agreed, and count the elements):

| Element | Meaning | Rule of use |
|---|---|---|
| Start event | Where the process begins | Exactly one per process in a simple model |
| End event | A final outcome | One per distinct outcome, so each outcome is visible |
| Task | Work done by a person or system | Verb and object: "Check credit limit" |
| Exclusive gateway | A decision with one outgoing path taken | Label every outgoing flow with a condition; conditions must be complete and exclusive |
| Sequence flow | Order of elements | No dangling flows |
| Sub-process | A task that hides a smaller process | Use to keep each diagram small |
| Annotation | Text attached to an element | Story ID, requirement ID, risk, priority |
| Decision table | The rules behind a decision | Inputs, outputs, one row (or column) per rule |

Steps:

1. List the requirement or stories and the business outcomes expected (each becomes an end event or a table output).
2. List the main tasks in order, then the decisions that change the path; name the condition on each branch.
3. Move rule detail out of the diagram and into a decision table; leave a single decision task in the flow [ACT-3.3.1].
4. Split into sub-processes if the diagram exceeds the size limit [ACT-3.3.1].
5. Annotate every element that a test must trace to with story, requirement, risk and priority [ACT-3.3.1].
6. Review with the business analyst; they confirm that the model shows what is to be tested, and that a partial model is acceptable if it covers the tested part [ACT-3.3.1].

If the agent has no drawing tool, write the model as an element list and a flow table (practice note):

| From | Condition or event | To |
|---|---|---|
| Start | request submitted | T1 Check amount |
| T1 Check amount | amount up to the limit | T3 Process request |
| T1 Check amount | amount above the limit | T2 Approve |
| T2 Approve | approved | T3 Process request |
| T2 Approve | rejected | End: rejected |
| T3 Process request | done | End: processed |

## 3. Decision tables for business rules — CT-AcT 3.3.1

- Decision tables manage the dependencies in rule-based processes. They state the conditions and the outcomes of the business rules under test [ACT-3.3.1].
- Table form (practice note): conditions and actions as rows, one column per rule; for each condition list the permitted values and complete the table so that every combination has an outcome.
- Check the table before using it: every combination is present or explicitly infeasible, no two columns conflict, every outcome is specified. Gaps and conflicts are requirement defects RD-n.

Example (neutral):

| | R1 | R2 | R3 | R4 |
|---|---|---|---|---|
| Value above limit? | no | no | yes | yes |
| Customer premium? | no | yes | no | yes |
| Approval by approver | no | no | yes | no |
| Automatic approval | yes | yes | no | yes |

## 4. Coverage items for acceptance tests — CT-AcT 3.2, ACT-3.2.1

Business analyst and tester agree which items must be fully covered. Typical items for process models [CT-AcT 3.2]:

| Coverage item | Identified how | Full coverage |
|---|---|---|
| Stories, requirements and risks annotated in the model | The annotations | Each one is exercised by at least one test |
| Decisions in the decision tables | The rules (columns) of each table | Each rule is exercised at least once |
| User scenarios | Each distinct path through the process that represents a scenario | Each scenario path is executed |
| All paths, usually without loops | All distinct paths from start to end, each loop taken zero times, or once if it matters | Every path is executed |

- Full coverage means each occurrence of the item in the model is covered at least once during execution [ACT-3.2.1].
- Criteria can be combined. For example, cover all paths of the main scenario but only one path of every alternative scenario [CT-AcT 3.2].
- Coverage = items exercised by executed tests ÷ items identified in the model × 100% (practice note, consistent with the definition of full coverage above). Always show numerator and denominator and name the item type.
- For loops state the rule you used (practice note), e.g. "zero or one iteration".

## 5. Worked example (neutral)

Model from section 2: tasks T1 to T3, two decisions (amount above the limit? approved?), three end outcomes.

Paths (item type: user scenarios and all paths without loops):

| Path | Route | Business outcome |
|---|---|---|
| P1 | Start, T1, T3, End processed | Small request processed directly |
| P2 | Start, T1, T2 (approved), T3, End processed | Large request approved and processed |
| P3 | Start, T1, T2 (rejected), End rejected | Large request rejected |

Decision rules from the table in section 3: R1 to R4.

Tests derived (each with concrete data in the real test; values below are illustrative):

| Test | Covers | Given / data | Expected |
|---|---|---|---|
| AT-1 | P1, R1 | Standard customer, value 150 | Request processed without approver task |
| AT-2 | R2 | Premium customer, value 150 | Processed automatically |
| AT-3 | P2, R3 | Standard customer, value 800, approver approves | Approver task created; after approval request processed |
| AT-4 | P3, R3 | Standard customer, value 800, approver rejects | Request rejected; requester notified; nothing processed |
| AT-5 | R4 | Premium customer, value 800 | Processed automatically |

Coverage: paths 3 of 3; decision rules 4 of 4; annotated stories 2 of 2 (illustrative). Tests: 5. Boundary tests for the limit itself (value equal to the limit, one step above) belong to the requirements-based tests and are designed with **test-design**; add them as AT-6 and AT-7 with the boundary values of the stated limit.

## 6. Using models for ATDD and for change — CT-AcT 3.3.2

- During refinement the process and rule models help the team to understand the expected behavior in detail and to formulate the acceptance criteria; they are reviewed with stakeholders and contribute to validating the requirements [ACT-3.3.2].
- Testers derive tests from the models to show the required coverage over paths and rules [ACT-3.3.2].
- Analysts and testers can use the models to find changes that call for test maintenance and to select regression tests [ACT-3.3.2].
- Maintained models act as living documentation for the actual behavior of the test object [ACT-3.3.2].
- The visualization of the workflow is the major difference from the Given/When/Then approach of behavior-driven development, which expresses the same behavior as text scenarios [ACT-3.3.2].
- Automated generation of tests from such models is possible; see **model-based-testing** [ACT-3.3.2].

## 7. Good modeling practices checklist — ACT-3.3.1

- [ ] The model shows only what is to be tested; partial coverage of the software is acceptable.
- [ ] Decision tables hold the rules; the flow holds the sequence.
- [ ] Diagrams are as simple as possible and split into sub-processes if needed.
- [ ] Business analyst and tester built it together and both reviewed it.
- [ ] Links to stories, requirements, risks and priorities are annotated on the elements.
- [ ] Every outcome has an end event or a table output; every decision has complete conditions.
