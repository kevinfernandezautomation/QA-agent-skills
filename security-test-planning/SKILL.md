---
name: security-test-planning
description: Plans security testing for an application, system or release, starting from a security risk assessment. Identifies and classifies assets, threats and risks, sets security test objectives and scope, selects the approach across the lifecycle and test levels, and specifies the isolated test environment, authorisations, roles, schedule, tools, metrics, exit criteria and stakeholder communication. Intended for authorised security testing of systems the requester owns or has written permission to test, within a defined scope. Use when asked to "write a security test plan", "plan a penetration test", "what should we security test", "security test strategy", "security test objectives", "threat model for testing", "scope a security assessment", "security test environment", or to review a security test plan for gaps and likely causes of failure.
metadata:
  title: "Security Test Planning"
  activity: "Security testing"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CT-SEC (2016); ISTQB CT-STE v1.0.1"
  glossary: "ISTQB Glossary terminology"
  summary: "Plans authorised security testing: assets, threats and risks, objectives, approach across the lifecycle, environment and stakeholders."
---
# Security Test Planning

Turn a security risk assessment into a security test plan that can be reviewed, authorised and carried out. The plan states which assets and risks the testing addresses, what the security test objectives and scope are, how the testing is spread over the lifecycle and the test levels, which environment, people, tools and approvals are needed, and how results are measured and communicated. Security testing cannot guarantee that a system is free of vulnerabilities; it evaluates how effective the security controls are and looks for weaknesses (CT-STE 1.1.2), and the plan must say so.

Citations in square brackets name the syllabus learning objective or section a statement is based on: AS-n.n.n are ISTQB CT-SEC learning objectives, STE-n.n.n are ISTQB CT-STE learning objectives, and "CT-SEC 3.2.2" or "CT-STE 3.1.2" name a section. Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- A user asks for a security test plan, security test strategy or approach, security test objectives, or the scope of a security assessment or penetration test.
- A user asks what to security test in a new system, change, release or integration, or how to fit security testing into a sequential, iterative, DevOps, commercial off-the-shelf or open-source based project [AS-4.1.2, STE-6.1.2].
- An existing security test plan, security testing policy or approach must be reviewed for strengths, weaknesses and likely causes of failure [AS-3.2.1, AS-2.6.2].
- The task needs asset identification, a threat and risk view, or an attack scenario analysis as the basis for deciding what to test [AS-1.1.2, AS-1.1.3, STE-5.3.1].
- Authorisation: this skill supports security testing of systems the requester owns or has written permission to test. Plan nothing that touches a live target without a named authorising entity, a written scope and dates. If these do not exist, finish the plan, mark all execution as blocked and record the missing authorisation as a blocking open question [AS-3.4.2].

## When not to use

- The need is to decide priorities across all product risks of a release, not only security → use **risk-based-testing**, and bring its risk levels here.
- The need is a master test plan for the whole project → use **test-planning**; this skill produces the security part that plugs into it.
- The need is concrete security test cases for a mechanism or attack surface → use **security-test-design**.
- Security test or tool results exist and must be evaluated, rated and reported → use **security-test-reporting**.
- The target is a system the requester neither owns nor is authorised to test: do not plan testing of it. Offer a review of documents or a defensive checklist instead.

## Inputs

Required: a description of the **test object** (application, system, product or release) and the context it runs in. The inputs below sharpen the plan; when one is missing, record an assumption and continue (practice note).

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Written authorisation, scope statement, dates, authorising entity | Steps 1, 7 | Treat as missing; plan only and mark every execution task "blocked until authorised" |
| Security risk assessment, threat model, audit findings, earlier security test results | Steps 2–3 | Build a lightweight assessment in Step 3 and flag it as not validated by the business |
| Security policy and security testing policy or strategy | Steps 4–5 | Assume objectives must be consistent with a confidentiality, integrity and availability based policy; ask for the real one |
| Security requirements, architecture, design, data flows | Steps 4–5 | State the architecture you assumed |
| Technology, hosting, origin of components (own, third party, off-the-shelf, open source) | Steps 3, 5, 6 | Assume a mix of own and third-party components |
| Lifecycle model, release cadence, delivery pipeline | Step 5 | Assume iterative delivery |
| Applicable regulations and standards | Steps 1, 3 | None known; ask which sector rules apply |
| Team skills, tool inventory, budget, deadlines | Step 7 | Assume a small team with limited security skills and no dedicated tools |
| Available environments | Step 6 | Assume no dedicated security test environment |

