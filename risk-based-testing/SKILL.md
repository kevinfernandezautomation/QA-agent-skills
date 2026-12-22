---
name: risk-based-testing
description: Performs ISTQB-aligned risk-based testing for any release, feature, system or change. Identifies product risks (categorised by ISO/IEC 25010 quality characteristics) and project risks, rates risk likelihood and risk impact with explicit rationale, derives risk levels from a risk matrix, maps every product risk to mitigation by testing (test levels, test types, test techniques, coverage, independence, timing), proposes risk-based test prioritisation and exit criteria, and states residual risk. Produces a risk register and a risk-based test approach. Use when the user asks "what should we test", "where should testing focus", "how much testing is enough", "risk analysis", "risk assessment", "product risks", "project risks", "risk register", "risk matrix", "test strategy", "test approach", "test plan", "prioritise the tests", "regression scope for this change", "exit criteria", "definition of done for testing", "is it safe to release" or "what could go wrong with this release".
metadata:
  summary: "Identifies and rates product and project risks, then turns them into a test approach: what to test, how thoroughly, in which order, and what risk remains."
  title: "Risk-Based Testing"
  activity: "Test management"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTFL v4.0.1; ISTQB CTAL-TA v4.0; ISTQB CTAL-TM v3.0"
  glossary: "ISTQB Glossary terminology"
---
# Risk-Based Testing

Turn a description of a release, feature, system or change into a **risk register** and a **risk-based test approach**. Identify and assess product risks and project risks, then select, size and order test activities so that the highest risks are mitigated earliest and most thoroughly, and state the residual risk that remains (CTFL 5.2; CTAL-TA chapter 2; CTAL-TM 1.3). Your output is a proposal for stakeholders to confirm, structured so that a team or another agent can act on it directly.

Citations in parentheses name the syllabus section a statement is based on. Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- The user asks what to test, where to focus, how much testing is enough, or in which order to test, for a release, iteration, feature, system or change. For a single test basis, such as one user story or requirement, "what to test" means test conditions: use test-analysis.
- Testing must be planned for a release, iteration, feature, system, or maintenance change (modification, hot fix, upgrade or migration, retirement).
- A risk register, a test approach, or the risk part of a test plan must be created or updated.
- The scope of regression testing for a change must be decided.
- Exit criteria (or a Definition of Done for testing) are needed, or a risk-based release recommendation is requested.
- Risks must be re-assessed after new information: defects found, scope changes, test results.

## When not to use

- Reviewing a test basis for defects, or deriving test conditions and testable acceptance criteria → use **test-analysis**. This skill only records test basis defects as by-products.
- Deriving concrete test cases, coverage items and test data → use **test-design**. This skill selects techniques and coverage targets; it does not derive test cases.
- Writing, classifying or triaging defect reports → use **defect-reporting**.
- Verifying AI-generated testware (including a risk register produced by another AI) → use **ai-testware-review**.
- General business, financial or commercial risk management unrelated to testing. Record only project risks that affect testing.
- Formal safety analysis (hazard analysis, FMEA, fault tree analysis) for a safety-critical or regulated system: heavyweight techniques are very often used there (CTAL-TM 1.3.5). You may produce a first draft, but state clearly that the analysis must be completed by qualified people following the applicable standard (practice note).

## Inputs

Minimum: a description of the test object and of what is new or changed. Use everything else that is available:

| Input | Used for |
|---|---|
| Test basis: requirements, user stories and acceptance criteria, designs, architecture, interface specifications | Test items, risk identification, quality of the test basis (likelihood) |
| Change information: changed components, release notes, impact analysis | Scope, regression testing |
| Context: SDLC, test levels in use, automation, test environments, team skills, options for independence of testing | Test approach |
| Constraints: deadlines, budget, test environment and test data availability | Prioritisation, exit criteria |
| Stakeholders, business objectives, user groups, frequency of use | Impact |
| Defect history, failures in operation, known defect clusters | Likelihood |
| Regulatory, contractual, legal or safety requirements | Impact, mandated techniques and coverage |
| Organisational test strategy, existing risk scales, risk matrix or risk register | Use instead of the defaults |

Rules:

