---
name: financial-systems-testing
description: Plans and designs tests for financial software such as banking, payments, lending, cards, investment, insurance, pension and leasing systems. Identifies the applicable regulations, standards and controls, builds compliance tests that produce audit evidence, sets risk-based priorities from monetary, regulatory, data and security risks, and defines functional focus areas (calculations, limits, transaction lifecycle, reconciliation) and non-functional focus areas (peak load, stress, security, availability), plus data, environment and automation needs. Use when asked to "test a banking or payments system", "financial compliance testing", "what regulations affect our tests", "audit evidence for testing", "test plan for a fintech app", "month-end or peak load tests", "test financial calculations", "reconciliation tests" or "automate tests in a regulated environment".
metadata:
  title: "Financial Systems Testing"
  activity: "Industry & platform"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CT-FT v1.0"
  glossary: "ISTQB Glossary terminology"
  summary: "Plans and designs tests for financial software: regulations and controls, compliance evidence, risk-based priorities, functional and non-functional focus."
---
# Financial Systems Testing

Plan and design tests for software used in financial services: banking, financial technology, and non-banking financial institutions such as insurance, pension funds and leasing [FT-1.1.1]. Such tests check that the system works correctly, securely and in line with business logic and regulatory requirements [FT-1.1.1]. The cost of failure is high (monetary loss, regulatory penalties, reputational damage), so the approach is risk-based, compliance-aware and evidence-producing [FT-3.2, FT-5.1].

Citations in square brackets name the syllabus learning objective a statement is based on, for example [FT-3.2] or [FT-5.3]. Statements marked "(practice note)" are practical guidance added beyond the syllabus. This skill supports testing work; it does not give legal advice or decide what a regulation requires.

## When to use

- A user asks to plan or design tests for a banking, payments, lending, card, investment, insurance, pension or leasing system, or a fintech product [FT-1.1.3].
- Someone asks which regulations or standards affect testing, how to test for compliance, or how to produce evidence for auditors [FT-2.1, FT-2.2.1, FT-2.4.1].
- Tests must be prioritised by financial, regulatory, data and security risk [FT-3.1, FT-3.2, FT-3.3].
- Functional tests are needed for calculations, limits, transactions, workflows or reconciliation between systems [FT-5.1].
- Performance, peak-period, load, stress, security or availability testing must be scoped for a financial system [FT-5.2, FT-5.3, FT-5.4].
- Test automation in a regulated or legacy-heavy landscape needs a plan [FT-6.1, FT-6.2, FT-6.3].

## When not to use

- The task is general test design with no financial angle (equivalence classes, boundaries, decision tables) → use **test-design**; this skill adds the financial focus areas and calls on it for the derivation.
- A detailed product risk assessment with likelihood and impact scoring is the main need → use **risk-based-testing**, then bring its levels here.
- The task is to design and run performance tests in depth → use **performance-testing**; this skill defines the finance-specific scenarios and targets.
- The task is a security test plan or penetration scope in depth → use **security-test-planning**.
- The task is the data itself (masking, synthetic data, refresh) → use **test-data**.
- The task is the architecture and tooling of automation → use **test-automation-strategy**.

## Inputs

Required: a description of the **financial system or change** (what it does, for whom, which products or processes). Use the rest when available; when something is missing, record an assumption and continue (practice note).

| Input | Used in | If missing (practice note) |
|---|---|---|
| Type of institution, markets and jurisdictions served | Steps 1, 2 | Ask; otherwise state "jurisdiction unknown" and list regulation categories, not named laws |
| Systems, interfaces and workflows in scope (payments, accounts, lending, cards, trading, claims, pensions, reporting) | Steps 1, 5 | Infer from the description; mark as inferred |
| Applicable regulations, standards and internal policies, and the controls derived from them | Steps 2, 4 | Treat them as unknown; propose categories and ask the compliance owner to confirm |
| Requirements, business rules, calculation specifications, limits and tariffs | Step 5 | Record each gap as an open question; do not invent rates, fees or limits |
| Risk information: loss history, incidents, audit findings, criticality | Step 3 | Assume high risk for money movement, balances, customer data and regulatory reports |
| Peak patterns, volumes and availability targets | Step 6 | Request them; otherwise propose scenarios without numbers |
| Test environments, test data and tool constraints | Steps 7, 8 | Assume a production-like but non-production environment with masked or synthetic data |
| Audit and evidence requirements | Step 4 | Assume that every compliance test result must be retained and reproducible |

