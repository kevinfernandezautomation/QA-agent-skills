---
name: security-test-reporting
description: Evaluates the results of security tests and security testing tools (static analysis, software composition analysis, dynamic scanning, interactive testing, manual and penetration tests). Verifies findings and removes false positives, groups duplicates into demarcated vulnerabilities, adjusts likelihood and impact for the real environment, rates the risk, recommends remediation (hide or avoid) with confirmation and regression tests, and writes confidential need-to-know reports for each audience. Works on results from authorised security testing of the requester's own systems. Use when asked to "triage scan results", "false positives in this security scan", "rate this vulnerability", "write a penetration test report", "security test report", "executive summary of security findings", "remediation plan for vulnerabilities" or "security test status report".
metadata:
  title: "Security Test Reporting"
  activity: "Security testing"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CT-STE v1.0.1; ISTQB CT-SEC (2016)"
  glossary: "ISTQB Glossary terminology"
  summary: "Triages security tool and test results, removes false positives, rates vulnerabilities and reports them confidentially to each audience."
---
# Security Test Reporting

Turn raw security test outcomes and tool output into verified, rated and carefully distributed vulnerability reports. A failed security test means that a specific test found the violation of at least one aspect of confidentiality, integrity or availability, and a good report gives enough detail for the test to be repeated (CT-STE 8.1). Without reporting, testing gives no evidence on which to act. A clean result is never proof of safety: a passed test only shows that the attack vector it tried could not be exploited with that test (CT-STE 8.2).

Citations in square brackets name the syllabus learning objective or section a statement is based on: STE-n.n.n are ISTQB CT-STE learning objectives, AS-n.n.n are ISTQB CT-SEC learning objectives, and "CT-STE 8.2" or "CT-SEC 7.2.3" name a section. Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- A user asks to triage, validate or interpret the output of a security scan or tool, or asks whether findings are real or false positives [STE-8.2.1, STE-9.2.1, STE-9.2.2].
- A user asks to rate, prioritise or explain the severity of a vulnerability or a list of vulnerabilities, or how to close them [STE-8.2.1, STE-8.3.1].
- A user asks for a security test report, penetration test report, interim security status report or an executive summary of security findings, or wants an existing report checked for accuracy, understandability and audience fit [AS-7.2.3].
- A user wants to categorise security testing tools for a use case or document what the tools in use can and cannot show [STE-9.1.1, AS-8.1.1, AS-8.2.1].
- Authorisation: this skill works on results from security testing the requester owns or was authorised to perform. If the origin or authorisation of the results is unknown, say so in the report. Verify findings only by repeating authorised tests inside the agreed scope, and stop at proof; never extend an exploit to confirm impact (practice note).

## When not to use

- The need is to plan security testing or set exit criteria → use **security-test-planning**.
- The need is to design more security tests, for example to fill gaps found while reporting → use **security-test-design**.
- A non-security failure must be written up as a defect → use **defect-reporting**.
- The need is a general progress or completion report for all testing → use **test-monitoring-and-reporting**; use this skill for its security section.
- The need is a general review of static analysis output for code quality → use **static-analysis**.

## Inputs

Required: **results of authorised security testing**: manual test outcomes, penetration test notes, tool output (reports, logs, scan exports). Use the following when available; when something is missing, record an assumption and continue (practice note).

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Security test plan, objectives, exit criteria, report audiences | Steps 1, 8 | Use the audiences in Step 8 and exit criteria "no unaccepted critical or high vulnerability" |
| Test cases or tool run descriptions: tool, category, version, rules or signature date, configuration, scope | Step 2 | Mark the tool "configuration unknown" and lower confidence in its results |
| Environment description and how it differs from production | Step 5 | Assume it differs and that some controls were disabled for testing |
| Asset classification and business impact information | Step 5 | Use technical impact only and mark the rating "business impact not confirmed" |
| Risk matrix or rating scheme used by the organisation | Step 5 | Use the example matrix in references/vulnerability-rating-and-remediation.md |
| Release and change process, risk appetite | Step 6 | Offer all three urgency options and leave the decision to management |
| Earlier reports and open vulnerabilities | Steps 4, 9 | Treat all findings as new |
| Disclosure constraints (contracts, regulations, responsible disclosure) | Step 1 | Restrict distribution to the named authorising entity |

If you can run tests or tools, repeat only the authorised tests that produced a finding, in the agreed environment, to confirm it. If you can only read results, analyse them and label each unconfirmed finding "unverified" with what is needed to confirm it (practice note).

