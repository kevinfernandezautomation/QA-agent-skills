---
name: accessibility-review
description: Reviews a web or software product for accessibility the ISTQB way. Fixes the standard and ambition level (WCAG level A, AA or AAA, ISO 9241-171, applicable accessibility legislation), identifies the users with disabilities and the assistive technology affected, assesses accessibility risks to decide where to review most deeply, then evaluates screens and flows against the guideline checklist, consolidates findings with severity, and writes a report with recommendations and prevention advice. Use when asked to "check accessibility", "review against WCAG", "is this accessible for screen reader users", "accessibility audit", "accessibility risks", "what accessibility standard applies", "keyboard accessibility check", "write an accessibility report" or "which accessibility level should we target". Does not replace testing with real users who have disabilities.
metadata:
  title: "Accessibility Review"
  activity: "Non-functional testing"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CT-UT v1.0 (2018)"
  glossary: "ISTQB Glossary terminology"
  summary: "Reviews a product against accessibility standards, weighs the risk to affected users and reports prioritised findings."
---
# Accessibility Review

Review a product for the barriers it puts in front of users with disabilities or limitations. Fix which accessibility standard and which level apply, find out who is affected and how serious the risk is, evaluate the product against the guidelines of that standard in a structured usability review, and report findings that a team can prioritise and fix. Accessibility is the degree to which people with the widest range of characteristics and capabilities can use the product to reach a goal in a context of use [UTFL-1.1.1].

Citations in square brackets name the learning objective (for example `[UTFL-4.2.2]`) or the CT-UT section a statement is based on. Statements marked "(practice note)" are practical guidance added beyond the syllabus; the CT-UT syllabus supplies the frame (risks, standards, review method) and the checklists of success criteria in the references are practice notes drawn from the accessibility guidelines themselves.

## When to use

- A user asks whether a website, application or document is accessible, or to review or audit it for accessibility.
- A conformance target must be chosen or explained: WCAG level A, AA or AAA, ISO 9241-171, a legal basis.
- Accessibility risks for a project or feature must be assessed, or review effort must be focused on the riskiest parts.
- Accessibility findings must be consolidated, rated and reported, or a guideline set and team training proposed.

## When not to use

- The goal is general ease of use for all users, or a test with users and tasks → **usability-testing**, which can run accessibility-focused sessions once this review has removed obvious barriers.
- Accessibility of a mobile app on device settings and platform guidelines is the question → **mobile-app-testing**, and use this skill for the standards and the review method.
- Functional defects found on the way → **defect-reporting**.
- A broader product risk analysis is needed → **risk-based-testing**.
- Legal advice is wanted: this skill describes what the syllabus says about legislation and does not decide legal compliance.

## Inputs

Required: the **object to review**: a live product, build, prototype, screenshots, design documents, markup or source. State which of these you could actually access (practice note).

| Input | Used in | If missing — record an assumption and continue |
|---|---|---|
| Standard, version and level required (contract, policy, law) | Step 1 | Propose WCAG at level AA as the ambition level and mark it PROPOSED |
| Jurisdiction and legal context | Step 1 | List the legislation the syllabus names and ask the owner to confirm applicability |
| Product type (web content, desktop or mobile software, document) | Steps 1, 4 | Infer from the object |
| User groups, assistive technology to support, context of use | Step 2 | Assume the main groups in the checklist (vision, hearing, motor, cognition, speech) and standard assistive technologies |
| Key tasks and journeys; features by importance and usage | Step 3 | Take sign-up or log-in, the main task flow, forms, payment or submission, and help |
| Earlier audits, known issues, accessibility guidelines of the organisation | Steps 3–6 | Review from scratch |
| Ability to run the product with a keyboard, zoom and assistive technology, or to run an automated checker | Step 5 | Static review of markup, source or documents only; mark criteria that need running software "not tested" |

Never claim conformance from a partial review: report only what was evaluated, with what method, and what remains untested.

## Workflow

### 1. Fix the scope, the standard and the ambition level

- Define the scope: product, version, pages, screens and flows covered, and those excluded.
- Say whether the review is formative (a design or prototype, to guide fixes) or summative (a finished product, to judge it against the target); the stage changes how findings are used [UTFL-1.2.3].
- Choose the standards that fit the product [UTFL-3.2.1]. For web content use the Web Content Accessibility Guidelines (WCAG), whose guidelines carry three levels, A, AA and AAA; for software generally use ISO 9241-171, which defines terms (such as screen reader) and gives over 140 guidelines. See references/standards-and-conformance.md.
- Define the ambition level. The syllabus recommends level AA, which covers the basic requirements and the biggest barriers [CT-UT 1.2.3]. Record the WCAG version, since the syllabus refers to WCAG 2.0 and later versions add criteria (practice note).
- Note the legislation that may apply and how it is read: the UK Equality Act 2010 (level A commonly seen as the legal minimum, some regard AA as the minimum for proper accessibility), the Americans with Disabilities Act and the Rehabilitation Act of 1973 with its Section 508 for federal agencies [UTFL-3.2.2]. Tell the owner that legal applicability must be confirmed by them; do not give legal advice.
- Also note applicable user interface guidelines and standards of the platform or organisation [UTFL-3.1.1].

