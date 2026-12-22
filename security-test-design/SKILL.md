---
name: security-test-design
description: Designs security tests for security mechanisms and the attack surface of a system, such as authentication, authorisation, identity and access management, input validation, encryption, obfuscation, hardening, firewalls and network zones, intrusion detection, malware scanning, and security training and social engineering. Chooses test types (black-box, grey-box, white-box, static, dynamic, penetration testing, vulnerability scanning) from risks and threat models, then derives traceable, safe test cases with expected secure behaviour. For authorised security testing of the requester's own systems only, with written authorisation and scope. Use when asked to "design security tests", "write security test cases", "how do we test authentication", "test our access control", "check TLS configuration", "privilege escalation tests", "test our firewall or IDS" or "abuse cases".
metadata:
  title: "Security Test Design"
  activity: "Security testing"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CT-STE v1.0.1; ISTQB CT-SEC (2016)"
  glossary: "ISTQB Glossary terminology"
  summary: "Designs authorised security tests for security mechanisms and attack surfaces: test types, safe test cases, expected secure behaviour."
---
# Security Test Design

Turn security risks, threat models and requirements into a set of security test cases that are traceable, safe to run and clear about the secure behaviour expected. The basic flow is: analyse the security test approach, analyse the security risks, threat models and requirements, then apply security test techniques to each mechanism and attack surface (CT-STE 2.2). A key principle is that a security test can be created from any identified risk, requirement, threat or piece of experience (CT-STE 2.2.1). Ordinary techniques for choosing input data can miss security issues, and the symptoms of a security defect differ from those of other defects, so apply them together with attacker-minded tests (practice note).

Citations in square brackets name the syllabus learning objective or section a statement is based on: STE-n.n.n are ISTQB CT-STE learning objectives, AS-n.n.n are ISTQB CT-SEC learning objectives, and "CT-STE 2.2" or "CT-SEC 5.3.2" name a section. Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- A user asks for security test cases, test ideas or abuse cases for a security mechanism or for the attack surface of an application, interface, component or network [STE-2.2.1].
- A user asks how to test authentication, authorisation, user and role management, encryption and data protection, input handling, hardening, a firewall, an intrusion detection tool, a malware scanner, data obfuscation or the effect of security training [STE-2.2.2, STE-2.2.3, STE-2.2.4, STE-2.2.5, AS-5.8.2].
- A choice is needed between black-box, grey-box and white-box tests and between static and dynamic security testing, including penetration tests and vulnerability scans [STE-2.1.1, STE-2.1.2].
- An existing set of security tests must be checked for missing mechanisms, missing threats or unsafe tests.
- Authorisation: this skill designs tests for systems the requester owns or has written permission to test. Without a written authorisation and scope, design stops at documents and the test cases are labelled "not authorised for execution". Never design tests aimed at a system outside that scope.

## When not to use

- The need is the scope, objectives, approach, environment or approvals for security testing → use **security-test-planning** first, then return here with its objectives and risks.
- The need is ordinary functional test design (equivalence partitions, boundary values, decision tables) → use **test-design**; use it for the input data of the security tests designed here.
- The need is time-boxed, experience-based probing of a system → use **exploratory-testing**.
- Tool output or test results must be evaluated, rated and reported → use **security-test-reporting**.
- Findings from static analysis of code in general (not only security) → use **static-analysis**.

## Inputs

Required: the **target** (a security mechanism, component, interface, system or network zone), the written authorisation and scope, and at least one test basis from: security requirements, risk assessment or threat model, security test plan or objectives, security policy or procedure, regulations or standards, earlier incidents [CT-STE 2.2]. Use the following when available; when something is missing, record an assumption and continue (practice note).

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Authorisation record: scope, techniques allowed, windows | Step 1 | Treat as missing: design only; mark tests "not authorised for execution" |
| Risk register or threat model, security test objectives | Steps 2, 8 | Derive a short risk list from the requirements and flag it as unvalidated |
| Architecture, interfaces, data flows, network zones | Steps 3–4 | State the architecture you assumed |
| Level of knowledge testers get: none, partial, full (code, configuration, rules) | Step 3 | Assume grey-box: a user account and some documentation |
| Roles, accounts and rights model | Step 5 | Assume three levels: minimal user, manager, administrator |
| Technology and component versions | Steps 4–5 | State the assumed stack; avoid version-specific tests |
| Environment: development, test or pre-production, production | Steps 1, 6 | Assume a non-production test environment only |
| Existing security tests and tool results | Step 8 | Design from scratch |

If you can execute tests (authorisation, a suitable environment and tool access are present), run only the non-destructive tests that are in scope, stop at the first confirmed weakness for each test and record the result; hand evaluation to security-test-reporting. If you can only design, deliver the test cases with expected secure results and mark every result "not executed" (practice note).