Security results contain credentials, addresses, personal data and details that help attackers. Mask secrets in evidence and refer to them by name; keep the output out of general channels (practice note).

## Workflow

### 1. Set the handling rules before reading the results

- Treat every security test report as confidential. The more failed tests it contains, the more sensitive it and its communication become, and attackers can sit inside the organisation too [STE-8.1.1, CT-STE 8.1].
- Apply need-to-know: define report versions with different levels of detail. People who must fix a vulnerability get the complete report or the relevant fragments [CT-STE 8.1, AS-7.2.1].
- Share results conservatively and only with those who need to know [AS-7.2.1]. Keep findings and evidence in a restricted category with secure storage, and ask the person responsible (for example an IT auditor) whether access must be restricted (practice note).
- Agree with management how and when they want security defect reports [CT-SEC 7.2.2].
- Respect disclosure rules. When a weakness is found, informing the developer first so they can mitigate before wider publication is the responsible way [CT-STE 8.1].

### 2. Inventory the sources and characterise the tools

- List each source: manual test case (ID, outcome, executor) and each tool run (tool, version, rule set date, configuration, target, scope, date) [CT-STE 8.1].
- Categorise each tool: black-box, grey-box or white-box; static or dynamic (static application security testing, software composition analysis, dynamic application security testing, interactive application security testing); open source or closed source [STE-9.1.1].
- Record what each category can and cannot show [STE-9.2.1, STE-9.2.2]:
    - static tools need read access, cover the whole code and configuration, work on incomplete systems, are cheap to run but not aware of context, so they flag code that is never executed;
    - software composition analysis finds known weaknesses in dependencies from public vulnerability data;
    - dynamic tools exercise the running system and scan only predefined attack vectors, so other tests are still needed; they do not reliably cover every common weakness class and can give a false sense of security;
    - interactive tools place an agent in the runtime to see whether known code weaknesses can be exploited.
- Compare tools only carefully: they use different test data, implementations and interpretations of results [CT-SEC 8.1]. Note update frequency and rule currency, and issues specific to open-source tools such as support and configuration effort [AS-8.2.2, AS-8.2.3].
- Note which testing needs the tools cover and which they do not (interfaces, protocols, configurations, code guidelines) [AS-8.2.1]. This feeds the "not tested" part of the report.
- Read references/tool-result-triage.md.

### 3. Triage the findings and remove false positives

- Give every raw finding an ID (F-n) and one disposition: confirmed, false positive, true weakness but not exploitable in context, unverified, or duplicate (practice note). Always record the reason; never delete a finding silently.
- Verify with independent evidence: repeat the test, check the code path or configuration, and where possible confirm with a second method or a tool of a different category, inside the authorised scope [STE-8.2.1] (practice note).
- Check context for static results: is the code reachable, is the component deployed, is the version affected [STE-9.2.1].
- Check failed manual tests for test defects: wrong precondition, wrong account, environment fault (practice note).
- Look for what was not found: say which attack vectors the tools and tests did not cover and do not equate "no finding" with "no vulnerability" [CT-STE 8.2, STE-9.2.2].
- Pass confirmed and unverified findings (with a stated need) to the next step.

### 4. Demarcate the vulnerabilities

- One failed test usually shows one vulnerability, but several tests can show the same one. Group related findings under one vulnerability ID (V-n) [CT-STE 8.2].
- Run similar tests inside the authorised scope to find the boundary of the weakness: other parameters, other input sizes or types, other endpoints, other accounts, other instances and versions [CT-STE 8.2].
- Record the nature (which aspect of confidentiality, integrity or availability is violated, and the weakness type) and the extent (components, versions, accounts, data) [STE-8.2.1].
- Keep the results of demarcation: confirmation tests use them later [CT-STE 8.2].

### 5. Rate the risk

- Make an initial rating from the nature, how easily it can be exploited and the technical impact (practice note). A published scoring system can supply a first value, but its impact assessment can be imprecise for the actual context [CT-STE 8.2].
- Adjust likelihood. Tests usually run outside production, the environment is never identical, and some controls may have been disabled to allow the test. A weakness may still exist but be shielded by production settings. Ask the operations team, who decide on production parameters [CT-STE 8.2].
- Adjust impact. Technical staff find business impact hard to judge; business stakeholders refine it and may find none or a high criticality [CT-STE 8.2].
- Watch for stakeholders who try to influence the adjustment even though the vulnerability is clear; record each adjustment with its reason and who confirmed it [CT-STE 8.2].
- Expect security vulnerabilities to carry a higher severity than comparable functional defects, as in most projects, and describe their nature and implied risk precisely, because management looks at them closely [CT-SEC 7.2.2].
- State the final risk level for each V-n and whether it is above the acceptable level. Read references/vulnerability-rating-and-remediation.md.

