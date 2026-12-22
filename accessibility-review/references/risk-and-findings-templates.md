# Accessibility risks, severity, findings and report templates

Use at Steps 3, 6 and 7 of the accessibility-review workflow. Sources: CT-UT 2.1, 2.2, 4.1.1. Items marked "(practice note)" go beyond the syllabus.

## 1. Risk identification [CT-UT 2.1, UTFL-2.2.1, UTFL-2.2.2]

A risk is a factor that could lead to a future event with negative consequences, expressed as impact and likelihood. Product risks affect the quality of the product; project risks affect the ability to deliver the accessibility objectives.

Ways to find risks: interviews; risk workshops; brainstorming; past experience; checklists. Include a broad sample of stakeholders: domain experts, end users, usability experts, acceptance testers, usability professionals who are not experts, design team members, customer representatives.

Factors for assessing a feature or journey: number of users affected; type and background of the users; frequency of use; harm when a task cannot be completed; criticality of the task for the business; external visibility. Add the legal exposure noted in Step 1 (practice note).

### Typical product risks [CT-UT 2.2.3]

- The product cannot be used by people with disabilities, which may breach regulations.
- The product is incompatible with other software or hardware that people with disabilities use.

Related usability and user experience risks that the same barriers create (shortened from CT-UT 2.2.1 and 2.2.2): users give up or ask for support; word spreads and trust falls; people are forced to use an unusable tool and productivity falls; liability for harm or financial loss from a poor or deceptive interface; purchases abandoned.

### Typical project risks for the evaluation [CT-UT 2.2.4]

| Kind | Examples (condensed) |
|---|---|
| Organisational | Lack of qualified accessibility specialists; developers who do not know the basic principles; low maturity; too little management attention to results because they seem subjective; no independence of the quality process; evaluators who exaggerate minor issues; missing requirements; accessibility absent from the plan |
| Technical | No evaluation at all; evaluation too late to fix; no re-evaluation once experienced users exist; no testable requirements; no written procedures; unrealistic environment (tiny data set, no interruptions, high-end hardware that hides problems); unusable report; limited availability of qualified users |
| Supplier | Suppliers lack qualification; ignore agreed guidelines; deliver results late or not at all |

## 2. Risk register template

| ID | Risk (cause, event, consequence) | Journey or feature | Affected group | Factors (users, frequency, harm, criticality, visibility, legal) | Likelihood | Impact | Level | Review depth |
|---|---|---|---|---|---|---|---|---|
| AR-1 | Custom date picker cannot be used by keyboard; screen reader users cannot book; complaints and legal exposure | Booking | Keyboard and screen reader users | High frequency, key task, visible | High | High | High | Full criteria review at the target level, with assistive technology |
| AR-2 | Help articles lack headings; hard to navigate by assistive technology | Help centre | Screen reader users | Low frequency, low harm | Medium | Low | Low | Sample review |

Review depth by level (practice note): High = every criterion at the target level on every state of the journey, with the assistive technology listed in Step 2; Medium = key states and automated checks plus keyboard and screen reader on the main path; Low = automated check plus a spot check.

## 3. Severity scale (practice note)

The syllabus's rating scale for usability problems belongs to usability testing. For accessibility findings use a scale like this and state the rule used:

| Severity | Definition |
|---|---|
| Blocker | A group of users cannot complete a key task at all, or cannot perceive essential information |
| Serious | The task can be completed only with great effort, a workaround or outside help |
| Moderate | Noticeable difficulty or delay; a workaround exists and is discoverable |
| Minor | Small inconvenience or best-practice deviation with little effect on task completion |

Adjust upward for: failure at level A, a high-frequency or legally exposed journey, no workaround, or an affected group that cannot avoid the product. Adjust downward for rarely used pages with simple workarounds. State the criteria level separately; do not let the level replace the severity.

## 4. Finding record (practice note)

| Field | Content |
|---|---|
| ID | AF-n |
| Criterion and level | For example "1.1.1 non-text content, level A" in the standard and version named in Step 1 |
| Location | Page, screen or component, and the state in which it occurs |
| Observation | What happens, measured or quoted exactly (for example a contrast ratio, or the name announced) |
| Evidence | Technique, assistive technology and version, screenshot or markup excerpt |
| Affected users | Group and the consequence for them |
| Severity | Blocker, serious, moderate, minor, with the reason |
| Recommendation | The change that meets the criterion; do not prescribe a design beyond that |
| Root cause group | For example "shared button component" |
| Confidence | Consensus of n reviewers, confirmed by user session, or single-reviewer unconfirmed |

Rules: one finding per distinct barrier and root cause; a general statement ("labels are missing") needs at least two concrete locations; keep findings that were agreed by the reviewers only [CT-UT 4.1.1].

## 5. Review process record [CT-UT 4.1.1]

| Step | Record |
|---|---|
| Prepare | Goals, method, reviewers, checklist and standard version |
| Present (optional) | Whether the author presented the product; how bias was limited |
| Evaluate alone | Each reviewer's questions: who, why, goals, viewpoint; findings |
| Consensus | Findings kept, findings dropped and why |
| Present | Audience and date |
| Report | Author of the report |

## 6. Report outline

1. Summary (scope, standard and level, counts per result, highest risks, recommendation).
2. Scope, standards and legal context (not legal advice).
3. Users and assistive technology.
4. Risk assessment.
5. Method and coverage, including what was not tested.
6. Findings, ordered by priority, with positive findings.
7. Recommendations: fix first, fix next, preventive measures (guidelines, training, hotline), re-review plan.
8. Assumptions and open questions.
9. Contacts.

Style: short and precise; only the most important findings in the main report, more in an annex (practice note); written so that a developer can reproduce each finding.