Never stall on missing information (practice note). Record each gap as an assumption (A-n) with its impact and continue. Raise an open question (Q-n) only when the answer could change an objective, the scope, the approach or the authorisation, and name the assumption it would confirm.

You can usually only write documents. If you can also read the code base or configuration, use that to confirm technology and components, but do not scan or test any target while planning (practice note). Mark every statement you could not verify as an assumption.

## Workflow

### 1. Fix the test object, context and authorisation status

- Name the test object, its version and its lifecycle phase, and the lifecycle model: sequential, iterative or incremental, DevOps, commercial off-the-shelf, open source [AS-4.1.1, AS-4.1.2].
- Record constraints and assumptions about time, people, access to environments and earlier security testing [CT-SEC 2.6.1].
- Record the authorisation status: authorising entity, ownership and authority attested, dates, originating addresses and accounts, backup and restore verified, risks acknowledged, hold-harmless statement [CT-SEC 3.4.2, AS-3.4.2]. Reasons it is needed: unauthorised access is unlawful in most countries, tests can trigger intrusion alerts that make a tester look like a malicious insider, and tests can cause outages.
- Capture the organisational context: structure, outsourced parts and partners (also potential targets, including the supply chain), sector regulations and their effect on the security policy [STE-5.1.1, STE-5.2.1]. Note people and process aspects (social engineering, emergency response, backup and restore) that may belong in scope.

### 2. Identify and classify the assets

- List what has value: information, software, hardware, physical assets, people, functions, processes, reputation [CT-STE 1.1]. Include non-digital forms of the same information [AS-1.1.2].
- For each asset record its value (revenue it enables, worth to a competitor, effort to recreate, fines for loss or inability to produce it), where it is located, how it is accessed and how it is secured (encryption, authentication, authorisation) [AS-1.1.2].
- Classify each asset on the three pillars of information security (confidentiality, integrity, availability) as high, medium or low. The higher the level, the stronger the protection and the more security testing it needs; for assets of low sensitivity security testing may not be necessary [STE-1.1.1, STE-1.1.2].
- Output an asset register (see the template in the references).

### 3. Assess threats and risks

- Use an established risk assessment method as a checklist and collect input from several people, because a risk assessment is a snapshot based on limited information and can miss risks. Plan regular reassessment [AS-1.1.1, AS-1.1.3].
- Prepare: purpose, scope, assumptions and constraints, information sources, risk model. Conduct: threat sources and threat events, vulnerabilities and predisposing conditions, likelihood, impact [AS-1.1.3]. Include the views of customers and users, the public and regulators as external stakeholders [AS-1.1.3].
- Rate each risk from likelihood and impact (risk exposure), using business impact when known and technical impact otherwise; use a risk matrix to get a severity [CT-SEC 1.3.2].
- Add the zero trust view: assume the network is already compromised and examine identity, data, devices, network segmentation and the blast radius of a breach [STE-1.3.1, STE-1.3.2].
- Build attack scenarios: source and motivation of the attacker, then the usual sequence of information gathering, gaining access, keeping access and covering tracks [STE-5.3.1].
- Use policies, procedures and audit findings as inputs. An audit points out deficiencies and areas worth testing; security testing proves or disproves that controls work [AS-1.2.1, AS-1.2.2, STE-1.2.1]. For third-party and open-source components identify known vulnerabilities and review the code where possible [STE-1.4.1].
- Output a risk register with IDs (R-n). Read references/security-risk-assessment.md.

### 4. Define the security test objectives and scope