## Workflow

### 1. Confirm authorisation, scope and safety limits

- Check that the authorisation covers the target, the planned techniques (for example password guessing, scanning, social engineering) and the test window. If not, design only.
- Classify every test as destructive or non-destructive and as intrusive or not intrusive. A destructive test must not harm other test activities, other environments or the business [CT-STE 2.2.1, CT-STE 2.2].
- Choose the environment per test: development (first place to check conformance with security requirements), test or pre-production (as close to production as possible, with the production security measures), production (most critical; take care not to disable the system; limited to checking that newly discovered and known vulnerabilities are fixed) [STE-2.1.2]. Default to a non-production environment (practice note).

### 2. Analyse the approach, risks, threat models and requirements

- Take the security test objectives and risk levels from the plan. If there is none, collect them from these sources: regulations, standards and laws; a completed risk analysis; threat models; an ad-hoc grouping of risks; security requirements of functions and mechanisms; the products of the lifecycle; tester experience; earlier incidents or near misses; a reference test guide [CT-STE 2.2].
- Use earlier incidents to learn who attacked, how and why, and which defence failed [AS-6.1.3, AS-6.1.4]. Remember that tests valid when written may no longer cover the attack surface once published information about the organisation changes [AS-6.1.1].
- Treat each risk as functional (a control is missing, wrong or ineffective) or structural (lack of security by design, how rights are set up) [CT-STE 2.2.1].
- Make every security test have these attributes: traced to a requirement or regulation, prioritised by risk and threat model, defined for its intended executors (developers, functional testers, security testers), based on known defect profiles and vulnerabilities, automatable where possible, and classed as destructive or not and intrusive or not [CT-STE 2.2].

### 3. Choose the security test types for the context

- Choose by knowledge available: black-box (no internal knowledge, running system), grey-box (some knowledge, for example a user account, part of the architecture or network map), white-box (full access to architecture, source code, data flows, network design, password rules, firewall rules, authentication and log information). The choice depends on the objectives of the approach, code availability, depth wanted and whether external or internal threats are the focus [STE-2.1.1].
- Choose static security testing for work products: risk analysis, security requirements (look for gaps in user management, authentication, authorisation, confidentiality, integrity, accountability, session management, transport security, tier segregation, legal and standard compliance), architecture documents, source code and configuration [STE-2.1.2].
- Choose dynamic security testing to check that security functions work as specified and cannot be bypassed: black-box tests that submit inputs and compare results with expectations, and penetration tests that look for exploitable vulnerabilities. A dynamic scanning tool can run in a pipeline after a build and later as a vulnerability scanner in production [STE-2.1.2].
- A vulnerability scan finds known weaknesses over a broad area, especially in complex systems; a penetration test tries to exploit; a functional security test checks a stated requirement (practice note). Record the type chosen for each condition and why.

### 4. Map the attack surface and the security mechanisms

- List entry points and exposures: user interfaces and programming interfaces, accounts and roles, data stores and data flows, network zones, services and ports, components and libraries, configuration, and people and processes (practice note).
- Review the footprint as an attacker would. Passive gathering uses public information about people, systems, addresses and technology without touching the target; active gathering touches the target (host and port discovery, service identification). Check that what is public and exposed matches what the owner expects [AS-6.1.1, AS-6.1.2].
- For each mechanism list the security test conditions: authentication, authorisation, identity and access management, accountability and logging, input handling, encryption and data protection, obfuscation, hardening, firewalls and zones, intrusion detection, malware scanning, security training and awareness [STE-2.2.2, STE-2.2.3, STE-2.2.4, STE-2.2.5, AS-5.1.2, AS-5.2.2, AS-5.3.2, AS-5.4.2, AS-5.5.2, AS-5.6.2, AS-5.7.2, AS-5.8.2].
- Note the origin of each possible weakness: by design, by construction (code defects) or by configuration [AS-5.1.1, STE-2.2.4]. The origin selects the test type: review for design, static analysis and fuzzing for construction, configuration assessment for configuration.
- Output a matrix of mechanisms and entry points against threats.

### 5. Apply the techniques per mechanism

Design positive tests (the control works as specified) and negative tests (the control cannot be bypassed) for each condition. Also check for protections that are stricter than the risk justifies [AS-5.1.2]. Read the reference for each mechanism.

