# Security risk assessment for test planning

Read this during Steps 2–3 of the workflow. Sources: ISTQB CT-SEC (2016) sections 1.1–1.3 and 2.6.1; ISTQB CT-STE v1.0.1 sections 1.1–1.4 and 5.3. Statements marked "(practice note)" are additions beyond the syllabi. Only plan work against systems the requester owns or is authorised to test.

## 1. Asset register — AS-1.1.2, STE-1.1.1

Ask these questions for every candidate asset: which assets are valuable, how valuable, where are they, how are they reached, how are they protected. Assets can be information, software, hardware, physical items, people, functions, processes and reputation. Part of the same information may exist on paper.

| Field | What to record |
|---|---|
| ID, name, type | A-n; information, software, hardware, physical, people, function, process, reputation |
| Owner | person or role responsible (practice note) |
| Value | revenue it enables; worth to a competitor; effort to recreate; fines or penalties for losing it or being unable to produce it |
| Location | servers, workstations, mobile devices, cloud storage, removable media, paper |
| Access paths | local network, wireless, remote access, cloud drive, email, physical hand-over |
| Protection today | encryption (type, strength, who holds keys), authentication, authorisation levels, physical safeguards |
| Confidentiality / integrity / availability level | high, medium or low (see section 2) |

## 2. Classification by the three pillars — STE-1.1.1, STE-1.1.2

| Pillar | Loss means | Typical high-level asset |
|---|---|---|
| Confidentiality | disclosure to an unauthorised party or system | personal records, business plans |
| Integrity | unauthorised change or deletion | financial data, trusted public information |
| Availability | information not usable when needed | services the business cannot run without |

- A higher level calls for stronger safeguards (security functions, personnel security, physical security) and for more security testing. An asset of low sensitivity may need little or no security testing.
- Classify each pillar separately; one asset can be high for confidentiality and low for availability.
- A risk assessment is a snapshot taken with limited information. Record the date and the sources and schedule a reassessment [AS-1.1.1].

## 3. Preparing and conducting the assessment — AS-1.1.3

Preparation tasks: purpose, scope, assumptions and constraints, information sources, risk model and analysis approach.

Conduct tasks:
1. Identify the threat sources that apply to the organisation.
2. Identify the threat events those sources could produce.
3. Identify the vulnerabilities that could be exploited through those events, and the predisposing conditions that affect success.
4. Estimate the likelihood that a source starts an event and that the event succeeds.
5. Estimate the adverse impact on operations, assets, individuals and other organisations.
6. Communicate the result and share it with other risk management work.

Reduce the chance of missing risks: use an established method as a checklist, ask several people with different knowledge, and read their level of detail critically. Include the viewpoint of customers and users, the public and regulators.

## 4. Risk factors in plain terms — CT-SEC 1.3.2

| Factor | Meaning |
|---|---|
| Threat source | an intent and method aimed at exploiting a weakness, or a situation that exploits it by accident: hostile attack, human error, structural failure, disaster |
| Threat event | what the source does or causes (for example a service taken offline) |
| Vulnerability | a weakness in a system, procedure, control or implementation; may also sit in governance, suppliers or processes |
| Predisposing condition | a circumstance that raises or lowers the chance of success |
| Impact | harm from disclosure, modification, destruction or loss of availability, to the organisation and to outsiders |
| Likelihood | chance that the event starts and that it causes harm; for deliberate attacks consider intent, capability and targeting; set a time frame |

Several sources can cause the same event, so describe the event, not only the source.

## 5. Rating scales and matrix — CT-SEC 1.3.2

- Risk exposure is the potential impact multiplied by the likelihood. Use business impact when available; if the business is unknown, technical impact is the next best choice.
- Use numeric scores or low/medium/high estimates; define each level with criteria that can be checked. Example for personal data (practice note): likelihood is low when data is encrypted and not kept on local devices, high when its location or encryption cannot be assured; impact is low for a handful of people and high for a very large group.
- Example matrix (adapt to the organisation's own scheme):

| Impact \ Likelihood | Low | Medium | High |
|---|---|---|---|
| High | Medium | High | Critical |
| Medium | Medium | Medium | High |
| Low | Low | Low | Medium |

- Flag risks that are ongoing; a continuing risk raises the chance that a loss occurs. Severity decides how urgently a response is needed and how much test rigour is spent.

## 6. Threat and attack scenario worksheet — STE-5.3.1, STE-1.3.2

| Column | Content |
|---|---|
| Risk ID, asset | R-n, A-n |
| Threat source and motivation | internal or external; for example revenge, financial gain, curiosity, activism (practice note) |
| Attack sequence | information gathering, gaining access, keeping access, covering tracks |
| Entry point | interface, account, component, process or person used |
| Existing control | what should stop, detect or limit it |
| Weakness suspected | by design, by construction or by configuration (practice note) |
| Zero trust check | identity rights beyond need; unencrypted data exposure; cross-segment traffic; unmanaged devices; size of the blast radius |
| Test idea | one line; to be designed in security-test-design |

- A systematic threat classification can structure the worksheet, for example spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege (practice note).
- Zero trust means: no one is trusted by default, even inside the network; every request is verified; access follows least privilege; networks are split into small zones [STE-1.3.1].
- Open-source and third-party components: published vulnerabilities affect every user of that version, so list components and versions as assets [STE-1.4.1].

## 7. Policies and audits as inputs — AS-1.2.2, AS-1.3.1, STE-1.2.1

- A security policy should itself rest on a risk assessment. Read it for the controls it promises, because each promise is a possible test objective.
- Check each policy statement for testability: purpose, scope, whether a test can show compliance. Some statements (for example complete audit logging) need a sample set of triggered events and checks of what was logged.
- Audit findings that are now marked as fixed still need confirmation testing; do not assume the fix works.
- Policies are one source among several: attackers do not follow policies.