- **Never stall.** If an input is missing or ambiguous, make the most reasonable assumption, record it as `A-n` next to the rating it affects, and continue. Add a matching question `Q-n` under "Assumptions & open questions".
- **Never invent facts** about the system (users, volumes, regulations, defect history, architecture). If a rating depends on such a fact, state it as an assumption.
- **Requester statements are stakeholder input** (practice note). A stated priority, user group or concern ("most users are on X", "be careful about Y") is not an invented fact: cite it as the source of the ratings it affects. Translate it into the impact factors it implies (frequency of use, criticality of the feature or business objective) and rate through the scale anchors; emphasis alone never lifts a rating above the anchor that fits. If a key term is ambiguous, state your reading as `A-n` and ask `Q-n`.
- If the organisation supplies its own scales, matrix or template, use them instead of the defaults in `references/risk-assessment.md` and say so.
- Present all ratings as proposals. Risk analysis is normally qualitative and rests on stakeholder perception (CTAL-TM 1.3.3); list the IDs of the ratings that most need stakeholder confirmation in the Summary status line.

## Workflow

### 1. Establish context and scope

1. State the test object, the test objectives relevant to risk, and what is in and out of scope.
2. Split the test object into **test items** such as components, interfaces, features, data flows or configurations. Risk is rarely spread evenly; assess each test item separately where its risk differs (CTAL-TA 2.1; CTAL-TM 1.3.2). Number them `TI-n`.
3. Classify the situation. A system not yet in operation is new development or an iteration. Any change to a system in operation is maintenance; name its trigger (CTFL 2.3): **modification** (planned enhancement, corrective change, hot fix), **upgrade or migration** (of the operational environment, or data converted from another application), **retirement**. List every type that applies (e.g., modification + migration). For any change, perform an impact analysis: list the changed items and the items, connected systems and environment that interact with them (CTFL 2.2.3); record it in section 1.
4. Choose the weight of the analysis and record it (read `references/risk-assessment.md` §8 if any heavyweight trigger may apply):
   - **Lightweight** (default): likelihood and impact on ordinal scales combined in a risk matrix.
   - **Heavyweight** (hazard analysis, cost of exposure, FMEA, fault tree analysis): when the system is safety-critical, where such techniques are very often used (CTAL-TM 1.3.5), or when a standard, a contract or the user requires it.
   - Decision rule (practice note): treat the system as safety-critical when a failure of the test object could itself endanger human life, health, property or the environment, or when it is classified as safety-related under a standard or regulation. Indirect consequences (e.g., a delayed service someone relies on) and data-protection or privacy obligations do not by themselves make it safety-critical: rate them as impact, and ask a `Q-n` about the safety classification.
5. Scale the effort to the input (practice note): a single small change may need 3–8 product risks; a release may need 20–40. Never pad the register; merge risks that share test item, characteristic, ratings and mitigation.

### 2. Identify product risks

Read `references/quality-characteristics-risk-checklist.md`.

1. For each test item, sweep **every** product quality characteristic in the checklist, not only functional suitability. For each characteristic that yields no risk, give a one-line reason and say whether it is *not applicable* or *applicable, no significant risk*.
2. Emulate the identification techniques you cannot run live (CTFL 5.2.3; CTAL-TA 2.1; CTAL-TM 1.3.2; see `references/risk-assessment.md` §2): take the perspective of each stakeholder group (users, operators, business owner, support, security and compliance, developers, testers); apply the checklist; use past experience, failures in operation and predicted or known defect clusters (CTFL 1.3, principle 4). Turn what you would ask in an interview or workshop into open questions.
3. Write each product risk as one specific statement (practice note):
   `[what could be wrong] in [test item] → [observable failure or consequence] for [who is affected]`.
   Reject vague risks such as "performance problems"; name the condition and the consequence. Keep it to one sentence; put detail in the rationale.