### 2. Identify the affected users and their assistive technology

- Name the user groups with disabilities or limitations for this product and their assistive technology: the direct interaction between a user with disabilities and the product is what is evaluated [CT-UT 1.2.3; UTFL-1.2.1].
- Describe the context of use of each group: users, tasks, equipment (including assistive hardware and software), environment [UTFL-1.1.1].
- Accessibility evaluation targets accessibility barriers rather than general efficiency or satisfaction; if software will be used by disabled people, include them early in the reviews [UTFL-1.2.1].
- Where users are not available, say so; the review then rests on expert judgment and standards (practice note).

### 3. Assess accessibility risks and set review depth

- Identify risks using interviews, workshops, brainstorming, past experience and checklists, with the broadest feasible group of stakeholders [CT-UT 2.1; UTFL-2.2.1].
- Typical accessibility risks: people with disabilities cannot use the product, which can violate regulations; the product is incompatible with software or hardware that these people use [CT-UT 2.2.3]. Consider related usability and user experience risks that arise from the same barriers.
- Rate each feature or journey by the number of affected users, usage frequency, damage when a task cannot be completed, criticality of the task for the business or the user, external visibility and legal exposure [CT-UT 2.1]. See references/risk-and-findings-templates.md.
- Identify project risks for the review itself: lack of qualified specialists, evaluation too late to fix, unrealistic evaluation environment, unusable report, missing requirements [UTFL-2.2.2; CT-UT 2.2.4].
- Set the review depth per journey: full criteria review to the chosen level for high-risk journeys, sampled review for the rest (practice note).

### 4. Prepare the review

- Define goals with stakeholders, select the review method and the reviewers [CT-UT 4.1.1]. Methods are the informal, the expert and the heuristic evaluation [UTFL-4.2.1]. Experts combine well with a structured pass over a criteria list, which reduces the risk of missing something [CT-UT 4.2.2].
- Use the guidelines of the chosen standard as the checklist. Reviewers must understand the criteria before starting and must not substitute personal rules; findings that cannot be tied to a criterion are expert-review findings [UTFL-4.2.2].
- Choose the evaluation techniques you can perform: keyboard-only operation, text and zoom enlargement, screen reader or other assistive technology walkthrough, colour and contrast measurement, markup and accessibility-tree inspection, an automated checker for the part it can detect (practice note). See references/review-checklist-and-techniques.md.
- If sessions with users with disabilities are planned, use think aloud, focus on mistakes related to accessibility barriers, and give tasks aimed at areas of concern instead of general use [CT-UT 1.2.3].
- Prepare the record: one row per criterion and location, with result values pass, fail, not applicable, not tested.

### 5. Review the product

- Each reviewer works alone first, starting from: who uses the product, why, with which goals, and from which perspective [CT-UT 4.1.1]. Then evaluate each in-scope page, screen or flow against each criterion at the target level and below.
- Collect evidence with every failure: location, what was observed, the criterion, the affected group, and how it was found (technique, assistive technology and version).
- Record only findings that can be attributed to a criterion as guideline findings [UTFL-4.2.2]. Mark additional barriers as expert findings.
- Include positive findings (practices that work and should be kept) (practice note).
- If you can only inspect markup, source or design files, review what these show (names, labels, text alternatives, structure, focus handling, colour values) and mark everything that depends on rendered behaviour as not tested.

### 6. Consolidate, rate and prioritise

- With more than one reviewer, meet and keep only findings with consensus; present the majority-supported ones to the author and stakeholders [CT-UT 4.1.1]. A single-reviewer review has no consensus: label findings unconfirmed (practice note).
- Rate each finding (practice note scale in references/risk-and-findings-templates.md) from the affected user's viewpoint using: the level of the failed criterion (A, AA, AAA), whether the task can still be completed, how many users and how often, and the legal exposure from Step 1.
- Group findings by root cause (for example one unlabelled component used everywhere) so that fixes are efficient.
- Keep the list short and ordered by priority, as for any usability review report [CT-UT 4.1.1].

### 7. Report the results

- One reviewer writes the report; its contents resemble those of a usability test report: summary, objectives, method, findings with recommendations, contacts [CT-UT 4.1.1].
- Add a scope and conformance statement: standard, version, level, pages and flows, techniques and assistive technology used, number of criteria passed, failed, not applicable and not tested, and the limits of the review.
- Give recommendations that a developer or designer can act on, mapped to the criterion.
- Report risk in terms of affected users and legal exposure so that management can decide.

### 8. Recommend prevention and follow-up

