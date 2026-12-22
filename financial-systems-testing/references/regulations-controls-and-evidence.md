# Regulations, controls and evidence

Read at Steps 2 and 4 of the workflow. Citations: [FT-2.1] compliance testing, [FT-2.2.1] regulations and standards, [FT-2.2.2] consequences of non-compliance, [FT-2.4.1] auditability, [FT-2.4.2] continuous automated compliance validation, [FT-6.3] automation in regulated environments. Statements marked "(practice note)" go beyond the syllabus. This is testing guidance, not legal advice: the compliance owner decides what a regulation requires.

## 1. Why compliance drives the test scope

One objective of finance testing is regulatory compliance: checking that the software meets the legal standards that apply, to lower the risk of legal liability and financial penalties [FT-1.1.1]. Regulators also expect proof of testing and the ability to reproduce the path of a transaction during investigations [FT-6.3]. For these reasons compliance tests are planned from the regulations and controls first, and from the features second.

## 2. Regulation categories and their testing relevance (practice note)

The syllabus asks for the testing relevance of key financial regulations and standards [FT-2.2.1]. Which ones apply depends on jurisdiction, institution type and product, so confirm with the compliance owner. Name a regulation only when it is given or confirmed; otherwise record the category.

| Category | Examples of what it constrains | Typical test relevance |
|---|---|---|
| Payment and card data security standards (for example the card industry data security standard) | Storage, processing and transmission of card data; access control; logging | Card data never stored or logged in clear where forbidden; masking in screens and logs; access rights; secure transmission |
| Anti-money-laundering and counter-terrorist-financing controls (AML/CFT) | Customer identification, monitoring of transactions, reporting of suspicious activity, sanctions screening | Rules fire at the right thresholds; alerts are raised and recorded; blocked parties cannot transact; reports contain the required data |
| Data protection and privacy rules | Collection, use, storage, sharing and deletion of personal and financial data | Consent, purpose limitation, retention and deletion, access by role, masking in non-production |
| Consumer and customer protection rules | Disclosures, fees, cooling-off periods, complaint handling, fair treatment | Correct disclosures and calculations shown to customers; time limits enforced |
| Prudential, accounting and financial reporting rules | Capital, provisioning, ledger consistency, reporting formats and deadlines | Ledger balances, correct classification, report content and timing |
| Operational resilience and outsourcing rules | Availability, recovery, incident reporting, third-party dependency | Failover and recovery tests, behaviour when an external party is down |
| Market and trading conduct rules | Order handling, best execution, record keeping, time stamps | Order lifecycle, audit trail, time accuracy |
| Insurance and pension product rules | Benefit calculation, eligibility, contribution limits | Calculation tests on rules defined by product terms |
| Internal policies and contractual obligations | Limits, approvals, segregation of duties | Four-eyes approvals, limits enforced, role conflicts blocked |

## 3. Consequences of non-compliance

Recall the consequences when setting test depth [FT-2.2.2]: legal liability, financial penalties and loss of trust or reputation [FT-1.1.1, FT-3.2]; practice note: restrictions on operations and costly remediation. Use them to justify the risk level of a compliance test, not to inflate it.

## 4. From regulation to test: the control register

A control is a specific measure the system must provide or enforce. Capture each as a row (practice note on the layout).

| ID | Regulation or standard (confirmed / assumed) | Requirement in plain words | Control in the system | Test condition | Risk level | Evidence |
|---|---|---|---|---|---|---|
| CTL-1 | AML/CFT (assumed) | Large transfers are flagged for review | Rule flags transfers above the configured threshold | Transfers at, below and above the threshold produce the right flag | high | Alert record, rule configuration version, test log |

Rules:
- Quote the requirement in your own words and name the source section so the compliance owner can check it.
- One control may need several tests (the rule, the configuration, the log, the report).
- A control that cannot be tested directly (for example a process control) needs a documented check of evidence instead; say so in the "Evidence" column.

## 5. Designing a compliance test

For each control define:
1. **Objective**: which requirement it demonstrates [FT-2.1].
2. **Preconditions**: configuration (thresholds, limits, versions), data, roles, system date.
3. **Inputs and steps**: concrete values, including positive, negative and boundary cases (use test-design for boundaries and decision tables).
4. **Expected result and oracle**: the specified behaviour and where it is written, not what the system currently does.
5. **Evidence**: exactly what is captured and where it is stored (section 6).
6. **Pass criterion**: unambiguous, including tolerance for calculation checks.
7. **Negative and abuse cases**: what must not be possible (bypassing an approval, changing a log, using a blocked party).

Compliance testing has more than one primary approach and they relate to each other [FT-2.1]. Choose the mix per control and record the reason; for example, a documentary check of a process together with a dynamic test of the rule (practice note on the example).

## 6. Evidence and auditability

Auditability means that a third party can follow, from requirement to result, what was tested, how, when and with what outcome [FT-2.4.1]. Test logs and business transaction logs must be kept and retained so auditors can validate them [FT-6.3]. Practice note on the content of an evidence record:

| Element | Content |
|---|---|
| Identification | Test ID, control ID, requirement and version of the test |
| Subject | System, build or release, configuration and environment identifiers |
| Inputs | Data set ID, parameters, roles used |
| Execution | Date and time, executor (person or pipeline), tool and version |
| Observed result | Outputs, screenshots or records, log excerpts with sensitive values masked |
| Verdict | Pass, fail, blocked, with the pass criterion applied |
| Link to defects | Defect IDs for failures and the retest result |
| Integrity | Protection against change after the fact (checksums, write-once storage, controlled access) |
| Retention | Retention period and deletion date set by policy |

Principles to check against (practice note, in line with [FT-2.4.1]):
- Traceable: every result links to a test, a control and a requirement.
- Reproducible: the same inputs on the same version and configuration give the same result.
- Complete: failed and repeated runs are kept, not only the last passing run.
- Attributable: who or what ran the test and when.
- Protected: evidence cannot be altered unnoticed and contains no unprotected sensitive data.
- Retained and retrievable for the period required.

## 7. Continuous automated compliance validation

Compliance checks can be built into the software delivery lifecycle so that they run on every relevant change and produce evidence as a by-product [FT-2.4.2]. Test automation can verify conformance to standards systematically and generate auditable evidence [FT-6.1]. Practice note on implementation:

| Mechanism | Purpose |
|---|---|
| Controls expressed as automated checks in the pipeline | Fail the build or the release when a control test fails |
| Versioned test code, configuration and thresholds | Show which control version was tested |
| Evidence stored automatically per run | No manual collection; consistent records |
| Gates before release | No promotion without the passing evidence for high-risk controls |
| Scheduled re-validation of controls in the environment | Detect drift between releases |
| Exception handling | Documented, approved and time-limited waivers |

Limits: automation does not replace judgement on whether a control is the right one, and automated tools themselves may need validation in regulated settings [FT-6.3] (practice note).

## 8. Checks before you report

- [ ] Each regulation is marked confirmed or assumed, with the source of the confirmation.
- [ ] Each control has an owner who can confirm the interpretation.
- [ ] Each compliance test has an oracle that is a requirement or policy text, not system behaviour.
- [ ] Evidence content, storage and retention are defined before execution.
- [ ] Design-only output states "evidence not collected" everywhere.
