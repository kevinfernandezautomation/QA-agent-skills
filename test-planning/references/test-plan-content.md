# Test plan content guide

Use this file in **Workflow Steps 1, 2, 4, 7 and 8** to decide what each section of the plan must say and how the content changes with plan type, test level, test type and lifecycle. Citations in brackets name the syllabus learning objective or section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

Sections: 1 Plan types · 2 Section-by-section guide · 3 Lifecycle adaptation · 4 Test levels · 5 Test types · 6 Typical test deliverables

---

## 1. Plan types (practice note)

| Plan type | Covers | Typical emphasis |
|---|---|---|
| Master test plan | The whole project or product across test levels | Approach, levels, shared environments, overall criteria, deviations from the test strategy |
| Level plan | One test level (component, integration, system, acceptance) | Level-specific objectives, entry and exit criteria, responsible team, test environment |
| Test type plan | One test type or quality characteristic, such as performance or security | Specialist skills, tools, environments, type-specific criteria |
| Release plan | One release across several iterations | Scope by risk, release-level exit criteria, regression and end-to-end testing, release readiness |
| Iteration plan | One iteration or sprint | Stories and their testability, test tasks, capacity, Definition of Done |

A lower-level plan refines the one above it and must not contradict it. Say which plan it refines.

## 2. Section-by-section guide

The typical content of a test plan is context of testing, assumptions and constraints, stakeholders, communication, a risk register, the test approach, and budget and schedule [FL-5.1.1]. The prompts below are practice notes that help to fill each section.

### Context of testing

- Test item(s) and version; what is new or changed.
- Test basis: which documents, user stories or models define expected behaviour.
- Scope: in, out, and the reason for each exclusion. An "out" item without a reason is an unrecorded risk.
- Test objectives: why testing is done here, for example finding defects, building confidence, providing information for a release decision, meeting a regulation.
- Test policy and test strategy that apply, and where the plan departs from them.

### Assumptions and constraints

- Assumption: something taken as true that nobody has confirmed (for example "test environment ready by the first milestone"). Add the effect if false.
- Constraint: a limit that is given (fixed date, budget, number of testers, licences, regulated data that cannot leave a zone).
- Review assumptions at every milestone. An assumption that was proven false becomes a risk or an issue.

### Stakeholders

- Role, responsibility, relevance to testing, need for training or hiring [FL-5.1.1].
- Include the people who accept results (business owners), who provide the environment, who fix defects, who approve the release and who operate the product.
- Stakeholders are interested in testing for different reasons: some want defects found, some want evidence for a decision, some want compliance proof [TM-1.2.1]. Note what each wants from the plan.

### Communication

- For each audience: form (meeting, board, written report, dashboard), frequency, owner, template [FL-5.1.1].
- Progress reporting inside the team is frequent and informal; completion reporting follows a template and happens once [FL-5.3.2]. Reference test-monitoring-and-reporting for report content.

### Risk register

- Product risks and project risks separately; level from likelihood and impact [FL-5.2.1, FL-5.2.2].
- For each risk the plan names a response: the test technique and coverage, the test type, review or static analysis, the choice of testers, or a contingency [FL-5.2.4].
- Link the risk IDs to the test levels and criteria that address them.

### Test approach

- Approach choices and reasons; test levels; test types; techniques (families); test deliverables; entry and exit criteria; independence of testing; metrics to collect; test data requirements; test environment requirements; deviations from the test policy and test strategy [FL-5.1.1].
- Independence of testing: say who tests relative to who builds (author, colleague, separate team, external team) and why this degree of independence fits the risk (practice note).
- Test data requirements: kind and volume, source (synthetic, anonymised, generated), refresh needs, and protection of personal data (practice note).
- Test environment requirements: components, configuration, versions, data, access, monitoring, who provides and maintains it, lead time (practice note).

### Budget and schedule

- Effort estimate with range and assumptions (from test-estimation), cost items other than effort (tools, licences, environments, training), milestones tied to entry and exit criteria, and the date of test completion activities (practice note).

## 3. Lifecycle adaptation

How the plan changes with the SDLC [TM-1.2.3, TM-1.2.4]:

| Aspect | Sequential or milestone-driven | Agile or iterative |
|---|---|---|
| Plan form | One detailed plan, revised at milestones | A light plan at release level plus a plan per iteration, revised often (practice note) |
| Test automation | Often built after the test design stabilises | Built in from the start, with emphasis on automated regression in continuous integration |
| Monitoring and reporting | Milestone-based reports, optional automated dashboards | Continuous reporting with live dashboards and daily status |
| Metrics | Traditional test metrics and defect management, such as execution and defect rates | Those plus iteration-tracking measures such as velocity and burndown |
| Entry and exit criteria | Per test level and phase | Definition of Ready and Definition of Done per story, plus release-level criteria [FL-5.1.3] |

Hybrid models combine the two: state which part follows which rhythm and where the interface between them is (for example, a fixed hardware milestone with iterative software development) [TM-1.2.3]. The test manager decides which of planning, monitoring and control gets more emphasis in the given project [TM-1.2.7].

## 4. Test levels (practice note, comparing levels as in TM-1.2.5)

| Level | Plan points that differ |
|---|---|
| Component and component integration | Mostly developers; automated; fast feedback; environment is the build or a test harness; exit often coverage and passed automated tests |
| System and system integration | Independent or dedicated testers; production-like environment; interfaces to other systems or simulators; exit on risk coverage and defect levels |
| Acceptance | Business users or customers take part; criteria agreed with them; environment and data close to production; exit is an acceptance decision |

## 5. Test types (practice note, comparing types as in TM-1.2.6)

- **Functional testing:** plan coverage of functional requirements or user stories against project objectives, monitor progress, and coordinate people and technical resources across all functional areas.
- **Non-functional testing:** plan benchmarks for performance and the activities that measure the system against them; plan compliance verification against non-functional standards such as security. These types usually need specialist skills, tools and environments with a lead time, so plan them early.
- **Change-related testing** (confirmation, regression): plan the regression test suite, how it is kept up to date and how much is automated.

## 6. Typical test deliverables (practice note)

Name the work products the plan promises and when each is due: test plan, test conditions and test cases, test data, test environment readiness note, test execution logs, defect reports, test progress reports, test completion report. Deliverables not needed in the context are not listed.