4. Tag each risk with its quality characteristic and sub-characteristic (ISO/IEC 25010:2023 names) and its test item; cite its source (a test basis reference, a stakeholder statement, or `A-n`) in the rating rationale. Number them `PR-nn`.
5. Merge duplicates. Split a risk when its parts affect different quality characteristics or test items with different risk levels (practice note).
6. Record **by-products** separately (CTAL-TM 1.3.2): defects and ambiguities in the test basis and issues go to section 9; general questions go to the `Q-n` list. An event that is certain to happen, or has already happened, is not a risk (likelihood lies strictly between 0 and 1 — CTFL 5.2.1); record it as an issue or a defect.

### 3. Identify project risks

1. List the project risks that threaten testing or a reliable evaluation of quality, using the four categories of CTFL 5.2.2: organisational, people, technical, supplier. Read `references/risk-assessment.md` §9.
2. For each, state the effect on the schedule, budget or scope of testing (CTFL 5.2.2), a proposed response and an owner role (practice note). Number them `PJ-nn`.
3. Do not map project risks to test cases: they are not the focus of risk-based testing (CTAL-TM 1.3.2) and are handled by management actions (practice note).

### 4. Assess every risk

Read `references/risk-assessment.md`.

1. Rate **risk likelihood** and **risk impact** on the declared scales (default: ordinal 1–5).
2. Give each rating a one-line rationale that names at least one factor from the factor lists (CTAL-TA 2.1; CTAL-TM 1.3.3). A rating without a rationale is incomplete.
3. Determine the **risk level** from the risk matrix (qualitative approach). Use the quantitative approach (likelihood as a probability × impact as an amount) only when statistically valid data exists, and say which approach you used (CTFL 5.2.3; CTAL-TM 1.3.3). Never present the result of combining ordinal ratings as a measured quantity.
4. Rate project risks the same way, with a rationale for each rating.
5. Sort the register by risk level, then impact, then likelihood, all descending (practice note).
6. Calibrate (practice note): if more than about a third of product risks are at the highest level, or more than about half share any one level, re-examine the rationales against the anchors. Never lower a rating only to fit a distribution: if the ratings survive (e.g., the domain makes high impact common), keep them, say so under the register, and let the order within a level (impact, then likelihood) drive prioritisation.

### 5. Choose a response for each product risk

Choose one or more (CTFL 5.2.4; CTAL-TM 1.3.4): **mitigation by testing** (the default), **risk acceptance**, **risk transfer**, **contingency plan**. Where activities in addition to testing could reduce the risk, propose them as well (CTFL 5.2.3). Never propose acceptance of an impact-5 risk without marking it as a stakeholder decision (practice note).

### 6. Map each product risk to mitigation by testing

Read `references/risk-mitigation-by-testing.md`. For every risk mitigated by testing, specify:

- **Static testing**: which work product to review (and how formally) and where static analysis applies.
- **Test level(s)**: component, component integration, system, system integration, acceptance (CTFL 2.2.1). Prefer the earliest level that can expose the defect (shift left — CTFL 2.1.5; CTAL-TA 2.1), and add later levels where the risk can only be detected there (CTAL-TM 1.3.4) or where its risk level calls for several levels (see the depth-of-testing table).
- **Test type(s)**: functional, non-functional (name the quality characteristic), black-box, white-box; plus confirmation testing and regression testing (CTFL 2.2.2, 2.2.3).
- **Test technique(s)**, chosen by the type of defect the risk implies (CTAL-TA 3.5.1): data-based for data handling, domains, calculations and parameter combinations; behaviour-based for missing features and process or communication defects; rule-based for logic and control-flow defects; experience-based where coverage is hard to define, the risk level is low or time is short; metamorphic or experience-based techniques where a test oracle is hard to obtain.
- **Coverage criterion and target**, scaled to the risk level using the depth-of-testing table in the reference (higher risk → more rigorous criterion and higher target). For techniques and test types without a ladder (scenario-based, checklist-based, usability, performance, environment tests), state a measurable target in their own coverage items (reference §7).
- **Independence and skills**: the higher the risk level, the higher the independence of testing and the more qualified the testers (CTFL 1.5.3, 5.2.4; CTAL-TM 1.3.4). The risk level also decides whether test cases are reviewed (CTAL-TM 1.3.4); record that once per risk level, after the per-risk entries.
- **Timing**: the earliest point the activity can start; the highest risks start first.
- **Regression**: whether the tests join the regression test suite, and at what priority.
- **Test environment and test data needs** for the risks with a High or Very high risk level (CTFL 5.1.1).

