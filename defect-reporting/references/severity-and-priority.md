# Severity and priority

Read this before rating severity and proposing priority (workflow step 7), and when the team has not supplied its own scales. Citations in parentheses name the syllabus section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

## 1. Two different questions

| | Severity | Priority |
|---|---|---|
| Question | How bad is the impact of this defect? | How soon should it be fixed, compared with other work? |
| ISTQB basis | Degree of impact on the interests of stakeholders or on requirements (CTFL 5.5); impact on the system under test or its stakeholders (CTAL-TM 2.3.5); impact on developing, testing or operating the component or system (ISTQB Glossary) | Priority to fix (CTFL 5.5); the importance given to a task according to defined criteria (ISTQB Glossary); set relative to other tasks after weighing the benefits, risks and costs of fixing (CTAL-TM 2.3.2) |
| Who decides | Usually proposed by the reporter and reviewed in triage (practice note) | The defect management committee (which may include the product owner), often in a triage meeting; the test manager and testers provide objective information (CTAL-TM 2.3.2) |
| Your role | Assess it from the evidence | Propose it, labelled "proposed", with the facts that decision-makers need |

Rate them independently. A high severity does not imply a high priority, and the reverse.

Do not take severity from the test case: an important test case can fail because of a cosmetic defect, so test criticality and defect severity can differ (CTAL-TA 5.3.1).

## 2. Default severity scale

Use the team's scale when given. Otherwise use the four levels that CTAL-TA 5.3.2 gives as an example of severity-based classification. The criteria below are a practice note.

| Level | Use when the failure… |
|---|---|
| Critical | causes a security or safety breach, a crash or unavailability of the system or of a core function, a breach of a legal or contractual requirement, or loss or corruption of data that is widespread or cannot be recovered |
| Major | makes a required function produce wrong results or become unusable for some users or conditions, causes data errors that are limited and recoverable, or seriously degrades a quality characteristic, while the rest of the system keeps working |
| Minor | causes a limited deviation from requirements with little consequence. Examples are an inconvenient behaviour that users can easily get around, an unclear message, or a non-essential function that deviates |
| Trivial | has negligible impact on use or requirements: cosmetic or wording issues that do not mislead |

Factors to consider (practice note):

- the requirement or stakeholder interest affected, and which quality characteristic (functional suitability, performance efficiency, compatibility, usability or interaction capability, reliability, security, maintainability, portability or flexibility, safety; CTFL 2.2.2);
- the consequence when the failure occurs: data, money, safety, security, legal exposure, ability to complete a task;
- the extent: one function, several functions, the whole system;
- recoverability: whether the user or system can recover without loss.

How to pick a level (practice note):

1. Start from the worst consequence the evidence shows when the failure occurs.
2. Check extent (one field, function or condition, or many) and recoverability (whether the user or system can restore the correct state without loss). When the scale's wording fits two levels, these decide, and the rationale names the deciding factor.
3. Do not raise severity for a worse consequence that is only plausible, such as one suggested by a root-cause hypothesis. Record it under Impact as "not evidenced", name the check that would show it, and say when to re-rate.

Frequency and the availability of a workaround mainly influence priority; record them under Impact and use them in the priority rationale (practice note). If the team's scale explicitly includes workarounds in severity, follow it and say so.

## 3. Default priority scale

Use the team's scale when given. Otherwise (practice note):

| Level | Meaning |
|---|---|
| Immediate | Fix before any other planned work; it blocks a release, an important business activity or further testing |
| High | Fix in the current iteration or before the next release |
| Medium | Plan the fix in a coming iteration or release |
| Low | Fix when convenient, or accept the defect and record the decision |

Factors to consider (practice note, consistent with CTAL-TM 2.3.2 and 2.3.3):

- business importance of the affected function and the risk level of the related product risk (see risk-based-testing);
- how often the failure occurs and how many users or transactions are affected;
- whether an acceptable workaround exists;
- whether the defect blocks other development or testing work;
- release dates, contractual or regulatory deadlines;
- cost and risk of the fix itself, including the regression risk of changing that area;
- visibility to users or customers.

## 4. Rationale

Write one or two sentences for each value, using facts from the report:

- Severity: `<Level> because <consequence> for <stakeholder or requirement>, when <condition>.`
- Priority (proposed): `<Level> because <business factor>; <frequency or extent>; <workaround>; <deadline, blocking or risk>.`

Generic illustrations of independent values (practice note):

- High severity, low priority: the failure would corrupt stored data, but it occurs only in a function scheduled for removal and a workaround is documented.
- Low severity, high priority: a wording error with no functional effect appears on a highly visible screen, such as the first page every user sees.

## 5. Things to avoid

- Raising severity to get attention, or lowering it because the fix looks easy.
- Giving every defect the same level; if all are "Major", the scale is not being used.
- Setting priority on behalf of the business without labelling it "proposed".
- Rating severity or priority for a false-positive result or a change request as if it were a defect; record its urgency as a testware or backlog item instead.
- Changing a severity or priority already set by the team without stating why.
