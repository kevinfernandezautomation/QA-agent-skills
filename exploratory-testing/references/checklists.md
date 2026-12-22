# Checklists for checklist-based testing

Read at Step 4 (build) and Step 9 (maintain) of the workflow. Citations: [FL-4.4.3] checklist-based testing, [TA-3.4.2] checklists supporting experience-based test techniques. Statements marked "(practice note)" go beyond the syllabi.

## 1. What a checklist does

In checklist-based testing the tester designs, implements and executes tests to cover the test conditions on a checklist. Checklists can be built from experience, from knowledge of what matters to users, or from an understanding of why and how software fails [FL-4.4.3]. They can support functional and non-functional testing, for example a list of usability heuristics [FL-4.4.3]. They give consistency across test cycles and across testers, make sure known essential aspects are not overlooked, and cut the effort of documenting test cases when requirements change often [TA-3.4.2]. They are quick tools for experienced people, not step-by-step how-to guides [TA-3.4.2].

Practice note: high-level checklist items leave more variation between runs, which can give more coverage and less repeatability.

## 2. Build a checklist in four steps

1. **Scope, objective and format.** State the test item, the test level, the users or roles, and the purpose (for example "check input forms" or "assess usability"). Choose the format (section 3).
2. **Collect sources.** Experienced testers, developers and users; defect libraries and defect taxonomies; documentation; product risk analysis; existing test cases and scenarios [TA-3.4.2].
3. **Write the items.** Rules in section 4.
4. **Structure and prioritise.** Group the items into categories, such as functional area, user role or test level, and give each item a priority from its importance, potential impact and risk level [TA-3.4.2]. Use a template or a standard checklist when one exists [TA-3.4.2].

## 3. Choosing the format (practice note)

| Format | Shape | Use when |
|---|---|---|
| Read-do | A list of things to consider or to try, worked through one by one (for example the invalid inputs to try in a field) | The checks are well understood and should be done every time |
| Do-confirm | The tester works freely, then confirms with the list that nothing was left out (for example "Are the results relevant?") | Experienced testers, open exploration, the list guards against omissions |

## 4. Rules for items

- A question that can be answered yes, no or not applicable [TA-3.4.2].
- Checkable on its own and directly [FL-4.4.3].
- Clear, specific, unambiguous, consistent, relevant, maintainable, actionable and measurable [TA-3.4.2].
- Not automatable by a tool, not an entry or exit criterion, and not too general [FL-4.4.3].
- Traceable to its source (defect taxonomy entry, requirement, risk, past defect) so it can be retired when the source changes (practice note).
- Weak: "Is the form usable?" (too general). Better: "Does every required field show an error message next to the field when it is left empty?"

## 5. Checklist template

One table per category, with the category as the heading, or one table with a Category column.

| Item | Question (yes / no / n.a.) | Priority | Traces to | Result | Note |
|---|---|---|---|---|---|
| CL-1 | Does ...? | high | CON-n or risk R-n; source | not run | |

Rules:
- Result values: yes, no, not applicable, not run. A "no" always creates a finding with evidence; a "not applicable" needs a reason.
- Keep the whole checklist short; split a long list by category into several lists (practice note).

## 6. Neutral example items (practice note)

| Category | Example questions |
|---|---|
| Input handling | Is an empty required field refused with a message that names the field? Is input longer than the maximum refused or cut with a clear signal? |
| Messages and results | Does every error message say what happened and what to do next? Are numbers, dates and currency shown in the format of the user's locale? |
| Data integrity | Does a cancelled operation leave no partial data? Does a repeated submit leave exactly one record? |
| Navigation and state | Can the user go back and forward without losing entered data? Is a session ended cleanly when it expires? |
| Access | Is an action offered only to roles that may perform it? Is the same action refused when called directly? |

## 7. Maintain the checklist

A checklist is never final [FL-4.4.3, TA-3.4.2].
- Developers learn to avoid repeated errors, so some items lose their value over time; remove items that have not found a defect for a defined period and say how long that period is (practice note).
- Add items for newly found defects of high severity [FL-4.4.3].
- Review the checklist when the test object, the risks or the users change.
- Record the version of the checklist used with each run so results can be compared.

## 8. Reporting (practice note)

Report items answered out of items listed as counts (yes, no, not applicable, not run), not as a percentage of coverage. Link each "no" to a finding or defect.