Then make two checks: the depth of testing must visibly differ by risk level (CTAL-TM 1.3.4), and the approach must be balanced across the test pyramid and the testing quadrants (CTFL 5.1.6, 5.1.7). Note any gaps.

### 7. Prioritise testing

Read `references/prioritisation-exit-criteria-residual-risk.md` §1–4.

1. Order test activities by the level of the risks they cover (risk-based prioritisation — CTFL 5.1.5). Split a level that holds much of the work into sub-priorities using the tie-break order in the reference, and split an activity whose parts serve risks of different levels, so that no part inherits a priority it does not earn (practice note).
2. Choose and justify **depth-first** (strictly descending risk level) or **breadth-first** (one test for every risk first, then by risk level) (CTAL-TM 1.3.4). Default: depth-first, switching to breadth-first if time becomes short; define the switch point in advance as a date or a measurable condition (practice note). Use breadth-first from the start when stakeholders need an early view of overall quality.
3. Run a prerequisite test first even if its priority is lower, and respect resource availability windows (CTFL 5.1.5).
4. For a change, select regression tests by impact analysis and risk-based selection, adding history-based, coverage-based, traceability-based or operational-profile-based selection where useful (CTAL-TA 2.2).
5. Estimate test effort when the user asks how much effort is needed or whether capacity suffices, or states a fixed capacity (people × time) that the plan must fit. Estimate per activity with a CTFL 5.1.4 technique (e.g., three-point estimation), state the assumptions, and compare with capacity in section 5. A shortfall computed from known capacity is certain, so record it as an issue (section 9) and in the release-decision framing; uncertainty about the estimate itself stays a project risk.
6. If capacity cannot buy the depth the depth-of-testing table calls for, keep the depth for the highest risks and cut or lighten the lowest priorities first; never thin out a Very high risk silently. State the gap, its effect on residual risk, and the options (extend, add resources, accept) for stakeholders (practice note; CTAL-TA 3.5.1 trade-off between coverage and effort).

### 8. Define entry and exit criteria

Read `references/prioritisation-exit-criteria-residual-risk.md` §5. Define entry criteria and exit criteria for each test level in scope (CTFL 5.1.3), make each exit criterion specific, measurable, achievable, relevant and timely, with a defined deadline (S.M.A.R.T. — CTAL-TM 1.4.3), and link exit criteria to risk IDs or risk levels. If no calendar dates are given, use relative deadlines (e.g., day n of the test window, end of iteration n) and say so. For test levels run by others (e.g., developers at component level), still define the criteria and name the owner role. Running out of time or budget is an acceptable end of testing only if stakeholders review and accept the residual risk (CTFL 5.1.3); say so explicitly.

### 9. State residual risk

Read `references/prioritisation-exit-criteria-residual-risk.md` §6–7.

1. For each product risk, state the **expected residual risk** after the planned mitigation and what it rests on (assumptions, coverage targets, deferred or out-of-scope tests, defects found being fixed and confirmation-tested). Testing makes it possible to reduce the likelihood of failures (CTAL-TM 1.3.4); treat the impact as unchanged unless a non-testing measure, such as a contingency plan, reduces it (practice note). Lower the likelihood by the step rule in the reference §6. With the default matrix, testing alone cannot bring a Very high risk below High; say so and name, for each, the non-testing measure or the stakeholder acceptance it needs. Residual risk is never "none": testing can show the presence of defects but cannot prove their absence (CTFL 1.3).
2. If test results are provided, evaluate **actual residual risk** through traceability from test results and open defects to risks (CTFL 1.4.4).
3. Give the release-decision framing: which risks stay unmitigated if testing stops at a given priority, and whether to extend testing or accept the remaining risk. Risk-based testing gives management a justified recommendation; the decision and any acceptance of residual risk belong to stakeholders (CTFL 5.1.3; CTAL-TM 1.3.4).

### 10. Plan risk monitoring

Read `references/prioritisation-exit-criteria-residual-risk.md` §7–9.