### 6. Recommend remediation and urgency

- Evaluate the options for each vulnerability [STE-8.3.1]:
    - hide it (reduce the chance of exploitation or the impact; the defect stays): traffic blocking, virtual patching, switching off or reconfiguring a feature, reducing the scope with address filters or removing external access;
    - avoid it by fixing the system: locate, understand, choose the action, execute, confirmation test, regression test, deploy, monitor;
    - combine them: hide now, fix later.
- Compare options by effect on risk, time, cost, side effects and residual risk (practice note).
- Offer the urgency options and leave the choice to management, guided by its risk appetite: stop operation or go-live; continue with intensive monitoring; put the fix into the normal release plan [CT-STE 8.2].
- Require a confirmation test and regression tests for each action. For hidden vulnerabilities, repeat the exploit attempts and all variants found during demarcation to prove they no longer work [CT-STE 8.2, CT-STE 8.3].
- Add prevention advice where a pattern appears, for example training or secure coding rules (practice note).

### 7. Write the finding records

- Write one record per vulnerability with the fields in references/vulnerability-records-and-audiences.md: environment, preconditions, test data, procedure, expected and actual results, evidence, nature, extent, impact, rating, remediation and status.
- Make it repeatable by another tester. Tools can be named and screenshots attached as evidence [CT-STE 8.1].
- Mask secrets, tokens and personal data in the evidence (practice note).

### 8. Produce a report version for each audience

- Use the report structure: identifier; summary with executive summary, key findings and variances; test process followed with deviations from the plan, methods and tools; comprehensive assessment with coverage against the planned criteria and explanations for what was not tested; summary of results with resolved and unresolved vulnerabilities; evaluation against exit criteria, risks and impact of unresolved vulnerabilities; summary of activities; approvals [CT-SEC 7.2.3].
- Tune the content to the timing, the content needed and the recipients. An executive version differs from an architect's version, and several reports may be needed [AS-7.2.3].
- Report early as well as at the end, because early reports leave more time to fix [AS-7.2.3].
- Check each draft for accuracy, understandability and stakeholder fit [AS-7.2.3].
- If security expectations or acceptance criteria changed during the project, say which version the results were measured against [AS-7.1.1].
- Make sure the data needed for the status report is gathered in a timely, accurate and precise way [AS-7.2.2].

### 9. Close the loop

- Track confirmation and regression results per vulnerability and update status, residual risk and the open list.
- Feed back to tool use: rules to tune, scope gaps, recurring false positives with the evidence for suppression, and whether the tool and vendor stay fit for purpose [AS-8.2.1, AS-8.2.3].
- Feed back to planning and design: which tests should have found the vulnerability earlier, and which tests are missing (practice note).
- Archive reports, evidence and test data in a secure location with defined retention (practice note).

## Output format

One markdown document per audience version. Keep the order. Mask secrets.

```markdown
# Security test report — <test object and version> (<audience version>)

## Summary
- Handling: <classification; distribution list; disclosure constraints>
- Sources: <n> manual test results, <n> tool runs (<categories>)
- Findings: <n> raw → <n> confirmed vulnerabilities (<n> critical, <n> high, <n> medium, <n> low); <n> false positives; <n> not exploitable in context; <n> unverified; <n> duplicates
- Decisions needed from management: <urgency decisions, risk acceptance>
- Limits: what was not tested and what the tools cannot show
- Status: AI-generated draft; needs review by the security test analyst

## 1. Handling and distribution
<report identifier, classification, versions per audience, storage, disclosure>

## 2. Sources and tool characterisation
| Source | Type and category | Version, rule date, configuration | Scope | Known limits |
|---|---|---|---|---|

## 3. Triage outcome
| Finding | Source | Disposition | Reason and evidence |
|---|---|---|---|
| F-1 | ... | confirmed / false positive / not exploitable in context / unverified / duplicate | ... |

## 4. Vulnerabilities
| ID | Title | Asset | Aspect | Findings | Extent | Initial | Adjusted | Final | Decision owner |
|---|---|---|---|---|---|---|---|---|---|
| V-1 | ... | ... | confidentiality | F-1, F-4 | ... | high | medium (A-2) | medium | ... |

### V-1 <title>
- Environment and preconditions / test data / procedure: ...
- Expected and actual result: ...
- Nature, extent and impact: ...
- Rating rationale (likelihood and impact adjustments): ...
- Remediation options and recommendation: hide / avoid / combine — urgency proposal
- Confirmation and regression tests: ...
- Status: open / mitigated / fixed and confirmed / risk accepted

## 5. Coverage, limitations and what was not tested
<coverage against the plan; items not tested and why; attack vectors the tools cannot show>

## 6. Evaluation against exit criteria
<met / not met per criterion; unresolved vulnerabilities and their impact>

## 7. Summary of activities, variances and approvals
<process followed, deviations from the plan, tools and configurations, approvals>

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: V-n. Blocking: no
- **Q-1** (confirms A-1): <question>. Affects: V-n. Blocking: yes / no
```

