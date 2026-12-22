---
name: test-automation-architecture
description: Designs or reviews the architecture of a test automation solution. Maps the generic test automation architecture (interfaces to the SUT, project, test and configuration management; test generation, definition, execution and adaptation), defines framework layers (test scripts, business logic, core libraries), selects how tests are developed (structured, data-driven, keyword-driven, test-driven, behavior-driven), applies design patterns (facade, singleton, page object model, flow model), plans a pilot and deployment risks, sets maintainability rules, and places tests in pipelines. Use when asked to "design a test automation framework", "review our automation architecture", "how should we structure automated tests", "page object model", or "why is our automation hard to maintain". Does not decide whether to automate; that is test-automation-strategy.
metadata:
  title: "Test Automation Architecture"
  activity: "Test automation"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTAL-TAE v2.0"
  glossary: "ISTQB Glossary terminology"
  summary: "Designs or reviews a test automation architecture, from layers and patterns to the pilot, maintainability and pipeline integration."
---
# Test Automation Architecture

Design, or review, the technical structure of a test automation solution (TAS): which capabilities it provides, how the test automation framework (TAF) is layered, how test cases are developed, which design principles and patterns keep it maintainable, how it is piloted and deployed, and where it runs in pipelines. The result is a design that a test automation engineer can implement and that a reviewer can check against explicit rules.

Citations in square brackets name the learning objective whose syllabus section a statement rests on (TAE = CTAL-TAE). Statements marked "(practice note)" are practical guidance added beyond the syllabus.

## When to use

- A user asks to design a framework, structure automated tests, split code into layers, or choose between scripting approaches.
- Automation is hard to maintain, tests break on every SUT change, or the same steps and locators are repeated in many tests.
- A team needs a pilot plan and a list of deployment risks before committing to a solution.
- An existing automation code base or design must be reviewed against layering, pattern and maintainability rules.
- Automated tests must be placed in a pipeline, or testware needs a configuration management approach.

## When not to use

- The question is whether, what or how much to automate, or what it returns → use **test-automation-strategy** first.
- Automated tests exist and fail or behave unpredictably → use **flaky-test-analysis**.
- The need is the delivery pipeline as a whole, with quality gates, release strategies and manual balance → use **continuous-testing**.
- Writing the automation code itself is implementation and out of scope; this skill stops at the design and its review.

## Inputs

Required: the SUT (or product) and what is to be automated.

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Strategy, objectives and scope (for example from test-automation-strategy) | Steps 1, 4, 6 | Assume regression automation of the main workflows; state the objective |
| Functional, non-functional and technical requirements of the SUT; its interfaces | Steps 1, 2, 8 | Infer from the description; assume UI and service interfaces both exist |
| Test levels and test types to automate | Steps 2, 8 | Assume component, API and a few end-to-end flows |
| Team skills, programming languages | Steps 4, 5 | Assume the language of the SUT developers |
| Existing tools, repositories, pipelines, environments | Steps 1, 6, 8 | Assume a version control system and a build pipeline exist |
| Existing automation code or design (review mode) | Steps 3–8 | Treat the task as new design |

Never stall on missing information (practice note). Record each gap as an assumption (A-n) with its impact and continue. Raise an open question (Q-n) only where the answer could change a layer boundary, a tool-dependent decision or a pipeline stage.

Mode (practice note): in design mode produce the decisions; in review mode apply the same steps as a checklist to what exists, and report each deviation as a finding with its effect and a fix. If you can run code, build a thin end-to-end slice (one test through every layer, executed in the pipeline) and use a script or static analyser to check layer dependencies; if you can only read or design, deliver text diagrams and interface descriptions and mark the design as not yet exercised.

## Workflow

### 1. Gather requirements and constraints

- List the functional, non-functional and technical requirements of the SUT and the tools that exist or are needed [TAE-3.1.2]. A TAS is built from commercial or open-source tools, possibly with SUT-specific adaptors.
- Capture what the architecture must address [TAE-3.1.2]: selection of tools and tool-specific libraries; plugins or components to develop; connectivity and interface needs (firewalls, databases, addresses and connections, mocks and stubs, message queues, protocols); connection to test management and defect management tools; version control and repositories.
- Note which test levels, test types, platforms and roles the design must serve (practice note).

### 2. Map the generic architecture and decide the capabilities

- Use the generic test automation architecture (gTAA) as a checklist [TAE-3.1.1]. Four interfaces: the SUT interface (connection between the SUT and the TAF), the project management interface (progress of the automation development), the test management interface (mapping between test case definitions and automated tests), and the configuration management interface (pipelines, environments, testware).
- For each of the four capabilities decide whether it is needed, which tool or library provides it, and what must be built [TAE-3.1.1]: test generation (automated design of test cases from a test model; optional), test definition (defining and implementing tests and suites, separate from the SUT and tools, with test data, test cases and test libraries), test execution (running tests, with logging and reporting), test adaptation (adaptors for APIs, protocols and services of the SUT).
- Record the answers in the capability table (see references/capabilities-and-layers.md).