Decide the mode: **execute mode** when you can run tests against a test environment you are allowed to use; **design-only mode** when you can only plan and design. In design-only mode never state that a control passed or that a result was obtained; evidence columns say "not collected". Never run tests against a production financial system, and never use real customer or payment data (practice note).

## Workflow

### 1. Frame the context, the objectives and the domain knowledge

- Name the institution type, the key financial systems and the typical testable workflows (for example payment initiation to settlement, account opening, loan origination to repayment, claim registration to payout) [FT-1.1.3].
- State the objectives of finance testing that apply: accuracy of calculations and balances with defined precision and tolerance, regulatory compliance, data integrity across databases and integrated systems, and security assurance [FT-1.1.1]. Add availability and performance where the service must be reachable at peak times (practice note).
- Build a short domain glossary and list the points where domain knowledge decides the expected result (rounding rules, value dates, business calendars, fee and interest rules). Where the knowledge is missing, mark the expected result as assumed and ask a domain expert; domain knowledge is how common testing challenges in the sector are reduced [FT-1.2].

### 2. Identify applicable regulations, standards and controls

Use references/regulations-controls-and-evidence.md.

- List the categories of regulation and standard that apply to this institution and system, and, if given, the specific ones; for example card payment security standards and controls against money laundering and terrorist financing [FT-2.2.1]. Do not assume which apply: they depend on jurisdiction, institution type and product (practice note).
- For each, state why it matters to testing: which functions, data, interfaces or processes it constrains [FT-2.2.1].
- Note the consequences of non-compliance (legal liability, financial penalties, loss of trust) to set the weight of compliance tests [FT-1.1.1, FT-2.2.2].
- Derive controls: the specific measures the system must provide or enforce. Each control becomes a test condition (Step 4).

### 3. Analyse risks and set risk-based priorities

- Risk-based testing prioritises test activities by risk level; analyse business processes, financial transactions, compliance requirements and security vulnerabilities [FT-3.2].
- Group the risks into the main categories [FT-3.1]: monetary (wrong amounts, duplicate or lost transactions), regulatory, data integrity, security and fraud, availability and performance, and reputation (practice note on the exact grouping). Give each a likelihood and an impact and a risk level.
- Let the risk level set the thoroughness, the test types, the test levels, the order and the depth of evidence [FT-3.3]. Risks with money, regulation or sensitive data involved are high by default (practice note).
- Record skipped or lightly covered areas and the residual risk.

### 4. Plan the compliance tests and the evidence

Use references/regulations-controls-and-evidence.md.

- State the objective of compliance testing for this system: to show that the system meets the identified requirements and controls, with proof [FT-2.1]. Compliance testing has more than one primary approach, and the approaches relate to each other [FT-2.1]; choose the mix per control and say why, for example examining documents and process evidence together with executing tests (practice note on the example).
- For each control, define the test condition, the test (inputs, steps, expected results, test oracle), the evidence to capture and the pass criterion. Evidence must be auditable: traceable, reproducible, complete, tamper-evident and retained [FT-2.4.1].
- Where checks can run repeatedly in the delivery pipeline, plan continuous automated compliance validation, with its evidence as a pipeline output [FT-2.4.2].
- Keep test logs and business transaction logs for auditors, and be able to reproduce the path of a transaction [FT-6.3].

### 5. Design the functional tests

Use references/functional-and-data-integrity-tests.md. Black-box techniques play a key role in showing functional correctness [FT-5.1].

