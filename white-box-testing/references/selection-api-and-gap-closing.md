# Technique selection, API testing and closing coverage gaps

Read section 1 at step 2, section 2 at step 6 and section 3 at step 8. Citations in brackets name the syllabus section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

## 1. Selecting a white-box technique

The syllabus asks for a choice that fits the project situation [TTA-2.8.1]. Work through the factors in order; the first factor that gives a mandatory answer wins.

| Factor | Question to ask | Effect on the choice |
|---|---|---|
| Standard or contract | Does a document name a structural coverage criterion for this kind of software or this criticality level? | Apply it, with its own definition of the measure. Record the clause (practice note). |
| Safety relevance | Is the test object safety-related? | The applicable standard ties the required coverage to the criticality level; higher levels call for more thorough criteria [TTA 2.8]. Read the standard instead of relying on a general rule. |
| Test strategy | Does the organisation's test strategy set a coverage level? | Follow it; deviating risks criticism from management, so give the reason in writing [TTA-2.8.1]. |
| Coding style | Does the code contain decisions with several atomic conditions? | If decisions have one condition each, MC/DC and multiple condition coverage add cost and no extra tests [TTA-2.8.1]. |
| Historical defect information | Is there data on which coverage level found defects for this kind of code? | Use it; ignoring available data is a risk [TTA-2.8.1]. |
| Risk and criticality | What would a failure of this unit cost? | Higher risk justifies a stronger criterion (practice note). |
| Cost and tooling | Can a tool measure the criterion for this language? | A criterion that cannot be measured needs hand tracing and a note (practice note). |

Starting point when nothing mandates a criterion (practice note, to be overridden by the factors above):

| Situation | Starting criterion |
|---|---|
| Low risk, simple code | Statement testing |
| Medium risk | Decision or branch testing |
| High risk with multi-condition decisions | Branch testing for the unit and MC/DC for the high-risk decisions |
| Very high risk, embedded code that must run for long periods without failing, few conditions per decision | Multiple condition testing for those decisions [TTA 2.5] |

Value and limits to state in every selection [FL-4.3.3]:
- Strength: the whole implementation is taken into account, so defects can be found even when the specification is vague, outdated or incomplete.
- Weakness: if the software does not implement a requirement, structure-based tests do not reveal the omission.
- Coverage measures give an objective view of what black-box tests alone did not exercise and show where to add tests.
- White-box thinking also helps in static testing, for example dry runs of code or models with a control flow.

## 2. API testing

Objective: understand where API testing applies and which defects it finds [TTA-2.7.1].

Applicability (practice note where not tied to the objective):
- The test object offers an interface that other programs call: a library, a service, a component boundary.
- Tests call the interface directly, so they do not depend on a user interface and can start before it exists.
- Typical levels: component, component integration, system integration.

Procedure (practice note):
1. List the operations, their parameters (type, range, optionality), preconditions, return values, errors and side effects from the interface description. Missing detail becomes an assumption.
2. For each operation derive tests with the techniques of this skill for the code behind it and with equivalence partitioning, boundary values and decision tables for the parameters (hand these to **test-design**).
3. Add sequence tests when operations depend on order or state: call before initialisation, repeated calls, calls after a failure, calls in parallel where the interface allows.
4. Verify responses against the interface specification, including error codes, messages and the state left behind.
5. Record which coverage items of the code behind the API each test exercised.

Kinds of defects to look for through an API (practice note):
- Wrong results for valid calls and wrong handling of boundary parameters.
- Missing or wrong rejection of invalid or unexpected parameters.
- Wrong or missing error responses; internal details exposed in errors.
- Wrong handling of call order, repeated calls, timeouts and interrupted operations.
- Mismatch between the interface specification and the implementation, in data format or meaning.
- Resource and state problems left after a call, such as unreleased handles or half-completed changes.

## 3. Closing coverage gaps

Take every uncovered coverage item and classify it.

| Class | Typical sign | Action |
|---|---|---|
| Reachable, no test yet | A path predicate has a solution | Derive the test (workflow step 5), re-measure |
| Needs a controlled dependency | Branch depends on a failure of a collaborator, time or a resource | Specify a stub, driver or test double or a fault injection; add the test |
| Unreachable | The path predicate has no solution (contradictory or always-true conditions) | Record as a suspected defect or dead code (control-flow anomaly); exclude with the reason and send it to the code owner or to **static-analysis** |
| Defensive code | Guard that the surrounding code or the type system makes impossible | Ask the code owner; remove it, or accept the gap with a recorded decision |
| Out of scope by risk | Low-risk code with the cost of the test above its value | Record who accepted the gap and on what basis (practice note) |
| Blocked | Needs data, environment or an answer to a question | Record as an open question with the affected items |

Procedure for an unreachable-looking item:
1. Write the path predicate from entry to the item.
2. Try to solve it for concrete inputs. If a solution exists, the item is reachable and the work is a test design problem, not a code problem.
3. If the predicate is contradictory, find which two conditions conflict and quote them.
4. Report the item as an observation with location, the conflicting conditions and the effect on coverage; do not delete the item from the denominator silently.

After closing gaps:
- Re-measure, show the new numerator and denominator, and list the remaining exclusions.
- Ask whether the criterion was strong enough. A fully covered unit that fails in operation suggests a stronger criterion for that unit, or a gap in black-box coverage (practice note).
- Remember that a branch exercised by a test is not proof that the branch is correct: the expected result must have been checked against the oracle [CTFL 4.3.2].