State when and why the register is re-assessed (in iterative lifecycles the team sets the frequency, likely once per iteration — CTAL-TA chapter 2 introduction), which triggers force a re-assessment (practice note: new or changed scope, defects clustering in an area, a risk turning into an issue, new stakeholders), which risk metrics are reported (e.g., residual risk level — CTFL 5.3.1), and how new and changed risks appear in test progress reports and unmitigated risks in test completion reports (CTFL 5.3.2). A risk that becomes an issue triggers re-prioritisation of tests (CTFL 5.3). After the release or iteration, propose the retrospective questions on risk-based testing (CTAL-TM 1.3.6).

## Output format

Produce one markdown document with exactly these sections. Omit a row or entry rather than fill it with filler text. In sections 4 and 7, Medium and Low risks that share a mitigation may share one entry or row (list their IDs).

Readability (practice note):
- Use tables for structured, short values (IDs, codes, ratings, levels, counts, a one-sentence risk statement) and lists or labelled blocks for longer text: rating rationales, mitigations, entry and exit criteria, assumptions and questions go in lists, one bullet per ID, starting with the ID in bold. Avoid HTML such as `<br>` inside table cells.
- Each risk register shows likelihood, impact and risk level together for every risk (CTFL 1.4.3, 5.2.3).
- Section 4 may instead be a matrix with one row per risk and one column per field (static testing, test levels, test types, techniques and coverage targets, independence, start, regression) when its values are short.
- Each Summary bullet, and each top risk under it, is one line.
- If the user's tool needs a specific format (spreadsheet columns, a test management or risk register import), follow that; for example, give the rating rationales their own columns.

```markdown
# Risk-Based Test Approach: <test object>

## Summary
- Scope: <test object; n test items; change type>
- Method: <lightweight | heavyweight (<technique>)>; scales <default 1–5 | organisation's>; approach <qualitative | quantitative>; perspectives emulated <groups>; to be validated by <roles>
- Product risks: <n> (Very high n / High n / Medium n / Low n). Project risks: <n>
- Top risks: <PR-nn — one line each, max 5>
- Test approach in one line: <prioritisation strategy; earliest and most rigorous activities>
- Residual risk in one line: <what remains after planned testing>
- Status: AI-generated proposal; verify with ai-testware-review before use; ratings needing stakeholder confirmation: <PR-nn, …> (see Q-n)

## 1. Context and scope
| Item | Value |
|---|---|
| Test object | |
| Test items | TI-1 <name>; TI-2 <name>; … |
| In scope / out of scope | |
| Change type | new / iteration / modification / upgrade or migration / retirement (all that apply) |
| Impact analysis (changes only) | <changed items → affected items, connected systems, environment> |
| SDLC and test levels in use | |
| Constraints | |

## 2. Product risk register
| ID | Test item | Quality characteristic (sub-characteristic) | Risk (what could be wrong → consequence → who) | Likelihood | Impact | Risk level | Response |
|---|---|---|---|---|---|---|---|
| PR-01 | TI-n | <characteristic (sub-characteristic)> | <one sentence> | 4 | 5 | Very high | <mitigation by testing / acceptance / transfer / contingency plan> |

Rating rationale:
- **PR-01** L4: <rationale naming a factor; source or A-n>. I5: <rationale naming a factor; source or A-n>.

Characteristics with no risk recorded: <test item(s) — characteristic — not applicable | no significant risk — reason>

## 3. Project risk register
| ID | Category | Risk | Likelihood | Impact | Risk level | Effect on testing | Owner (role) |
|---|---|---|---|---|---|---|---|
| PJ-01 | <organisational / people / technical / supplier> | <one sentence> | 3 | 4 | High | <schedule / budget / scope> | <role> |

Rating rationale and response:
- **PJ-01** L3: <rationale>. I4: <rationale>. Proposed response: <…>.

## 4. Risk mitigation by testing
- **PR-01** (Very high)
    - Static testing: <work product and review type; static analysis | none>
    - Test levels and test types: <…>
    - Techniques and coverage targets: <technique, criterion, target>
    - Independence and skills: <…>. Start: <…>. Regression: <yes, priority | no>

Across risks:
- Review of test cases: <per risk level>
- Non-testing measures: <risk ID → measure>
- Test environment and test data needs: <risk ID → need>
- Balance check (test pyramid, testing quadrants): <gaps or "none found">

## 5. Test prioritisation
Strategy: <depth-first | breadth-first | combined> — <reason>; switch point: <date or condition>

| Priority | Test activity or test suite | Covers risks | Depends on | Resource or time window |
|---|---|---|---|---|

Effort and capacity (when estimated): <technique; estimate per priority; capacity; shortfall → issue BP-n>

Regression scope (changes only): <selection techniques; included and excluded areas>

## 6. Entry and exit criteria
- **<Test level>** (owner: <role>)
    - Entry criteria: <…>
    - Exit criteria (S.M.A.R.T., linked to risk IDs): <criterion; risk IDs or level; deadline>

## 7. Residual risk
| Risk ID | Level before (L, I) | Planned mitigation (priority, activity) | Expected residual level (L, I) | Rests on / would rise if |
|---|---|---|---|---|
| PR-01 | Very high (L4, I5) | <P1: short reference to section 4> | High (L2, I5) | <short phrase> |

If testing stops after priority <n>: <risks left unmitigated>. Decision for stakeholders: <extend testing vs accept residual risk>.

## 8. Risk monitoring
- Cadence and triggers:
- Risk metrics reported:
- Pre-agreed control actions:
- Retrospective check after the release or iteration:

## 9. By-products and handoffs
| ID | Type (test basis defect / issue) | Description | Handoff |
|---|---|---|---|

## Assumptions & open questions
- **A-1**: <assumption>. Affects: <PR-nn, PJ-nn or section>.
- **Q-1** (to: <role who can answer>): <question>? Affects: <IDs>.
```

