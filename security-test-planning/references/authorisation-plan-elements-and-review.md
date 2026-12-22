# Authorisation, plan elements and plan review

Read this during Steps 7–9 of the workflow. Sources: ISTQB CT-SEC (2016) sections 2.6, 2.7, 3.2, 3.4.2, 3.5 and 3.6; ISTQB CT-STE v1.0.1 section 3.1.1. Statements marked "(practice note)" are additions beyond the syllabi.

## 1. Authorisation record — AS-3.4.2, CT-SEC 3.4.2

Security tests normally involve actions that would be unlawful without permission, may set off intrusion alerts so the tester looks like a malicious insider, and may cause outages. Obtain a waiver from the system or data owner and approval from your own management before any test. Penetration testing needs this most.

Fields of the authorisation record:
- name of the authorising entity;
- names of the testing people or organisation;
- statement of work;
- dates of authorisation (from, to);
- other details: originating addresses, user accounts, systems and addresses in scope (practice note);
- attestations from the customer: owns the system; has authority to authorise testing; has backed up systems and data; has verified restore from backup; understands the risks;
- hold-harmless clause for the testing party;
- signature of a customer representative entitled to sign.

Additions (practice note): out-of-scope systems named explicitly; permitted techniques and forbidden ones (for example denial of service, social engineering); testing windows; emergency stop contact on both sides; how findings are handled and by whom.

## 2. Plan questions — CT-SEC 3.2.2

| Plan element | Questions to answer |
|---|---|
| Scope | what is in and out; what is achievable given resources, risks and time |
| Who tests | do we have the skills; is outsourcing acceptable; in vendor-supplied software which tests are the vendor's and which the customer's; is tool training needed |
| Schedule | which security items must be implemented and tested first (access rights, logins); when are security features available; how long will testing take for the planned scope |
| Tasks and durations | design; evaluation and reporting; execution; security regression; setting up the environment |
| Environment | extent (platform, technology, size, location); new or existing; which tools to install |
| Authorisation | who authorises and approves; when; is budget sufficient |

Testing should check two things: that the designed defences are in place and work, and that no vulnerabilities were introduced during development [CT-SEC 3.2.1]. Start by assessing the development practices: weak practices call for additional security tests.

## 3. Roles and activities — STE-3.1.1, AS-3.1.1

| Activity | Typical tasks in the security context | Role |
|---|---|---|
| Planning | take security requirements into account; define objectives and scope; identify resources; estimates and schedules; metrics, entry and exit criteria | security test analyst; the engineer contributes workload and resource estimates |
| Analysis | review the test basis (risk assessments, security requirements, security architecture, policies); define security test conditions from objectives, risks, standards and known vulnerabilities, defences and scope | security test analyst |
| Design | high-level test cases and suites; prioritise; test data for vulnerability assessment or penetration testing; design the environment; traceability | engineer designs and prioritises; analyst reviews |
| Implementation | organise tests into procedures or scripts; set up the environment | engineer |
| Execution | functional security tests; penetration tests; determine specific vulnerabilities; report interim results | engineer; vulnerabilities communicated as soon as possible |
| Monitoring and control | track progress and results; corrective action | analyst |
| Completion | confirm all planned tests ran; analyse results for residual risk and development improvement; final report to management and authorised stakeholders; archive results and test data securely | analyst |

Where exploratory security testing is used, design, implementation and execution happen together, driven by the results of earlier tests.

## 4. Metrics, indicators and criteria — AS-2.7.1, CT-STE 3.2

- Coverage measures by level are listed in references/lifecycle-levels-and-environment.md.
- Improvement indicators (AS-2.7.1): coverage of security risks, security policies and practices, and security requirements by tests; effectiveness of earlier security testing judged by when and where vulnerabilities were found, before and after release. Evaluate practices over the short and long term, covering process, organisation, people, tools, systems and techniques.
- Exit criteria examples (practice note): all high risks covered by executed tests; no open critical vulnerability without an accepted risk decision; confirmation tests passed for every fix; coverage targets reached or gaps explained.
- Entry criteria examples (practice note): authorisation granted; environment verified; test accounts and data ready; baseline snapshot available.

## 5. Stakeholders and benefits — AS-2.6.3

| Stakeholder | Benefit they see |
|---|---|
| Executive management | protection of the business |
| Senior management | demonstrated due diligence |
| Business customers | protection from fraud |
| Compliance officers | assurance of meeting legal obligations |
| Regulatory officers | security regulations followed |
| Privacy officers | private data kept secure; due diligence shown |

Security testing also gives assurance to clients and supports a defence if a breach leads to legal action [CT-SEC 2.2]. A business case for the testing should state the risks of security lapses and the benefits per stakeholder.

## 6. Confidentiality of plan and results — CT-SEC 3.5, AS-3.5.1

- Give security incident reports a special category and restrict viewing when an outside organisation tests, when vulnerabilities stay unresolved, or when insiders could abuse them. An IT auditor may decide on the restriction.
- Minimum content of a vulnerability report: observer, environment, steps to repeat, nature, extent, potential impact, suggested remediation. The analysis and the report formats are the subject of security-test-reporting.

## 7. Plan review checklist — AS-3.2.1, CT-SEC 3.2.2

- Participants include technical reviewers and people from the affected business and audit areas.
- Use a standard checklist; keep comments about the plan, not the author.
- Questions:
    1. Does each risk map to an objective and each objective to a test approach?
    2. Are scope exclusions justified?
    3. Is authorisation complete and current?
    4. Is the environment isolated enough for the planned tests?
    5. Are skills, tools and time realistic?
    6. Are exit criteria measurable and are reports planned per audience?
    7. Is there a trigger and a method for updating the plan when threats or tools change [AS-3.6.1]?

## 8. Typical causes of a failed approach — AS-2.6.2

Missing a vulnerability does not by itself mean the approach failed; too many exist. Look for these causes (use as a root cause checklist):
- no executive leadership or provision of funding, time or resources;
- weak implementation, such as missing skills;
- little understanding or support in the organisation or among stakeholders;
- poor understanding of security risks, of the purpose of the system, or lack of technical information that leads to wrong assumptions;
- approach not aligned with the security policy, security testing policy or strategy;
- ineffective tools.

For each cause that applies, write a mitigation or an accepted risk in the plan.