| Mechanism or surface | Design focus | Typical test types | Reference |
|---|---|---|---|
| Authentication, authorisation, accounting | credential policy, trivial or default credentials, lock-out, access to protected resources by direct address, horizontal and vertical privilege escalation, logging of actions | functional security tests, penetration tests, configuration review | references/identity-access-and-input-tests.md |
| Identity and access management | reconciliation and recertification of accounts and rights, leavers, role changes | process review, grey-box account tests | references/identity-access-and-input-tests.md |
| Input handling | every input channel with hostile and malformed values, injection, over-length data, path manipulation | black-box tests, fuzzing, static analysis | references/identity-access-and-input-tests.md |
| Encryption and data protection | design, construction, configuration and ageing weaknesses; data at rest and in transit | review, configuration assessment, fuzzing, black-box tests | references/data-protection-and-protective-technology-tests.md |
| Obfuscation and masking | recovery of plain data, reverse engineering | brute-force attempts, decompilation | references/data-protection-and-protective-technology-tests.md |
| Hardening, firewalls and zones | defaults, unneeded services and ports, outdated components, allowed and blocked flows | configuration audit, port scan, vulnerability scan, network fuzzing | references/data-protection-and-protective-technology-tests.md |
| Intrusion detection and malware scanning | detection rate, evasion, false results, behaviour of the tool on a representative platform | evasion tests, harmless test files, behaviour simulation | references/data-protection-and-protective-technology-tests.md |
| People and process | effect of training, social engineering, physical access | simulated attacks with approval | references/test-case-template-and-human-factors.md |

### 6. Specify the test cases

- Use the fields and safety classes in references/test-case-template-and-human-factors.md: trace to risk and requirement, mechanism, origin, test type, safety class, environment, preconditions, test data, steps or inputs, expected secure behaviour with its test oracle, evidence, stop condition and restore step.
- State the test oracle for every expected result: a security requirement, a policy or procedure, a standard or best practice, the threat model. If none exists, write the expectation as "assumed" with an assumption ID (practice note).
- Where the order of actions matters (account recovery, lock-out, provisioning), use a test procedure of ordered steps; for single conditions use stand-alone test cases. A policy or procedure statement can be turned into tests directly when it is testable: check its purpose and scope, then derive the steps (practice note).
- Use test-design techniques for the data of input tests: partitions and boundaries of length, type and format, plus hostile classes of value (practice note).
- Test data: synthetic test accounts per role; obfuscated or anonymised data if production-like data is needed; never real credentials or personal data in test cases; refer to secrets by name or secure store, not by value [AS-5.7.2].

### 7. Cover people and process when they are in scope

- Training is tested by observing behaviour: a pretext phone call that asks for a password, passwords left in view, weak passwords found by an audit, unauthorised physical entry; a coding flaw found in testing suggests a training gap [AS-5.8.2].
- Social engineering tests (in person, by telephone or through computers) need explicit approval from the sponsor, and in practice from human resources and legal advice (practice note). The defence is awareness at every level; derive awareness actions from the outcome [AS-6.2.1, AS-6.3.2].
- Results of tests on people depend on which department ordered them, and visible testers change behaviour, so record who requested and who was aware (practice note).

### 8. Prioritise, trace and measure coverage

- Prioritise by risk and threat model. Run non-destructive tests first; place destructive and intrusive tests last, in the isolated environment, after a restore point exists (practice note).
- Trace risk or requirement → test condition → test case in both directions. List risks and mechanisms without a test, with the reason (not authorised, out of scope, tool missing).
- State coverage as counts with numerator and denominator, for example mechanisms with at least one test, high risks with at least one test, requirements tested, abuse cases tested. Use the coverage measures in the plan when it defines them (practice note).
- A passed test shows that the attack vector tried was not exploitable with these tests; it does not show that the system has no vulnerability. Say so wherever coverage is claimed (practice note).

### 9. Review and hand over

- Review the designs with the security test analyst or system owner for safety, scope and realism, and check that each destructive test has an isolated environment and a restore step.
- Hand the executable tests to execution; hand results to security-test-reporting.
- If the test basis shows defects (missing security requirement, unclear policy), list them as test basis defects instead of inventing expected results.

## Output format

One markdown document per target.

```markdown
# Security test design — <target> (<test level>)

## Summary
- Authorisation: <reference, scope, window | missing — design only>
- Risks and threats addressed: <n>; test conditions: <n>; test cases: <n> (<n> non-destructive, <n> destructive, <n> intrusive)
- Test types used: <static review, black-box, grey-box, white-box, penetration, scan, ...>
- Coverage: <n>/<n> mechanisms, <n>/<n> high risks, <n>/<n> requirements
- Execution status: designed only | executed (<n> passed, <n> failed, <n> blocked)
- Status: AI-generated draft; needs review by a security test analyst before execution

## 1. Scope, authorisation and safety limits
<scope, environment per test, forbidden techniques, restore points, stop conditions>

## 2. Risks, threats and test conditions
| Condition | Mechanism or entry point | Risk or requirement | Origin | Test type |
|---|---|---|---|---|
| SC-1 | ... | R-1 / B-2 | design / construction / configuration | black-box dynamic |

## 3. Attack surface and mechanism map
<matrix of mechanisms against threats; footprint findings>

## 4. Test cases
### ST-1 <title that states the objective>
- Traces: SC-1 · R-1 · B-2 · priority <high / medium / low>
- Type and safety class: <dynamic black-box>; <non-destructive>; <not intrusive>
- Environment and preconditions: ...
- Test data: ...
- Steps or inputs: ...
- Expected secure behaviour: ... (test oracle: B-2)
- Evidence to capture: ...
- Stop condition and restore: ...
- Result: not executed

## 5. Coverage and traceability
| Measure | Covered / identified | Not covered (reason) |
|---|---|---|

Condition → test cases: SC-1: ST-1, ST-4

## 6. Test data, accounts and environment requirements
<synthetic accounts per role, data, tools, isolation>

## 7. Test basis defects found
- D-1 (B-n): <defect>. Effect on the design: <...>

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: ST-n. Blocking: no
- **Q-1** (confirms A-1): <question>. Affects: ST-n. Blocking: yes / no
```