- Align objectives with the organisation's security policy and security testing policy; otherwise unauthorised tests get run or the tests miss their purpose [AS-2.4.1].
- Write one or more objectives per security feature, based on the functionality, the technology (web, mobile, cloud, local network) and known vulnerabilities, generic and specific [AS-2.4.2]. Each objective names the asset, the protective measure and the risk it relates to [AS-2.5.1]. Example form: "Verify that password authentication enforces the required password strength" (risk R-3).
- Set the scope in and out, and check it against resources, risks and time. A scope that is too small gives no confidence; one that is too large exhausts resources before the testing finishes [CT-SEC 2.5, CT-SEC 3.2.2].
- Give the highest rigour and coverage to the areas of greatest risk exposure; the greater the need for integrity of an asset, the greater the coverage of its objectives [CT-SEC 1.1.1, AS-2.5.1].
- Where a security policy or procedure is itself a test basis, check first that it is testable, then plan tests directly against it. Such tests act like a small audit, but policies must not be the only basis [CT-SEC 3.3.2].
- Keep the terms apart in the plan: security testing checks that security features work as designed and fit the environment; information assurance is the wider discipline; an audit has a larger scope than testing [AS-2.4.3, AS-1.3.1, STE-1.2.1].

### 5. Choose the approach across the lifecycle and the test levels

- Weigh the factors that shape the approach: origin of the system, earlier security testing, security policies, existing risk assessments, technical environment, team skills, common security risks, team structures, tool experience, constraints and assumptions [AS-2.6.1].
- Fit the approach to the lifecycle model and place security activities in each phase or iteration. Read references/lifecycle-levels-and-environment.md for sequential, iterative, DevOps, off-the-shelf and open-source projects [AS-4.1.2, STE-6.1.1, STE-6.1.2].
- Review requirements and design from the security perspective early, to find deficiencies before code exists [AS-4.2.1, AS-4.3.1].
- For each test level state the test basis, test objects, the security objective and the coverage measure: component, component integration, system and acceptance [AS-4.4.1, AS-4.4.4, AS-4.5.1, AS-4.5.2, STE-3.2.1, STE-3.2.2, STE-3.2.3].
- Plan security regression and confirmation testing for changes, patches and maintenance, with end-to-end security scenarios that are re-run on every change [AS-4.6.1, STE-6.2.1].
- Where no source code is available (off-the-shelf products) structural testing is impossible [CT-SEC 3.1.2]; plan black-box tests and ask the vendor for evidence of its own security testing (practice note).
- Decide who does what in a security test process: planning, analysis, design, implementation, execution, monitoring and completion [AS-3.1.1, STE-3.1.1].
- Detailed choice of test types and techniques belongs to security-test-design; here only decide the mix of static and dynamic work, tools and skills (practice note).

### 6. Specify the security test environment

- Specify an environment that is isolated at the right level, representative of the target (exact versions and configuration, access rights, data), equipped with the tools needed to plan, run and report tests, and restorable after corruption or repeated tests [AS-3.4.1, STE-3.1.2].
- Decide where isolation is mandatory: destructive tests, untrusted or unknown code, and anything that could contaminate other systems or divulge data [CT-STE 3.1.2].
- Keep development, test and production separated and keep production data out of test; use engineered data or obfuscated production data [CT-SEC 3.4.1, CT-STE 3.1.2].
- List the tools to install: test management, security test and automation tools, chosen to find as many vulnerabilities as possible with few false-positive and false-negative results [CT-STE 3.1.2].
- Default (practice note): no security testing in production. If it is proposed, it needs separate explicit authorisation, a non-destructive scope and a stop condition.

### 7. Plan people, schedule, tools and approvals

- Answer the plan questions on scope, who performs the tests (own people or outsourced; which tests belong to the vendor and which to the customer; training on tools), the schedule (what must be built and tested first, such as logins and access rights; when security features become available), task durations (design, execution, evaluation and reporting, security regression, environment set-up) and the environment [CT-SEC 3.2.2].
- Name the roles: a security test analyst is responsible for planning, analysis, monitoring and completion; a security test engineer designs, implements and executes tests [STE-3.1.1].
- List approvals: who authorises and approves the tests, when, and whether budget is sufficient [CT-SEC 3.2.2, AS-3.4.2]. Attach the authorisation record (see the reference).
- Estimate effort with the team's usual method; hand off to test-estimation if a detailed estimate is needed (practice note).