- Cover the critical business flows end to end, as well as single functions [FT-5.1].
- Calculations: verify the input-output relationships, the assumptions behind variable inputs, precision and rounding, and limit values such as transfers above the allowed amount [FT-5.1]. Use exploratory testing to find calculation defects that scripted tests miss [FT-5.1].
- Where two implementations or versions should give the same results (a migration, a rewrite, a spreadsheet model), plan back-to-back testing: run the same inputs and analyse every difference [FT-5.1].
- Transactions and state: lifecycle states, reversals, duplicates, cut-off times, business calendars, approvals, limits and permissions (practice note).
- Data integrity across systems: balances and records must be consistent across databases and integrated systems; plan reconciliation checks between source and target (practice note) [FT-1.1.1].
- Derive concrete test cases with test-design; this step names the focus areas and the techniques, and hands the derivation off.

### 6. Design the non-functional tests

Use references/non-functional-and-automation.md.

- **Performance risks at peak periods** [FT-5.2]: identify when load peaks (period ends, pay days, deadlines, market events, campaigns) and which processes slow down or fail.
- **Load and stress testing** [FT-5.3]: define the workload model from the peak patterns, the expected volumes, the targets and the stress limit beyond which behaviour is observed, including recovery (practice note on details).
- **Security and availability** [FT-5.4]: authentication, authorisation, protection of sensitive data in storage, transit and logs, resilience to failure of a component or an external service, failover and recovery (practice note on the list).
- Run non-functional tests in an environment with a configuration comparable to production, and state how it differs [FT-1.1.2].

### 7. Define environments and data

- Describe the financial test environments needed and their technical requirements: production-like configuration, connections to or simulators of external parties, controlled access, ability to simulate time (end of day, month and year), batch scheduling and reset [FT-1.1.2] (practice note on the list).
- Specify the data each test needs: accounts, customers with history, products, balances, limits, rates, calendars. Protect personal and financial data with masked, anonymised or synthetic data; hand the details to test-data.
- State what is simulated (external interfaces, payment networks, registries), and the fidelity of the simulation.

### 8. Plan automation and continuous compliance

- Automation brings shorter cycles, more accurate and consistent execution, quick regression after updates (for example credit or payment functions), scheduled runs with each deployment, peak-load simulation and auditable compliance evidence [FT-6.1].
- Choose the strategy for the landscape: legacy components with limited interfaces and modern services with APIs call for different layers and tools [FT-6.2]. Plan the layers (frontend, mobile, backend), keeping in mind that backend automation concentrates on data integrity, integration and business logic [FT-6.4].
- Name the challenges of a regulated environment: logging and provability, retention, restricted access, proprietary tools and validation of the tools themselves [FT-6.3]; for automated security testing add data masking and manual verification of results because of false positives and false negatives [FT-6.4].
- If generative AI supports test design or test data, treat its output as draft: review it (ai-testware-review), do not give it confidential data, and keep human judgement on risk and compliance [FT-5.5] (practice note).

### 9. Assemble, prioritise and check traceability

- Order the tests by risk, compliance weight and dependencies. Check the chain: regulation → control → risk → test condition → test → evidence, in both directions. Every control has a test or a stated reason; every test traces to a control, a risk or a requirement.
- State the coverage per focus area as counts of controls, risks and workflows addressed, and list what is not covered and why.
- Write the output below.

## Output format

