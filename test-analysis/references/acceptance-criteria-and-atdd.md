# Acceptance criteria and ATDD

Read this file at workflow step 6 (checking user stories) and step 7 (rewriting acceptance criteria). It is based on CTFL 2.1.3 and 4.5. Lines marked "(practice note)" are additions that go beyond the syllabus.

## 1. Checking a user story (CTFL 4.5.1)

A user story describes a feature that brings value to a user or purchaser of the system. Check its three Cs:
- **Card**: the medium that holds the story, such as a backlog entry.
- **Conversation**: how the software will be used. It may be written down or verbal; ask for notes from it if they exist.
- **Confirmation**: the acceptance criteria.

The usual format is "As a [role], I want [goal], so that [business value]", followed by the acceptance criteria. A story without a clear role, goal or value is a finding: an Omission, or a Validation concern when the value is doubtful.

Check INVEST. In the table below, the "What to check" column and the finding types are a practice note.

| Criterion | What to check | Finding type if violated |
|---|---|---|
| Independent | The story can be delivered and tested without waiting for another story, or the dependency is explicit | Omission (undeclared dependency) |
| Negotiable | The story states the need and leaves the solution open, unless a constraint is genuine | Unnecessary information |
| Valuable | The "so that" clause names a real benefit for the stated role | Validation concern |
| Estimable | There is enough information for the team to size the work | Omission or Ambiguity |
| Small | The story fits in one iteration. Several independent behaviours suggest it should be split | Deviation from standard (or a proposal to split) |
| Testable | Every acceptance criterion has an observable, measurable outcome and a determinable expected result | Untestable statement |

If a stakeholder cannot say how they would test a story, the story may be unclear, may not reflect something valuable to them, or the stakeholder may need help with testing (CTFL 4.5.1). Turn this signal into a question.

## 2. What acceptance criteria are for (CTFL 4.5.2)

Acceptance criteria are the conditions an implementation must satisfy for stakeholders to accept the story. They can therefore be treated as test conditions. Use them to:
- define the scope of the story;
- reach consensus among stakeholders;
- cover positive as well as negative scenarios;
- serve as the basis for acceptance testing of the story;
- allow accurate planning and estimation.

Check the existing criteria against each of these purposes. A criterion set that describes no negative scenario, or leaves the scope open, is incomplete.

## 3. Choosing a format (CTFL 4.5.2)

- **Scenario-oriented**, such as the Given/When/Then format used in BDD: use it for behaviour that unfolds as a sequence, or that depends on a prior state or context.
- **Rule-oriented**, such as a bullet-point verification list or an input/output mapping table: use it for validations, calculations, permissions, and rules with several conditions.
- **Custom team format**: allowed, as long as the criteria are well defined and unambiguous. If the team already uses a format, keep it.

The use cases given for the first two formats are a practice note. Do not force everything into Given/When/Then. A rule with many condition combinations is clearer as a table (practice note).

## 4. Rules for rewriting acceptance criteria (practice note)

1. **Preserve intent.** A rewrite makes the criterion testable; it never changes what the product owner asked for. When you must choose between interpretations, label the choice "Assumed (A-n)" and ask the matching question.
2. **One behaviour per criterion.** Split compound criteria and label them "Split". Several observable outcomes of the same behaviour (for example: rejected, state unchanged, message shown) stay in one criterion.
3. **Given** states the context or precondition: a state or data situation, not a sequence of user-interface actions. **When** states one triggering event or action. **Then** states an observable outcome, such as a state, output, message or stored data. Use **And** only to add to the same step.
4. **Write declaratively.** Describe *what* happens, not which buttons are clicked, unless the interaction itself is the requirement.
5. **Make outcomes measurable.** Give explicit values, units, inclusive or exclusive bounds, time limits and measurement conditions. Use only values the test basis states. Mark the rest `[TBC – Q-n]`.
6. **Remove vague terms**, as listed in `test-basis-review-checklist.md` section 4B.
7. **Cover negative scenarios**: invalid input, missing data, forbidden roles, unavailable dependencies. If the original has none, propose them, labelled "Added (F-n)", where F-n is the omission finding.
8. **Cover the relevant non-functional quality characteristics** with measurable targets. If no target is given, add a criterion with a placeholder and a question; do not choose a number yourself.
9. **Stay within the story** (CTFL 4.5.3). Behaviour that belongs to another story becomes a note or a question, not a new criterion.
10. **Avoid duplicates.** No two criteria should describe the same characteristic of the story (CTFL 4.5.3 states this for the test cases derived from them).
11. **Trace each criterion** to its original criterion and its TB element.

