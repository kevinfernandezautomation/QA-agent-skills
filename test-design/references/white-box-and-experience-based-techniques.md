# White-box and experience-based test techniques

Read this when source code is in scope (statement or branch testing) or when you add error guessing, exploratory testing with a test charter, or checklist-based testing. Sources: ISTQB CTFL v4.0.1 sections 4.1, 4.3 and 4.4; ISTQB CTAL-TA v4.0 sections 3.4.1–3.4.2. Statements marked "(practice note)" are additions beyond the syllabi.

## 1. White-box test techniques — CTFL 4.3

White-box (structure-based) techniques derive test cases from the internal structure and processing of the test object, so they can only be applied once the design or implementation exists. This section covers the two code-related techniques in CTFL. CTFL leaves out the more rigorous white-box techniques that safety-critical, mission-critical and high-integrity contexts may use for more thorough code coverage; CTAL-TA refers to ISTQB CTAL-TTA for white-box techniques. They are out of scope for this skill; if a standard demands them, say so in the output.

### 1.1 Statement testing — CTFL 4.3.1, FL-4.3.1

- Coverage items: executable statements.
- Coverage = executable statements exercised ÷ all executable statements × 100%.
- 100% statement coverage means every executable statement, including any defective one, ran at least once. It does not guarantee detection: data-dependent defects (e.g. a division that fails only when the divisor is zero) need the right data, and not all decision outcomes are necessarily exercised. Add EP or BVA on the data involved.

### 1.2 Branch testing — CTFL 4.3.2, FL-4.3.2

- A branch is a transfer of control between two consecutive nodes of the control flow graph. It is unconditional (straight-line code) or conditional (a decision outcome: the true or false outcome of an if-then decision, each outcome of a switch or case statement, continuing or exiting a loop).
- Coverage items: branches.
- Coverage = branches exercised ÷ all branches × 100%.
- Branch coverage subsumes statement coverage: 100% branch coverage implies 100% statement coverage, but not the reverse.
- Even 100% branch coverage can miss defects that need a particular path through the code.

### 1.3 Procedure (practice note)

1. Draw or describe the control flow graph of the unit in scope; number every executable statement and every branch (every edge of the graph).
2. For each uncovered branch, determine input data that drives execution along it.
3. Take expected results from the test oracle (specification, model, human oracle), never from the code under test.
4. Where a coverage measurement tool is available, report measured coverage and name the measure; otherwise label coverage as analysed by hand.
5. List unreachable statements or branches as findings; they are possible defects, not coverage exclusions to hide.

### 1.4 Value and limits — CTFL 4.3.3, FL-4.3.3

- Strength: the whole implementation is taken into account, so defects can be found even when the specification is vague, outdated or incomplete.
- Weakness: if a requirement was never implemented, white-box testing may not reveal the omission. Combine with black-box techniques.
- White-box techniques also work in static testing: dry runs of code, reviews of code not yet executable, pseudocode or other logic that can be modelled as a control flow graph.
- Black-box testing alone gives no measure of actual code coverage; white-box coverage provides an objective measure and shows where additional test cases are needed.

## 2. Experience-based test techniques — CTFL 4.4

Experience-based techniques use the tester's knowledge and experience. They can find defects that black-box and white-box techniques miss, so they complement those techniques (CTFL 4.1). Their effectiveness depends on the skill of whoever applies them.

Practice note for AI agents: your "experience" is generic knowledge. Ground error lists, charters and checklists in the test object's own defect and failure history when it is available, and label generic items as generic.

### 2.1 Error guessing and fault attacks — CTFL 4.4.1, FL-4.4.1