```markdown
# Financial systems test plan — <system or change>

## Summary
- Mode: execute / design-only; institution type: <...>; jurisdiction: <known / unknown>
- Workflows in scope: <n>; regulations and standards identified: <n>; controls: <n>
- Risks: <n> (<n> high); test conditions: <n>; functional: <n>; compliance: <n>; non-functional: <n>
- Coverage: controls with a test <n>/<n>; high risks with a test <n>/<n>
- Residual risks and gaps: <one line>
- Status: AI-generated draft; verify with ai-testware-review and a compliance owner before use

## 1. Context and objectives
- System, workflows, objectives, domain glossary, domain-dependent expected results

## 2. Regulations, standards and controls
| ID | Regulation or standard | Why it matters to testing | Control | Consequence of non-compliance |
|---|---|---|---|---|

## 3. Risks and priorities
| ID | Category | Risk | Likelihood | Impact | Risk level | Test depth |
|---|---|---|---|---|---|---|

## 4. Compliance tests and evidence
| Test | Control | Steps and expected result | Evidence to capture | Pass criterion | Result |
|---|---|---|---|---|---|

## 5. Functional test conditions
| ID | Workflow or function | Focus (calculation, limit, state, integrity) | Technique | Risk | Hand-off |
|---|---|---|---|---|---|

## 6. Non-functional test conditions
| ID | Type (peak, load, stress, security, availability) | Scenario | Target | Environment | Risk |
|---|---|---|---|---|---|

## 7. Environments and data
- Environments, simulated parties, data needs, protection rules

## 8. Automation and continuous compliance
- Candidates, layers, constraints, evidence from pipelines

## 9. Traceability and gaps
- Regulation → control → risk → test condition → evidence; uncovered items and reasons

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: <...>
- **Q-1**: <question for compliance, domain or architecture owner>. Affects: <...>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] Applicable regulations and standards are stated as confirmed or assumed, and none is presumed from the type of system alone.
- [ ] Every control has a test condition, an expected result, an evidence description and a pass criterion.
- [ ] Evidence is traceable, reproducible and retained; test logs and transaction logs are covered.
- [ ] Risks are grouped by category with likelihood, impact and level, and the level drives the depth and the order of testing.
- [ ] Calculation tests state precision, rounding and tolerance, and limit values; expected results come from a stated oracle, not from the system under test.
- [ ] Integrity across systems has reconciliation checks, and money-moving flows are tested end to end.
- [ ] Peak periods, load, stress, security and availability are addressed with scenarios or marked as gaps.
- [ ] Environment, simulated parties and data protection are described; no real customer or payment data appears.
- [ ] In design-only mode no control is reported as passed and no evidence as collected.
- [ ] After the title line the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Context, objectives, domain knowledge | CT-FT 1.1, 1.2 | FT-1.1.1, FT-1.1.3, FT-1.2 |
| 2 Regulations and controls | CT-FT 2.2 | FT-2.2.1, FT-2.2.2 |
| 3 Risks and priorities | CT-FT 3.1, 3.2, 3.3 | FT-3.1, FT-3.2, FT-3.3 |
| 4 Compliance tests and evidence | CT-FT 2.1, 2.4, 6.3 | FT-2.1, FT-2.4.1, FT-2.4.2, FT-6.3 |
| 5 Functional tests | CT-FT 5.1 | FT-5.1 |
| 6 Non-functional tests | CT-FT 5.2, 5.3, 5.4 | FT-5.2, FT-5.3, FT-5.4 |
| 7 Environments and data | CT-FT 1.1.2 | FT-1.1.2 |
| 8 Automation | CT-FT 5.5, 6.1, 6.2, 6.3, 6.4 | FT-5.5, FT-6.1, FT-6.2, FT-6.3, FT-6.4 |
| 9 Traceability | CT-FT 2.4, 3.3 | FT-2.4.1, FT-3.3 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **risk-based-testing**: carries out the detailed risk assessment whose levels set the depth and order here.
- **test-design**: derives the test cases, boundary values and decision tables for the focus areas named in Step 5.
- **test-data**: specifies masked, anonymised or synthetic data and the setup, reset and refresh of financial test data.
- **performance-testing**: designs and evaluates the load and stress tests scoped in Step 6.
- **security-test-planning**: plans the security testing scoped in Step 6 in depth.

## References

| File | Read when |
|---|---|
| references/regulations-controls-and-evidence.md | Steps 2 and 4: regulation categories and their testing relevance, control-to-test mapping, evidence rules, auditability and continuous compliance validation. |
| references/functional-and-data-integrity-tests.md | Steps 1 and 5: calculation, limit, transaction lifecycle and reconciliation test focus areas by workflow, back-to-back and exploratory testing. |
| references/non-functional-and-automation.md | Steps 6 and 8: peak-period, load, stress, security and availability scenarios; automation in legacy, modern and regulated landscapes; AI-supported testing. |