## Quality checks before you finish

- [ ] Every test item was swept against all quality characteristics; each characteristic with no risk has a one-line reason marked *not applicable* or *no significant risk*.
- [ ] Every product risk statement names a condition, a test item and a consequence, and carries a quality characteristic.
- [ ] Product risks and project risks are in separate registers; project risks have responses and owners, not tests.
- [ ] Every likelihood and impact rating, product and project, has a rationale naming a factor and its source; ratings resting on assumptions cite `A-n`; requester emphasis was rated through the anchors.
- [ ] Risk levels follow the declared matrix exactly and appear next to their likelihood and impact ratings; no arithmetic on ordinal ratings is presented as a measurement.
- [ ] The calibration check was run (highest level ≤ about a third; no level above about half) or its outcome is explained under the register.
- [ ] Every risk mitigated by testing has static testing (or "none"), test level, test type, technique with a measurable coverage target, start and regression decision.
- [ ] The higher the risk level, the greater the depth of testing and independence, and the earlier the start; any depth cut for capacity is stated with its effect.
- [ ] The prioritisation strategy and its switch point are stated and justified; dependencies are respected.
- [ ] Exit criteria are measurable and reference risk IDs or risk levels; the time/budget exit is tied to stakeholder risk acceptance.
- [ ] Residual risk is stated for every product risk, follows the step rule, and is never "none"; each Very high risk names the non-testing measure or acceptance it needs.
- [ ] By-products are separated from risks; handoffs name the right skill.
- [ ] After the title line, the first section is "Summary" and the last is "Assumptions & open questions"; no facts were invented.
- [ ] Readability: tables hold short values; rationales, criteria, assumptions and questions are lists keyed by ID; mitigations are lists keyed by ID or a matrix with one row per risk; no HTML in table cells; Summary bullets are one line; any format the user's tool requires was followed.
- [ ] ISTQB terms are used precisely: defect vs failure, test level vs test type, risk level, test item, test basis, coverage.

## ISTQB traceability