- Propose preventive measures from the syllabus advice: guidelines for accessible design that meet legal requirements and the ambition level and are themselves usable and reviewed for accuracy; an accessibility hotline that answers development questions within an agreed time; training on legal requirements, the guidelines and how to apply them, evaluation tools and techniques, and the link between usability and accessibility [CT-UT 1.2.3].
- Consider accessibility during design, not only afterwards: both usability and accessibility belong to the design phase [CT-UT 1.3]. In agile teams add quick accessibility checks to each iteration (practice note, consistent with [UTFL-1.3.3]).
- Plan re-review of failed criteria after fixes and a regression pass of the key journeys.

## Output format

```markdown
# Accessibility review — <product, version>

## Summary
- Scope and standard: <standard, version, level> (PROPOSED | agreed)
- Evidence base: <what was run or inspected; assistive technology; reviewers>
- Criteria: <n> passed / <n> failed / <n> not applicable / <n> not tested
- Findings: <n> total (<n> blocker, <n> serious, <n> moderate, <n> minor)
- Highest risks and main recommendation: <2–4 lines>
- Status: AI-generated draft; findings are unconfirmed unless stated

## 1. Scope, standards and legal context
- In scope / out of scope:
- Standards and ambition level; legislation noted (not legal advice):

## 2. Users and assistive technology
| Group | Barrier types | Assistive technology | Journeys that matter |
|---|---|---|---|

## 3. Risk assessment
| ID | Risk | Affected group | Likelihood | Impact | Review depth |
|---|---|---|---|---|---|

## 4. Method and coverage
| Journey or page | Technique | Criteria checked | Not tested (reason) |
|---|---|---|---|

## 5. Findings
| ID | Criterion and level | Location | Observation and evidence | Affected users | Severity | Recommendation | Confidence |
|---|---|---|---|---|---|---|---|

## 6. Positive findings
- P-1:

## 7. Recommendations and prevention
- Fix first / fix next / preventive measures / re-review plan:

## Assumptions & open questions
- **A-1**: <assumption>. Affects: <step or finding>. Blocking: no
- **Q-1** (confirms A-1): <question>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] The standard, its version and the level are stated and marked as agreed or PROPOSED; legislation is described without legal advice.
- [ ] The affected user groups and their assistive technology are named, and the context of use is described.
- [ ] Risks cover both product risks (barriers, incompatibility with assistive technology, regulation) and project risks of the review, with the factors used to set review depth.
- [ ] Every finding names a criterion and level, a location, evidence, the affected group, a severity and a recommendation; findings not tied to a criterion are labelled as expert findings.
- [ ] Single-reviewer and unverified findings are labelled unconfirmed; nothing is reported as observed unless it was.
- [ ] The conformance statement lists what was passed, failed, not applicable and not tested, and does not claim conformance for the whole product.
- [ ] Recommendations include prevention (guidelines, training, hotline) and a re-review plan.
- [ ] The first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Scope, standards, ambition level, legislation | CT-UT 1.2.1, 1.2.3, 3.1, 3.2 | UTFL-1.1.2, UTFL-1.2.3, UTFL-3.1.1, UTFL-3.2.1, UTFL-3.2.2 |
| 2 Affected users and context | CT-UT 1.1, 1.2 | UTFL-1.1.1, UTFL-1.1.2, UTFL-1.2.1, UTFL-1.2.2 |
| 3 Accessibility risks | CT-UT 2.1, 2.2 | UTFL-2.2.1, UTFL-2.2.2 |
| 4 Preparing the review | CT-UT 1.2.2, 1.2.3, 4.1, 4.2 | UTFL-1.2.2, UTFL-4.1.1, UTFL-4.2.1, UTFL-4.2.2 |
| 5 Reviewing | CT-UT 4.1.1, 4.2.3 | UTFL-4.1.1, UTFL-4.2.2 |
| 6 Consolidating and rating | CT-UT 4.1.1 | UTFL-4.1.1 |
| 7 Reporting | CT-UT 4.1.1 | UTFL-4.1.1 |
| 8 Prevention and follow-up | CT-UT 1.2.3, 1.3 | UTFL-1.1.2, UTFL-1.3.1, UTFL-1.3.2, UTFL-1.3.3 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **usability-testing**: use it for sessions with users, heuristic evaluation of general usability and survey methods; accessibility-focused sessions can build on this review.
- **risk-based-testing**: use it when accessibility risk must be ranked against other product risks.
- **mobile-app-testing**: use it for accessibility settings and platform guidelines on mobile devices.
- **defect-reporting**: use it to turn accepted findings into defect reports in the team's tracker.

## References

Read a reference only when you reach the step named.

| File | Read when |
|---|---|
| references/standards-and-conformance.md | Step 1 and Step 7: standards, WCAG levels with examples, ISO 9241-171, legislation, how to state a target and a conformance result. |
| references/review-checklist-and-techniques.md | Steps 4–5: criteria checklist by area, how to test each with and without running the product. |
| references/risk-and-findings-templates.md | Steps 3, 6 and 7: risk register, severity scale, finding record, report outline. |
