# Test plan review checklist

Use this file in **Workflow Step 1** when an existing plan is reviewed, and in **Step 9** as the final check of a plan you wrote. It lists review questions per plan section, a severity scale and the findings format. The content of the questions follows the typical content of a test plan and the criteria concepts of the syllabus [FL-5.1.1, FL-5.1.3]; the questions, severity scale and format are practice notes.

Sections: 1 Severity · 2 Questions by section · 3 Consistency checks across sections · 4 Findings format

---

## 1. Severity (practice note)

| Severity | Meaning | Example |
|---|---|---|
| Blocker | The plan cannot be approved or used until fixed | No exit criteria; scope missing |
| Major | The plan can mislead decisions or leaves a significant risk unmanaged | Top product risk with no response; estimate with no basis |
| Minor | Weakness that does not change decisions now | Unclear wording; missing owner on a low risk |
| Note | Improvement idea | Add a diagram of environments |

## 2. Questions by section (practice note)

### Context, scope, objectives

- Is the plan type stated, and is the test item with its version named?
- Is the scope stated as in and out, with a reason for each exclusion?
- Are the test objectives measurable and tied to a stakeholder need?
- Is the SDLC named and does the plan structure fit it?
- Is it clear which test policy and test strategy apply?

### Stakeholders, assumptions, constraints, communication

- Are all roles needed for testing present (including those who provide environments and fix defects)?
- Are assumptions separate from constraints, and does each assumption say what happens if it is false?
- Does each audience have a form, a frequency and an owner for communication?

### Risks

- Are product risks and project risks separate, each with likelihood, impact and level [FL-5.2.1, FL-5.2.2]?
- Does every high product risk have a response in the approach (technique, coverage, test type, review, choice of testers) [FL-5.2.4]?
- Do risk levels visibly affect thoroughness and scope [FL-5.2.3]?
- Does each project risk have an owner and a contingency?

### Test approach

- Is the approach justified from context factors rather than copied from a template?
- Are test levels and test types listed, with who tests, how much is automated and which environment is used?
- Are independence of testing, test data requirements, test environment requirements, deliverables and metrics covered [FL-5.1.1]?
- Are deviations from the test policy and test strategy listed with reasons?

### Entry and exit criteria

- Does each test level (or activity) have entry and exit criteria [FL-5.1.3]?
- Are exit criteria measurable, with threshold, source and owner, and do they mix thoroughness measures with yes/no criteria?
- Is it clear what happens when a criterion is not met, including the case that time or budget runs out?
- For agile work: are Definition of Ready and Definition of Done present and consistent with the exit criteria?

### Prioritisation, effort, schedule, resources

- Is the prioritisation strategy named (risk-based, coverage-based, requirements-based) [FL-5.1.5]?
- Is the effort estimate based on a stated technique with a range and assumptions [FL-5.1.4]?
- Does the schedule fit the milestones and the entry criteria, and is any shortfall recorded as a risk with options?
- Are tools, environments, test data and skills in the resource plan?

### Monitoring, control, reporting

- Does each planned metric serve an exit criterion or a decision [FL-5.3.1]?
- Are report types, audiences and frequency defined, and is there a way to trigger control actions [FL-5.3.2]?
- Does the plan say when and why it will be updated?

## 3. Consistency checks across sections (practice note)

1. Every test objective is served by at least one exit criterion.
2. Every exit criterion has a metric in section 8 and a data source.
3. Every high product risk is addressed by a test level, test type or technique in the approach.
4. Every test level in the approach has entry and exit criteria and an owner.
5. The estimate covers every test activity the approach promises (including test environment setup and test data) and the schedule fits it.
6. Names and terms (test level, test type, severity, status) are used with one meaning throughout.
7. Dates and versions agree in every section.

## 4. Findings format (practice note)

```markdown
## Review findings
| ID | Section | Finding | Severity | Recommendation |
|---|---|---|---|---|
| F-1 | 5 Entry and exit criteria | No exit criterion for the system test level | Blocker | Add a measurable exit criterion, for example risk coverage with a threshold |
```

Summarise by counting findings per severity, then give an overall verdict: usable as is, usable after minor fixes, or return for rework (blockers present). State what was not reviewed (for example "environment section not provided").