### 3. Define the framework layers

- Define the TAF as the foundation: it usually holds a test harness (test runner), test libraries, test scripts and test suites [TAE-3.1.3].
- Use three layers and keep the number of layers low, since a layer per purpose complicates the design [TAE-3.1.3]:
    - test scripts: the repository of test cases and suite annotations; calls only the business logic layer (test steps, user flows, API calls) and never the core libraries directly;
    - business logic: all SUT-dependent libraries; they extend the core library classes or use their facades and configure the TAF to run against the SUT;
    - core libraries: everything independent of any SUT, reusable in any project on the same development stack.
- Plan scaling [TAE-3.1.3]: several TAFs, for one project or for different projects, can sit on the same core libraries.
- Write the dependency rule down (scripts, then business logic, then core libraries, never upwards or skipping a layer) so it can be checked [TAE-3.1.3].

### 4. Choose how test cases are developed

- Compare the approaches [TAE-3.1.4]: capture and playback, linear scripting, structured scripting, test-driven development, data-driven testing, keyword-driven testing, behavior-driven development. Details, benefits and drawbacks are in references/approaches-patterns-and-maintainability.md.
- Choose by team skills, expected rate of SUT change, scope and who should be able to specify tests (practice note). Capture and playback and linear scripting suit only a small, rarely changing scope and are hard to maintain [TAE-3.1.4]; structured scripting separates business logic from scripts; data-driven builds on it; keyword-driven often builds on data-driven [TAE-3.1.4].
- Combinations are normal. Name the primary approach per test level and say why (practice note).

### 5. Apply design principles and design patterns

- Treat test automation as software development: apply the four object-oriented principles (encapsulation, abstraction, inheritance, polymorphism) and the SOLID principles (single responsibility, open-closed, Liskov substitution, interface substitution, dependency inversion) [TAE-3.1.5].
- Apply the patterns that matter most [TAE-3.1.5]: facade (expose only what testers need), singleton (one driver communicates with the SUT), page object model (a page model class holds the locators, so a SUT change is fixed in one place) and flow model (an additional facade over the page objects holding the user actions, so steps are reused in many scripts).
- Place each pattern in a layer and name the classes or modules concerned (practice note). Avoid abstraction that hides what the test does; that makes debugging hard (practice note).

### 6. Plan the pilot and the deployment risks

- Define the scope of validation of the pilot; it should be short but its outcome steers the project [TAE-4.1.1]. Evaluate the programming languages, tools, test levels, selected test cases and development approach, build more than one prototype to show pros and cons, set a timeline and check progress regularly [TAE-4.1.1].
- Integrate the pilot into the pipeline early to expose problems in the SUT, the TAS or tool integration [TAE-4.1.1]. Also evaluate team knowledge, team structure, licensing and organisational rules, and the planned test types and levels [TAE-4.1.1].
- End the pilot with an evaluation by the engineers and test managers and a decision to proceed, change or stop [TAE-4.1.1].
- Analyse deployment risks and mitigations [TAE-4.2.1]: firewall openings, resource use (CPU, memory), network reliability, device readiness (power, battery, network, SUT access); technical risks in packaging, logging, test structuring and updating. See references/pilot-deployment-and-pipelines.md.

### 7. Design for maintainability

- Set coding rules [TAE-4.3.1]: common naming conventions, a logical project structure, no hard-coded values (use data-driven testing and constants), few parameters per method, short methods, logging, design patterns where they pay off, a focus on testability.
- Require static analysis and code formatters for the automation code, and an agreed branching strategy in version control (branches for features, releases and fixes) [TAE-4.3.1].
- Make the rules checkable: put them in the build as analyser rules or review checklist items (practice note).

### 8. Integrate with pipelines, configuration management and APIs

- Place automated tests in the pipeline by level [TAE-5.1.1]: configuration checks of the TAF during its own build, component tests in the build step as quality gates, component integration tests alongside them, system integration tests as quality gates of delivery, system tests as the last gate of deployment. Decide whether system-level tests run inside the deployment phase (can fail and roll back the deployment; a rerun needs a redeployment) or in a separate pipeline triggered by a successful deployment (flexible suites; no gate, rollback is manual, so add a few deployment checks) [TAE-5.1.1].
- Plan periodic runs: nightly regression and periodic non-functional tests [TAE-5.1.1].
- Define configuration management of the testware [TAE-5.1.2]: environment configuration, test data, test suites and cases. Choose how releases map to tests: a feature toggle configuration per release or environment, or testware released with the SUT version via tags or branches.
- For API automation record the dependencies [TAE-5.1.3]: connections and relations between APIs, API documentation as a baseline (parameters, headers, request and response types); consider contract testing, consumer-driven or provider-driven, to find interface defects early.

### 9. Review the design and record the decisions