| Workflow step | Syllabus section | Learning objective |
|---|---|---|
| 1 Context, test items, test approach factors | CTFL 5.1.1, 5.1.2; CTAL-TA 2.1; CTAL-TM 1.3.2, 1.4.1, 1.4.2 | FL-5.1.1, FL-5.1.2, TA-2.1.1, TM-1.3.2, TM-1.4.1, TM-1.4.2 |
| 1 Change impact | CTFL 2.2.3, 2.3; CTAL-TA 2.2 | FL-2.2.3, FL-2.3.1, TA-2.2.1 |
| 1 Lightweight vs heavyweight | CTAL-TM 1.3.5 | TM-1.3.5 |
| 2 Product risk identification | CTFL 1.3, 2.2.2, 5.2.2, 5.2.3; CTAL-TA 2.1, Appendix F; CTAL-TM 1.3.2 | FL-1.3.1, FL-2.2.2, FL-5.2.2, TA-2.1.1, TM-1.3.2 |
| 3 Project risk identification | CTFL 5.2.2; CTAL-TM 1.3.1 | FL-5.2.2, TM-1.3.1 |
| 4 Risk assessment, risk level | CTFL 5.2.1, 5.2.3; CTAL-TA 2.1; CTAL-TM 1.3.3 | FL-5.2.1, TA-2.1.1, TM-1.3.3 |
| 5 Risk response options | CTFL 5.2.3, 5.2.4; CTAL-TM 1.3.1, 1.3.4 | FL-5.2.3, FL-5.2.4, TM-1.3.1, TM-1.3.4 |
| 6 Mitigation by testing | CTFL 1.5.3, 2.1.5, 2.2.1, 2.2.2, 5.1.6, 5.1.7, 5.2.3, 5.2.4; CTAL-TA 2.1, 3.5.1; CTAL-TM 1.3.4 | FL-1.5.3, FL-2.1.5, FL-2.2.1, FL-2.2.2, FL-5.1.6, FL-5.1.7, FL-5.2.3, FL-5.2.4, TA-3.5.1, TM-1.3.4 |
| 7 Prioritisation, regression selection, effort, capacity | CTFL 5.1.4, 5.1.5; CTAL-TA 2.2, 3.5.1; CTAL-TM 1.3.4 | FL-5.1.4, FL-5.1.5, TA-2.2.1, TA-3.5.1, TM-1.3.4 |
| 8 Entry and exit criteria | CTFL 5.1.3; CTAL-TM 1.4.3 | FL-5.1.3, TM-1.4.3 |
| 9 Residual risk | CTFL 1.3, 1.4.4, 5.3.1, 5.3.2; CTAL-TM 1.3.1, 1.3.4 | FL-1.3.1, FL-1.4.4, FL-5.3.1, FL-5.3.2, TM-1.3.1, TM-1.3.4 |
| 10 Risk monitoring | CTFL 5.2.4, 5.3; CTAL-TA chapter 2 introduction; CTAL-TM 1.3.1, 1.3.6 | FL-5.2.4, FL-5.3.2, TM-1.3.1, TM-1.3.6 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **test-analysis**: use it before this skill when the test basis is weak, to review it and derive test conditions; afterwards, use the risk levels from this register to prioritise those test conditions.
- **test-design**: use it after this skill to derive test cases for the risks mitigated by testing, highest risk level first, using the techniques and coverage targets chosen in section 4.
- **defect-reporting**: use it during execution to report failures and link each defect to the risk ID it affects, so residual risk can be re-evaluated.
- **ai-testware-review**: when this register, or test cases derived from it, were produced by an AI and must be verified before use.

## References

Read each file only at the step that needs it.

| File | Read when |
|---|---|
| `references/quality-characteristics-risk-checklist.md` | Step 2 (sweep every test item across the ISO/IEC 25010:2023 characteristics) and Step 6 (pick test types and earliest test levels per characteristic) |
| `references/risk-assessment.md` | Steps 1–4 (lightweight vs heavyweight, identification techniques, project risk categories, likelihood and impact factors, default scales and risk matrix, quantitative approach, calibration pitfalls) |
| `references/risk-mitigation-by-testing.md` | Steps 5 and 6 (response options, depth of testing per risk level, technique selection and coverage ladders, test levels and types, static testing, independence, balance checks) |
| `references/prioritisation-exit-criteria-residual-risk.md` | Steps 7–10 (prioritisation strategies, depth-first vs breadth-first, regression selection, entry and exit criteria, residual risk, reporting, monitoring, retrospective questions) |
