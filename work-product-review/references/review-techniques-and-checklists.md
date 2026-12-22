# Review techniques and checklists

Read this at step 5 and while performing the individual review in step 7. Citations in brackets name the syllabus section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

## 1. Choosing the technique

Select the technique that raises efficiency and effectiveness, considering the review goals, project objectives, available resources, work product type, risks, business domain and company culture [TA-5.2.2]. Techniques can be combined in one review (practice note).

| Technique | How it works | Strength | Watch out for |
|---|---|---|---|
| Ad hoc | Reviewers read informally with little or no guidance and note anomalies as they meet them [TA-5.2.2] | Needs almost no preparation | Depends on reviewer skill; unmanaged use leads to many duplicate anomalies [TA-5.2.2] |
| Checklist-based | The work product is evaluated against a predefined checklist [TA-5.2.2] | Reminds reviewers of specific points and makes the review impersonal | A checklist is not all-inclusive, so reviewers should also look beyond it; keep it updated with missed defects [TA-5.2.2] |
| Scenario-based | Reviewers simulate a process or activity, guided by scenarios based on expected usage, to find anomalies and refine the work product [TA-5.2.2] | Finds gaps that sequential reading misses | Reviewers should also think beyond the documented scenarios [TA-5.2.2] |
| Role-based | Each reviewer takes a role, for example a type of end user or an organisational role, which may be described by a persona [TA-5.2.2] | Spreads responsibilities and avoids duplicate anomalies [TA-5.2.2] | Roles must be chosen to cover the important concerns |
| Perspective-based | Reviewers take different stakeholder viewpoints and examine the product from each (practice note on detail: such as user, developer, tester, operator, maintainer) [TA-5.2.2] | Reveals concerns that one viewpoint misses | Needs viewpoint-specific guidance; a reviewer may also try to produce what that stakeholder would derive from the product, such as draft tests (practice note) |

When an AI agent is the reviewer, give it the technique explicitly: the checklist to apply, the scenarios to walk through, the role or viewpoint to adopt. Run roles or perspectives as separate passes and keep their findings labelled (practice note).

## 2. Building and tailoring a checklist

- Checklists can be generic or aimed at specific quality characteristics, test objectives or work product types; tailor the checklist to the work product type, risk level or test condition [TA-5.2.2, CTAL-TTA 5.2].
- The most useful checklists grow inside an organisation, because they reflect the nature of the product, the development environment, staff, tools, priorities, the history of defects and particular concerns such as performance efficiency or security [CTAL-TTA 5.2].
- Update the list with defects that earlier reviews missed [TA-5.2.2].
- Ask every item as a question that can be answered yes, no or not applicable, with a location for each no (practice note).
- Keep a checklist short enough to use in one pass (practice note: about 10 to 20 items per work product type).

## 3. Starter checklists by work product type (practice note)

These are starting points. Remove what does not fit and add organisation-specific items.

### Generic (all documents)
- Is the purpose and audience clear, and does the content fit it?
- Is terminology consistent and defined, and are modal words ("shall", "should") used as the standard demands [CTAL-TTA 5.2]?
- Are references to other work products correct and current?
- Is the document consistent with the related work products it depends on?
- Are there contradictions, duplications or open placeholders left in the text?

### Requirements and user stories
- Is each requirement unambiguous, atomic and verifiable by a test?
- Are conditions, data limits, error and exceptional situations stated?
- Are there missing requirements for stated goals (omissions)?
- Do requirements conflict with one another or with business rules?
- Are non-functional expectations stated measurably?
- Are acceptance criteria given and testable?

### Design and models
- Does the design cover all stated requirements, and does each element trace to a requirement?
- Are interfaces defined completely, including parameters, order and error handling?
- Is coupling low and cohesion high between parts?
- Are performance, security, reliability and maintainability concerns addressed?
- Are models consistent: every state reachable and left, every flow with an outcome?

### Test plans and test cases
- Do the scope and approach match the objectives and the risks?
- Does each test case trace to a test condition or requirement and state its expected result?
- Are the expected results derived from a specification, not from the implementation?
- Are preconditions, inputs and test data specific enough to run the test?
- Are there gaps in coverage for important risks, and redundant tests for the same condition?

### Code and architecture
Use the checklists in **static-analysis** [TTA-5.2.2].

### User documentation and contracts
- Do descriptions match the actual behaviour of the product?
- Are procedures complete, in the correct order and testable by following them?
- Are obligations, acceptance conditions and limits clearly worded?

## 4. Typical anomalies that reviews find (practice note)

Use as prompts, not as a closed list.
- Requirements: inconsistency, ambiguity, contradiction, omission, inaccuracy, duplication.
- Design: inefficient structures, high coupling, low cohesion.
- Code: undefined or undeclared variables, unreachable or duplicated code, excessive complexity.
- Standards: deviations from naming or layout conventions.
- Interfaces: mismatched number, type or order of parameters.
- Security: vulnerabilities visible from the text.
- Test basis coverage: acceptance criteria with no test, tests with no basis.