- Walk through the review checklist in references/pilot-deployment-and-pipelines.md (design mode: self-review; review mode: findings).
- Record each decision with its alternatives and reason (practice note) so that the design can be revisited when the SUT or team changes.
- Produce the output below.

## Output format

One markdown document per TAS.

```markdown
# Test automation architecture — <SUT / TAS> (<design | review>)

## Summary
- Objective and scope: <levels, test types, platforms>
- Key decisions: <layers, primary approach per level, patterns, pipeline placement>
- Pilot: <scope, duration, success criteria>
- Top risks: <3 items>
- Findings (review mode): <n critical / n major / n minor>
- Status: draft; not yet exercised unless stated

## 1. Requirements and constraints
<functional, non-functional, technical requirements; tools; interfaces and connectivity>

## 2. Architecture overview
| Capability / interface | Needed | Provided by | Notes |
|---|---|---|---|

## 3. Framework layers
<layer table: purpose, contents, may call, must not call; dependency rule; scaling>

## 4. Test case development approach
<approach per test level, reason, who can specify tests>

## 5. Principles and patterns
| Pattern or principle | Layer | Where applied | Reason |
|---|---|---|---|

## 6. Pilot and deployment risks
<pilot plan; risk table with mitigation and owner>

## 7. Maintainability rules
<coding rules, static analysis, branching>

## 8. Pipeline, configuration management and API dependencies
| Test level | Pipeline stage | Gate (yes/no) | Trigger |
|---|---|---|---|

## 9. Decisions and findings
| ID | Decision or finding | Alternatives / effect | Severity (review mode) |
|---|---|---|---|

## Assumptions & open questions
- **A-1**: <assumption>. Impact: <...>
- **Q-1** (confirms A-1): <question>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] All four gTAA interfaces and four capabilities are addressed, each with "needed or not" and a provider.
- [ ] Layers are few, each has a purpose, and the dependency rule is stated and checkable; test scripts never call core libraries directly.
- [ ] The core libraries contain nothing that depends on one SUT.
- [ ] Every test level has a development approach with a reason; no approach is chosen only because it is popular.
- [ ] Each pattern is placed in a layer; locators and SUT-specific steps exist in one place only.
- [ ] The pilot has scope, alternatives, a timeline, pipeline integration and a decision at the end.
- [ ] Deployment risks cover firewall, resources, network, packaging, logging, test structuring and updating, each with a mitigation.
- [ ] Maintainability rules are enforceable (static analysis, formatting, branching) and no value that changes per environment is hard-coded.
- [ ] Every test level maps to a pipeline stage with a stated gate or no-gate decision; configuration of environments, data and suites is under version control.
- [ ] No product or tool name appears; descriptions use "the test runner", "the UI driver" and similar.
- [ ] After the title line the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Requirements and constraints | CTAL-TAE 3.1.2 | TAE-3.1.2 |
| 2 Generic architecture and capabilities | CTAL-TAE 3.1.1 | TAE-3.1.1 |
| 3 Framework layers | CTAL-TAE 3.1.3 | TAE-3.1.3 |
| 4 Development approaches | CTAL-TAE 3.1.4 | TAE-3.1.4 |
| 5 Principles and patterns | CTAL-TAE 3.1.5 | TAE-3.1.5 |
| 6 Pilot and deployment risks | CTAL-TAE 4.1.1, 4.2.1 | TAE-4.1.1, TAE-4.2.1 |
| 7 Maintainability | CTAL-TAE 4.3.1 | TAE-4.3.1 |
| 8 Pipelines, configuration management, API dependencies | CTAL-TAE 5.1.1, 5.1.2, 5.1.3 | TAE-5.1.1, TAE-5.1.2, TAE-5.1.3 |
| 9 Review and decisions | CTAL-TAE 3.1.1–3.1.5, 4.3.1 | TAE-3.1.1, TAE-3.1.3, TAE-3.1.5, TAE-4.3.1 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **test-automation-strategy**: use it before this skill to decide what to automate, the return on investment and the resources.
- **continuous-testing**: use it for the wider pipeline, quality gates, release strategies and the balance between automated and manual work.
- **flaky-test-analysis**: use it when automated tests built on this design fail or give unstable results.
- **test-driven-development**: use it when the chosen approach is test-first development at component level.
- **bdd-scenarios**: use it when the chosen approach is behavior-driven development with scenarios written with the team.

## References

Read a reference only at the step named.

| File | Read when |
|---|---|
| references/capabilities-and-layers.md | Steps 2 and 3: gTAA interfaces and capabilities table, layer responsibilities, dependency rule, scaling and a capability worksheet. |
| references/approaches-patterns-and-maintainability.md | Steps 4, 5 and 7: development approaches compared, principles and patterns with a neutral example, clean code and maintainability checklist. |
| references/pilot-deployment-and-pipelines.md | Steps 6, 8 and 9: pilot plan, deployment risks and logging levels, pipeline placement, configuration management, API dependencies, review checklist. |