## Quality checks before you finish

- [ ] Authorisation and scope are stated; no test targets anything outside them; every test has an environment.
- [ ] Every test is classified as destructive or not and intrusive or not, and each destructive test has an isolated environment, a stop condition and a restore step.
- [ ] Every test traces to a risk, threat or requirement, and every high risk has at least one test or a stated reason.
- [ ] Each security mechanism in scope has both positive and negative tests.
- [ ] The origin of each weakness (design, construction, configuration) matches the test type chosen.
- [ ] Every expected result is observable, names its test oracle and states the secure behaviour, such as rejection, denial, logging or no disclosure.
- [ ] Test data uses synthetic accounts and data; no real credential, secret or personal data appears.
- [ ] Tests of people and process have explicit approval recorded.
- [ ] Coverage is shown as numerator and denominator, with uncovered items listed, and it does not claim the absence of vulnerabilities.
- [ ] Execution status is honest: "not executed" where nothing was run.
- [ ] After the title line, the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Authorisation, safety, environment | CT-STE 2.1.2, 2.2, 2.2.1 | STE-2.1.2, STE-2.2.1 |
| 2 Approach, risks, threat models, requirements | CT-STE 2.2, 2.2.1; CT-SEC 6.1 | STE-2.2.1, AS-6.1.1, AS-6.1.3, AS-6.1.4 |
| 3 Test types for the context | CT-STE 2.1.1, 2.1.2 | STE-2.1.1, STE-2.1.2 |
| 4 Attack surface and mechanisms | CT-STE 2.1.2; CT-SEC 5.1, 6.1 | AS-5.1.1, AS-6.1.1, AS-6.1.2 |
| 5 Identity, access and input | CT-STE 2.2.2, 2.2.3; CT-SEC 5.2 | STE-2.2.2, STE-2.2.3, AS-5.2.1, AS-5.2.2 |
| 5 Encryption, obfuscation, data protection | CT-STE 2.2.4, 2.2.5; CT-SEC 5.3, 5.7 | STE-2.2.4, AS-5.3.1, AS-5.3.2, AS-5.7.1, AS-5.7.2 |
| 5 Hardening, firewalls, intrusion detection, malware scanning | CT-STE 2.2.5; CT-SEC 5.1, 5.4–5.6 | STE-2.2.5, AS-5.1.2, AS-5.4.2, AS-5.5.2, AS-5.6.2 |
| 6 Test cases, oracles, data | CT-STE 2.2; CT-SEC 5.7.2 | STE-2.2.1, AS-5.7.2 |
| 7 People and process | CT-SEC 5.8, 6.2, 6.3 | AS-5.8.1, AS-5.8.2, AS-6.2.1, AS-6.3.1, AS-6.3.2 |
| 8–9 Prioritisation, coverage, review | CT-STE 2.2 | STE-2.2.1 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **security-test-planning**: use it first to set objectives, scope, approach, environment and approvals; its risks and objectives are the input of Step 2.
- **test-design**: use it for the equivalence partitions, boundary values and combinations that feed input and policy tests.
- **exploratory-testing**: use it for time-boxed, experience-based probing of the attack surface with charters.
- **static-analysis**: use it for code review checklists and static analysis results beyond security.
- **security-test-reporting**: use it after execution to triage tool findings, rate vulnerabilities and report them to each audience.

## References

Read a reference only when you reach the step named.

| File | Read when |
|---|---|
| references/identity-access-and-input-tests.md | Step 5, for authentication, authorisation, accounting, identity and access management, and input handling tests. |
| references/data-protection-and-protective-technology-tests.md | Step 5, for encryption, obfuscation, hardening, firewall, intrusion detection and malware scanning tests. |
| references/test-case-template-and-human-factors.md | Steps 6–7, for the test case fields, safety classes, abuse case form, and tests of people, training and social engineering. |