Label every criterion with one change type (practice note):

| Label | Meaning | Needs product owner confirmation? |
|---|---|---|
| Unchanged | Already testable | No |
| Clarified | Same meaning; wording made precise | Recommended |
| Split | One original criterion became several | Recommended |
| Assumed (A-n) | One interpretation chosen among several | Yes |
| Added (F-n) | New criterion that fills an omission | Yes |

When more than one label applies, use the first that fits, in this order (practice note): Added (F-n) for any criterion with no original; otherwise Assumed (A-n) if any part rests on an assumption; otherwise Split; otherwise Clarified; otherwise Unchanged. Mention a further assumption or placeholder inside the criterion, for example "(interim A-4)" or `[TBC – Q-2]`.

## 5. Templates

These neutral illustrations show the form only.

**Scenario-oriented**
```
AC-1 (Assumed A-2; traces to TB-4)
Given a record in state "Draft" that belongs to the current user
When the user submits the record
Then the record's state is "Submitted"
And the user can no longer edit the record
```
A-2: the test basis does not say whether a submitted record stays editable; Q-2 asks the product owner. Because the last line rests on A-2, the whole criterion is labelled "Assumed".

**Rule-oriented (input/output table)**

Original: "The field accepts whole numbers within the allowed range. Other values show an error."
Findings: the allowed range and whether its bounds are inclusive are not stated (Omission, F-1); the error message is not stated (Omission, F-2); whether the field may be left empty is not stated (Omission, F-3). Matching questions: Q-1 (F-1), Q-3 (F-2), Q-4 (F-3).

| AC | Input to the field | Expected result | Label |
|---|---|---|---|
| AC-2 | Whole number inside the allowed range `[TBC – Q-1]` | Accepted | Split |
| AC-3 | Whole number outside the allowed range | Rejected with error message `[TBC – Q-3]` | Split |
| AC-4 | Value that is not a whole number | Rejected with error message `[TBC – Q-3]` | Split |
| AC-5 | Empty field | `[TBC – Q-4]`: rejected, or accepted with a default value | Added (F-3) |

The table states the rule and its classes, using only what the original says; everything else is a placeholder. Choosing representative and boundary values to test it is test design.

**Non-functional**
```
AC-6 (Added F-4; traces to TB-7)
Given [load condition: TBC – Q-5]
When a user requests <function>
Then the response is complete within [time limit: TBC – Q-5]
     for [share of requests: TBC – Q-5], measured at [measurement point: TBC – Q-5]
```

## 6. ATDD and where this skill stops (CTFL 2.1.3, 4.5.3)

ATDD is a collaboration-based, test-first approach: before the story is implemented, team members with different perspectives, for example customers, developers and testers, derive acceptance tests from the acceptance criteria in language the stakeholders understand (CTFL 4.5.3). Related test-first approaches are TDD and BDD. BDD is a collaborative development approach that centres on the behaviour the customer expects, which then forms the basis for testing; it expresses that behaviour as natural-language test cases, usually in Given/When/Then form, that can later be automated (CTFL 2.1.3).

The ATDD flow and which skill covers each step:

| ATDD step (CTFL 4.5.3) | Covered by |
|---|---|
| Specification workshop: analyse, discuss and write the story and its acceptance criteria; resolve incompleteness, ambiguities and defects | **This skill.** It prepares the workshop with findings, draft criteria and questions. The team resolves them together. |
| Create test cases from the acceptance criteria, as examples of how the software should work: positive cases first, then negative cases, then non-functional quality characteristics. Together they must cover every characteristic of the story without going beyond it, and no two may describe the same characteristic. | **test-design** |
| Automate the test cases as executable requirements | Outside this set (practice note) |

To make the handoff work, ensure that the rewritten criteria give test design something to cover in each category: positive behaviour, negative behaviour and the relevant non-functional characteristics. Express each criterion so that stakeholders can understand it; CTFL 4.5.3 asks this of the test cases, and applying it to the criteria is a practice note.