For the executive version, keep Summary, a short list of the vulnerabilities by business impact, decisions needed and the exit criteria evaluation; omit procedures, evidence and exploitation detail (practice note).

## Quality checks before you finish

- [ ] The report has a classification, a distribution list and a need-to-know version for each audience; no general channel receives full details.
- [ ] Every raw finding has a disposition with a reason; none was dropped silently.
- [ ] Every confirmed vulnerability can be repeated from its record: environment, preconditions, data, procedure, expected and actual results.
- [ ] Duplicates are grouped and the extent of each vulnerability is stated.
- [ ] Likelihood and impact adjustments are recorded with reason and the person who confirmed them; the final rating is traceable.
- [ ] Remediation options are compared, urgency is shown as a management decision, and every action has a confirmation test and regression tests.
- [ ] Tools are described by category, version, configuration and known limits; the report says what was not tested and that "no finding" does not mean "no vulnerability".
- [ ] Status and exit criteria are evaluated, with unresolved vulnerabilities and their impact.
- [ ] Evidence masks secrets, credentials and personal data.
- [ ] After the title line, the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Handling rules | CT-STE 8.1; CT-SEC 7.2.1, 7.2.2 | STE-8.1.1, AS-7.2.1, AS-7.2.2 |
| 2 Sources and tool characterisation | CT-STE 9.1, 9.2; CT-SEC 8.1, 8.2 | STE-9.1.1, STE-9.2.1, STE-9.2.2, AS-8.1.1, AS-8.2.1, AS-8.2.2, AS-8.2.3 |
| 3 Triage and false positives | CT-STE 8.2, 9.2 | STE-8.2.1, STE-9.2.1, STE-9.2.2 |
| 4 Demarcation | CT-STE 8.2 | STE-8.2.1 |
| 5 Risk rating | CT-STE 8.2; CT-SEC 7.2.2 | STE-8.2.1, AS-7.2.2 |
| 6 Remediation and urgency | CT-STE 8.2, 8.3 | STE-8.3.1 |
| 7 Finding records | CT-STE 8.1 | STE-8.1.1 |
| 8 Audience reports | CT-SEC 7.1, 7.2.2, 7.2.3 | AS-7.1.1, AS-7.2.2, AS-7.2.3 |
| 9 Close the loop | CT-STE 8.3, 9.1.6; CT-SEC 8.2 | STE-8.3.1, AS-8.2.1, AS-8.2.3 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **security-test-planning**: supplies the exit criteria, report audiences, rating scheme and confidentiality rules used here; update the plan with lessons from the report.
- **security-test-design**: use it to design the extra tests that demarcation, coverage gaps or confirmation testing call for.
- **defect-reporting**: use it for the non-security failures found on the way and for the defect tool workflow; keep security items in a restricted category.
- **test-monitoring-and-reporting**: use it for the progress and completion report of all testing; take the security summary from this skill.
- **static-analysis**: use it for general static and dynamic analysis findings that are not security related.

## References

Read a reference only when you reach the step named.

| File | Read when |
|---|---|
| references/tool-result-triage.md | Steps 2–3, for tool categories, what each can and cannot show, the triage procedure, dispositions and tool efficiency measures. |
| references/vulnerability-rating-and-remediation.md | Steps 4–6, for demarcation, rating and adjustment, the example matrix, hide and avoid options, urgency and confirmation testing. |
| references/vulnerability-records-and-audiences.md | Steps 7–8, for the finding record, the report structure, the audience matrix and the interim report check. |