- Anticipate errors, defects and failures from knowledge of how the application behaved in the past, the errors developers tend to make and the defects they cause, and failures seen in similar applications.
- Typical areas: input (correct input rejected, parameters wrong or missing), output (wrong format or result), logic (missing cases, wrong operator), computation (wrong operand or calculation), interfaces (parameter mismatch, incompatible types), data (wrong initialisation, wrong type).
- Fault attack: build or obtain a list of the errors, defects and failures you consider possible, then design tests that identify the defects, expose them or provoke the failures. Build the list from experience, defect and failure data, or common knowledge of why software fails.
- Output: one test case per attack, tagged with the anticipated error, defect or failure. Practice note: give each list item a coverage item ID; error guessing has no recognised coverage measure, so report "error list items attacked ÷ items listed" as a count without a percentage, worded the same in the Summary and the coverage section.

### 2.2 Exploratory testing and test charters — CTFL 4.4.2, CTAL-TA 3.4.1, FL-4.4.2, TA-3.4.1

- Tests are designed, executed and evaluated at the same time while learning about the test object. Exploratory testing is useful when specifications are few or inadequate, under significant time pressure, and as a complement to more formal techniques; it can incorporate other techniques such as EP.
- Session-based testing structures it: a time-boxed session guided by a test charter, followed by a debriefing with interested stakeholders. The charter's test objectives serve as high-level test conditions; the session itself identifies and exercises the coverage items. Observations, questions, ideas and results are recorded on a session sheet.
- When preparing a charter, consider customer and requirement factors (client requirements, business use cases, quality requirements, user journey maps), product factors (functional flows, product goals, features, design, interfaces) and project management factors (time, purpose, effort, business value).
- The charter states the mission and context; it does not prescribe test suites. More prescriptive charters reduce the freedom to explore; stating what the system must never do helps lower the likelihood of reporting false-positive results.

**Test charter template** (mission format after Hendrickson; additional fields per CTAL-TA 3.4.1)

```markdown
### Charter CH-<n> — <short title>
- Mission: Explore <target: area, feature, risk, component, requirement>
  with <resources: test data, configurations, tools, heuristics, techniques>
  to discover <information: defect types, quality characteristic evaluations, standard violations>
- Test conditions / risks addressed: <CON-IDs, risk IDs>
- Time box: <duration>; tester: <name or role>; start: <date/time>
- Scope: <in scope>; out of scope: <what will not be tested>
- Entry criteria: <preconditions to start>
- Limitations: <what the product must never do>
- Test environment and data: <environment, data sources, tools>
- Historical information: <previous defects, open anomalies, past failure patterns>
- Constraints: <regulations, rules, standards>
- Session sheet: <link or section for notes, questions, ideas, defects>
```

### 2.3 Checklist-based testing — CTFL 4.4.3, CTAL-TA 3.4.2, FL-4.4.3, TA-3.4.2

- Design, implement and execute tests that cover the test conditions on a checklist. Checklists can be built from experience, knowledge of what matters to users, or understanding of why and how software fails; they support functional and non-functional testing.
- Each item is phrased as a question that can be checked separately and directly and answered "yes", "no" or "not applicable". Items must be specific, clear, unambiguous, relevant, consistent, actionable, measurable and maintainable, and carry a priority based on importance, impact and risk level.
- Leave out items that a tool can check automatically, items that belong in entry or exit criteria, and overly general items.
- Choose the format: a read-do checklist lists the major elements to consider (e.g. specific invalid inputs to try in an input field); a do-confirm checklist guides the thought process with test ideas for exploring further (e.g. "Are the results relevant?").
- Build it in three steps: fix scope, objectives and format; collect item sources (experienced people, defect taxonomies, documentation, risks, existing test cases and scenarios); group items into categories (functional area, user role, test level).
- Keep the checklist short, update it from defect analysis, retire items that no longer find defects and add items for new high-severity defects. A checklist is never final.
- High-level checklists give more variability between runs: potentially more coverage, less repeatability.

**Checklist template** (one table per category, with the category as its heading; or one table with an added Category column)

| Item | Question (yes / no / n.a.) | Priority | Traces to (test condition or risk; source) |
|---|---|---|---|
| CL-1 | Is ... ? | high | CON-n; defect history / taxonomy / B-n |