### 8. Define metrics, criteria, stakeholders and reporting

- Choose coverage and effectiveness measures per test level, for example the percentage of security requirements, abuse cases, critical functions, integrated interfaces or secure configuration items tested, the number of findings, and the false-positive and false-negative results of tools [CT-STE 3.2.1, CT-STE 3.2.2, CT-STE 3.2.3].
- Define entry and exit criteria and security acceptance criteria, including global ones such as authentication, user rights, encryption levels and audit trails [CT-STE 3.2.3, AS-4.5.2].
- Define improvement indicators: coverage of risks, policies and requirements by tests, and how effective earlier testing was based on when and where vulnerabilities were found, before and after release [AS-2.7.1].
- Identify stakeholders and the benefit each sees: executives (business protection), senior management (due diligence), business customers (fraud protection), compliance, regulatory and privacy officers [AS-2.6.3].
- Plan confidentiality: who may see results, a restricted category in the defect or test management tool, and secure archiving [CT-SEC 3.5]; plan separate report versions per audience (practice note). State how results will be analysed for nature, extent, impact and remediation, and reported (use security-test-reporting) [AS-3.5.1, STE-6.2.2].
- Plan maintenance of the process: new threats and tools require updated tests and a plan that is easy to change [AS-3.6.1].

### 9. Review the plan and its risks

- Review the plan like any deliverable: a technical review is often most suitable, but walkthroughs and inspections also work. Include people from the affected areas, even non-security experts such as business managers, IT auditors and security administrators; keep feedback constructive [CT-SEC 3.2.2, AS-3.2.1].
- Check that every risk has an objective, every objective has an approach, a level and a measure, and that authorisation, environment and people are in place.
- Check the approach against the usual causes of failure: missing leadership or resources, lack of skills, tools, understanding of the risks or the system, technical information, or alignment with policy [AS-2.6.2]. Write the mitigations into the plan. Read references/authorisation-plan-elements-and-review.md.
- State strengths and weaknesses of the plan in the review feedback [AS-3.2.1].

## Output format

One markdown document per test object, in this order. Keep every section and write "None" where a section is empty.

```markdown
# Security test plan — <test object and version>

## Summary
- Test object, lifecycle model, test levels in scope: <...>
- Assets: <n> (<n> high, <n> medium, <n> low); risks: <n> (<n> critical or high)
- Security test objectives: <n>, each traced to risks R-n
- Authorisation: <granted: reference and dates | pending | missing> — execution blocked until granted
- Environment: <isolated | shared | not yet defined>
- Main plan risks and decisions needed: <...>
- Status: AI-generated draft; needs review by the security test analyst and the system owner

## 1. Context, authorisation and scope
<lifecycle model, constraints, regulations, authorisation record, in scope, out of scope>

## 2. Assets
| Asset | Type | Value | Location and access | Confidentiality | Integrity | Availability |
|---|---|---|---|---|---|---|
| A-1 | ... | ... | ... | high | medium | low |

## 3. Threats and risks
| Risk | Asset | Threat source and event | Vulnerability or weakness | Likelihood | Impact | Severity |
|---|---|---|---|---|---|---|
| R-1 | A-1 | ... | ... | medium | high | high |

## 4. Security test objectives
| Objective | Asset | Risk | Protective measure | Priority | Level |
|---|---|---|---|---|---|
| O-1 Verify that ... | A-1 | R-1 | ... | high | system |

## 5. Approach and test levels
<approach per lifecycle phase or iteration; table of level, test basis, objective, coverage measure; regression approach>

## 6. Environment
<characteristics, isolation, data, tools, restore>

## 7. Organisation, schedule, tools and approvals
<roles, tasks and durations, dependencies, approvals>

## 8. Metrics, criteria, stakeholders and reporting
<measures, entry and exit criteria, stakeholder table, report versions, confidentiality rules>

## 9. Plan review
- Strengths: <...>
- Weaknesses and mitigations of likely failure causes: <...>

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: O-n, section n. Blocking: no
- **Q-1** (confirms A-1): <question>. Affects: <...>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] Authorisation status is stated, and no task touches a live target without it.
- [ ] Every asset has a confidentiality, integrity and availability level, and every risk traces to an asset.
- [ ] Every security test objective traces to an asset, a protective measure and a risk, and every high risk has at least one objective.
- [ ] The scope lists what is in and out, and the reason for each exclusion.
- [ ] The approach names the lifecycle model and gives the security activities for each phase or iteration.
- [ ] Each test level has a test basis, an objective and a coverage measure.
- [ ] The environment is isolated where destructive or untrusted tests run, and no production data is used in test.
- [ ] Roles, approvals, schedule dependencies and tools are named.
- [ ] Exit criteria, metrics and report audiences are defined, with confidentiality rules.
- [ ] Likely causes of failure were checked and mitigated, and the limits of security testing are stated.
- [ ] Facts you could not verify are marked as assumptions; the output contains no real credentials or personal data.
- [ ] After the title line, the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Test object, context, authorisation | CT-SEC 2.6.1, 3.4.2, 4.1.1; CT-STE 5.1, 5.2 | AS-3.4.2, AS-4.1.1, STE-5.1.1, STE-5.2.1 |
| 2 Assets | CT-SEC 1.1.2; CT-STE 1.1 | AS-1.1.2, STE-1.1.1, STE-1.1.2 |
| 3 Threats and risks | CT-SEC 1.1.1, 1.1.3, 1.2, 1.3; CT-STE 1.2, 1.3, 1.4, 5.3 | AS-1.1.1, AS-1.1.3, AS-1.2.2, AS-1.3.1, STE-1.2.1, STE-1.3.1, STE-1.3.2, STE-1.4.1, STE-5.3.1 |
| 4 Objectives and scope | CT-SEC 2.4, 2.5, 3.3.2 | AS-2.4.1, AS-2.4.2, AS-2.4.3, AS-2.5.1 |
| 5 Approach and test levels | CT-SEC 2.6.1, 3.1, 4.1–4.6; CT-STE 3.2, 6.1, 6.2 | AS-2.6.1, AS-3.1.1, AS-4.1.2, AS-4.2.1, AS-4.3.1, AS-4.4.1, AS-4.4.4, AS-4.5.1, AS-4.5.2, AS-4.6.1, STE-3.2.1, STE-3.2.2, STE-3.2.3, STE-6.1.1, STE-6.1.2, STE-6.2.1 |
| 6 Environment | CT-SEC 3.4.1; CT-STE 3.1.2 | AS-3.4.1, STE-3.1.2 |
| 7 People, schedule, approvals | CT-SEC 3.2.2, 3.4.2; CT-STE 3.1.1 | AS-3.1.1, AS-3.4.2, STE-3.1.1 |
| 8 Metrics, stakeholders, reporting | CT-SEC 2.6.3, 2.7, 3.5, 3.6; CT-STE 3.2 | AS-2.6.3, AS-2.7.1, AS-3.5.1, AS-3.6.1, STE-6.2.2 |
| 9 Plan review | CT-SEC 2.6.2, 3.2.2 | AS-2.6.2, AS-3.2.1 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **risk-based-testing**: use it for product risks beyond security and for release-wide prioritisation; its risk levels feed Steps 3–4.
- **test-planning**: the master test plan this security test plan belongs to; hand over scope, schedule and exit criteria.
- **security-test-design**: next step; turns the objectives and risks into test cases for security mechanisms and the attack surface.
- **security-test-reporting**: use it once results exist, to triage, rate and report vulnerabilities for each audience.
- **regression-testing**: use it to select security regression and confirmation tests after a change.

## References

Read a reference only when you reach the step named.

| File | Read when |
|---|---|
| references/security-risk-assessment.md | Steps 2–3: asset register, classification, risk factors, rating scales, threat and attack scenario worksheet. |
| references/lifecycle-levels-and-environment.md | Steps 5–6: security activities per lifecycle model, test level table, environment checklist. |
| references/authorisation-plan-elements-and-review.md | Steps 7–9: authorisation record, plan questions, roles, metrics, stakeholder benefits, plan review checklist. |
