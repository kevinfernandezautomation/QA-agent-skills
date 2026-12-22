---
name: agile-test-strategy
description: Defines or reviews the test strategy and test approach for an agile team or several agile teams working together. Covers whole-team quality ownership and quality assistance, a project test strategy built on the testing quadrants, the effect of domain criticality, delivery frequency, culture and production feedback, test automation and DevOps practices, planning, monitoring and coverage reporting in iterations, an organizational test strategy, scaling across teams of teams and specialized service teams, and test process improvement through retrospectives and experiments. Use when asked for an "agile test strategy", "test approach for our scrum team", "who owns quality in the team", "quality assistance", "testing quadrants for our product", "test strategy for many teams", "testing in DevOps" or "how do we improve our testing process". Does not write a project test plan.
metadata:
  title: "Agile Test Strategy"
  activity: "Agile & DevOps"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CTAL-AT v2.0; ISTQB CT-ATLaS v2.0"
  glossary: "ISTQB Glossary terminology"
  summary: "Defines or reviews how testing works in agile teams and teams of teams: quality ownership, quadrants, automation, scaling and improvement."
---
# Agile Test Strategy

Define how testing works in an agile team, or across several agile teams: who owns quality, which tests happen when and why, where automation and production feedback fit, how progress and coverage are reported, how teams coordinate, and how the strategy keeps improving. The result is a lightweight, living strategy that teams can use, not a heavy document [ATLAS-4.1.2].

Citations in brackets such as [AT-3.1.2] or [ATLAS-4.1.2] name the syllabus learning objective a statement is based on; [CTAL-AT 3.1.2] names a section. Statements marked "(practice note)" are practical guidance added beyond the syllabi.

## When to use

- A team or organisation moving to, or already working in, agile or DevOps asks for a test strategy or test approach, or for a review of the current one.
- The question is who owns quality, what testers do in a team that shares quality ownership, or how to apply quality assistance [ATLAS-1.1.1].
- The test strategy must be outlined with the testing quadrants for a product [AT-3.1.2].
- Several teams, agile and non-agile, need a consistent, lightweight organisational strategy and a way to coordinate testing [ATLAS-4.1.2, ATLAS-5.1.2].
- Test process improvement measures must be chosen from metrics, or improvement must be organised through retrospectives and experiments [AT-3.4.1, AT-3.4.2].

## When not to use

- A plan for one project, release or iteration (scope, schedule, entry and exit criteria) → use **test-planning**.
- Metrics and reports for a running iteration → use **test-monitoring-and-reporting**.
- The automation approach in detail (what to automate, architecture, tools) → use **test-automation-strategy**; continuous pipelines → **continuous-testing**.
- Rating product risks → use **risk-based-testing**.
- Tailoring a strategy to a regulated or safety-critical domain beyond what the context factors allow here: involve the experts of that domain (practice note).

## Inputs

Minimum: a description of the product, the teams and how work is delivered. Use everything else that is available:

| Input | Used in | If missing — record an assumption and continue (practice note) |
|---|---|---|
| Domain, business criticality, legal or safety demands | Step 2 | Assume moderate criticality and state it |
| Team structure: number of teams, composition, where testers sit, roles | Step 2, 3, 7 | Assume cross-functional teams of equal size with testers inside the teams |
| Delivery rhythm: iteration length, release frequency, pipeline maturity, production observability | Step 2, 5 | Assume iterations of a fixed length and a release at the end of each |
| Current test practices: levels, automation, exploratory testing, regression | Step 4, 8 | Treat the current state as unknown; recommend a baseline assessment |
| Existing strategies, Definition of Ready and Done, quality goals | Step 1, 6 | Create the minimum elements in Step 6 |
| Business and technical strategy of the organisation | Step 1, 8 | State the goals you assume |
| Metrics, retrospective outcomes, known pain points | Step 8 | Ask for them; start from a baseline assessment |
| Scale: framework used, non-agile teams, dependencies | Step 7 | Treat as one team and say so |

Never stall (practice note). Record each gap as an assumption (A-n) with its effect and continue. Do not invent team names, tools or past results. If you can read a board, repository or pipeline configuration, use them to describe what exists and cite the source; otherwise ask the team to confirm the current state. This skill designs the strategy; it does not run tests.

## Workflow

### 1. Fix the scope and level of the strategy

- Decide whether the strategy is for a team (operational level), a product with several teams (product level) or the whole organisation. Test strategies exist at organisational, product and operational levels [ATLAS-4.1.2, ATLAS-4.2.1]. State which level this output is for and how it links to the others.
- Collect existing strategies, Definitions of Done and quality goals, and reuse what works. Traditional approaches such as consultative, regression-averse and model-based ones can still inspire an agile strategy [ATLAS-4.1.2].
- State the business and technical goals that testing must support, because testing is assessed by its contribution to the whole product development, not in isolation [ATLAS-4.1.2, ATLAS-4.1.3].
- When reviewing an existing strategy, read it first and judge it with the steps below, noting gaps.

### 2. Analyse the context factors

- Record, for each factor, what you found and what it means for the strategy (details in references/quadrant-strategy-map.md) [CTAL-AT 3.1.2]:
    - domain complexity and business criticality, the foundation of the strategy;
    - organisational structure and team composition;
    - delivery frequency and release strategy;
    - culture, in particular how much it values learning and experimentation;
    - customer feedback mechanisms and production observability.
- Domains with legal or safety implications put more weight on the quadrants that provide traceable, structured evidence of compliance and coverage (Q2 and Q4) [CTAL-AT 3.1.2].

### 3. Set quality ownership and the quality assistance model

- Describe quality assistance as an approach to quality and test management [ATLAS-1.1.1]: the whole team owns quality, and testing and quality specialists support the team instead of acting as a final gate (practice note). Name the skills this needs: change leadership, quality coaching, facilitation and training [ATLAS-1.2.1].
- Compare formal testing with holistic testing, their benefits and drawbacks, and decide the mix for this context [AT-1.3.1].
- With strong whole-team ownership, experience-based techniques such as exploratory testing are applied continuously and built into development instead of being left to the end of an iteration. They happen only if they are explicitly planned and supported [CTAL-AT 3.1.2].
- Fill the responsibility table (references/quality-ownership-and-scaling.md): for each quality activity, who does it, who helps, who is informed.

### 4. Build the strategy on the testing quadrants

- The context factors steer which techniques, levels, approaches and test types go into which quadrant [CTAL-AT 3.1.2]. For each quadrant list the tests, the techniques, who does them, when, and whether they are automated; use the model in references/quadrant-strategy-map.md.
- Separate what is done during an iteration from what is done after it, and say why [AT-1.1.1]. Decide when end-to-end testing is performed [AT-1.2.1]. Choose the regression approach and give the reason [AT-1.4.1].
- Balance the quadrants: Q1 and Q2 mainly give repeatability and confidence; Q3 and Q4 foster innovation and learning [CTAL-AT 3.1.2].
- Record the techniques per quadrant. Exploratory testing and user acceptance testing belong to Q3 and simulations to Q2 [CTAL-AT 3.1.2]; structured techniques such as state transition and decision table testing support the repeatable, traceable work of Q1 and Q2 (practice note).
- Outline the project test strategy with the quadrants as the structure [AT-3.1.2].

### 5. Position automation, DevOps practices and production feedback

- Decide which tests run in the pipeline, at which stage, with which fast feedback target (practice note). Name the DevOps practices the strategy relies on and why each one is included [ATLAS-4.1.1]. Typical ones (practice note): continuous integration and delivery with automated tests, environments created on demand, monitoring in production, small frequent releases.
- Extend testing beyond delivery where the context allows: A/B experiments, telemetry on customer usage and analysis of failure patterns carry Q3 and Q4 into production and give short feedback loops on business value and fault tolerance [CTAL-AT 3.1.2]. Add the safeguards production use needs (practice note): consent and data protection, limits on exposure, rollback.
- Detailed automation design is for test-automation-strategy.

### 6. Define planning, monitoring, coverage reporting and the quality minimum

- Say how testing takes part in planning [AT-3.1.1], how monitoring and control work in the iteration [AT-3.2.1], and which types of coverage are used for reporting [AT-3.3.1]. Keep it short; test-monitoring-and-reporting supplies the report content.
- Define the quality elements that every team includes in its Definition of Ready and Definition of Done as a minimum. The organisational strategy may fix a minimum set of quality elements that every team puts in its Definition of Done [ATLAS-4.1.2].
- Keep the strategy lightweight, easy to use and "living": reviewed when it stops fitting [ATLAS-4.1.2].

### 7. Scale across teams of teams

- Name the testing challenges specific to agile at scale [ATLAS-5.1.1] and the practices that coordinate test efforts across agile and non-agile teams [ATLAS-5.1.2].
- Decide which test activities stream-aligned teams do and which a specialised service group does. Typical service work: refactoring a test automation framework, integrating tests into CI/CD, managing test infrastructure and tools, end-to-end and non-functional testing [ATLAS-5.1.5, CT-ATLaS 4.2.1]. Use quality assistance to structure difficult test activities so that they fit business agility [ATLAS-5.1.4].
- Place the agile test leadership in the scaling framework in use [ATLAS-4.2.1], at the operational, product and organisational level, and avoid command-and-control behaviour that undermines self-organising teams [CT-ATLaS 4.2.2].
- Define test and flow metrics that give stakeholders transparency [ATLAS-5.1.3]. Develop the organisational strategy with the stakeholders in a community of practice [CT-ATLaS 4.1.2].

### 8. Validate alignment and organise improvement

- Use assessment techniques to check that testing matches business and technical needs [ATLAS-4.1.3]. Start with a baseline assessment of collaboration, feedback loops and continuous integration, then improve in small steps [CTAL-AT 3.4.2].
- Choose improvement measures from the metrics you have [AT-3.4.1] (selection table in references/assessment-and-improvement.md). Run test-specific retrospectives and small experiments, strengthen CI/CD feedback loops, and use metrics with care: they help a team understand its own effectiveness and are not for ranking teams [AT-3.4.2].
- Treat each improvement as a hypothesis tested through action and learning, and take sociotechnical factors and resistance to change into account [AT-3.4.2].
- Revisit the strategy regularly, for example from retrospective outcomes; the more continuous the delivery, the more often [CTAL-AT 3.1.2].

### 9. Assemble the strategy and keep it usable

- Write the output below in a few pages. Link to detail instead of copying it.
- Check it with the team members who must apply it, and agree the first review date (practice note).

## Output format

One Markdown document per strategy.

```markdown
# Agile test strategy — <team, product or organisation> (<operational / product / organisational>)

## Summary
- Scope and level: <...>
- Quality ownership model in one line: <...>
- Quadrant mix and biggest change from today: <...>
- Automation and pipeline position: <...>
- Scaling model: <not applicable / ...>
- Top improvement hypotheses: <up to three>
- Status: draft for the team to agree; <n> assumptions; <n> open questions (<n> blocking)

## 1. Scope, goals and context
| Factor | Finding | Consequence for the strategy |
|---|---|---|

## 2. Quality ownership and quality assistance
| Activity | Does it | Helps | Informed |
|---|---|---|---|

## 3. Quadrant map
| Quadrant | Tests, levels, techniques | When (during / after iteration) | Who | Automated or manual | Evidence |
|---|---|---|---|---|---|

## 4. Automation, DevOps practices and production feedback
## 5. Planning, monitoring and coverage reporting
## 6. Quality minimum for Definition of Ready and Definition of Done
## 7. Scaling across teams
<only if more than one team: coordination practices, service group scope, metrics for transparency>

## 8. Assessment and improvement
| Hypothesis | Evidence or metric | Experiment | Owner | Review date |
|---|---|---|---|---|

## 9. Review triggers

## Assumptions & open questions
- **A-1**: <assumption>. Why: <gap>. Affects: <section>. Blocking: no
- **Q-1** (confirms A-1): <question>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] The level (operational, product, organisational) is stated and the document stays at that level.
- [ ] Every context factor has a finding and a stated consequence.
- [ ] Quality ownership is explicit: each quality activity has a doer, helpers and an informed party; quality assistance skills are named.
- [ ] Every quadrant has tests assigned, with timing (during or after the iteration), responsible roles and automation level, or a reason why it is empty.
- [ ] The balance between Q1/Q2 and Q3/Q4 is justified; legal or safety demands are reflected.
- [ ] A regression approach, the timing of end-to-end testing and the position of automation in the pipeline are decided with reasons.
- [ ] A minimum set of quality elements for Definition of Ready and Definition of Done is given.
- [ ] Where several teams are involved, the split between stream-aligned teams and service teams, the coordination practices and the transparency metrics are defined; no command-and-control mechanisms are introduced.
- [ ] Improvement items are phrased as hypotheses with a measure and a review date; metrics are not used to compare teams.
- [ ] The strategy is short and says when it will be reviewed.
- [ ] After the title line, the first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 Scope and level | CTAL-AT 3.1.2; CT-ATLaS 4.1.2, 4.2.1 | ATLAS-4.1.2, ATLAS-4.1.3 |
| 2 Context factors | CTAL-AT 3.1.2 | AT-3.1.2 |
| 3 Quality ownership, quality assistance | CT-ATLaS 1.1, 1.2; CTAL-AT 1.3, 3.1.2 | ATLAS-1.1.1, ATLAS-1.2.1, AT-1.3.1 |
| 4 Quadrants, regression, end-to-end | CTAL-AT 1.1, 1.2, 1.4, 3.1.2 | AT-1.1.1, AT-1.2.1, AT-1.4.1, AT-3.1.2 |
| 5 Automation, DevOps, production feedback | CT-ATLaS 4.1; CTAL-AT 3.1.2 | ATLAS-4.1.1, AT-3.1.2 |
| 6 Planning, monitoring, coverage, quality minimum | CTAL-AT 3.1.1, 3.2.1, 3.3.1; CT-ATLaS 4.1.2 | AT-3.1.1, AT-3.2.1, AT-3.3.1, ATLAS-4.1.2 |
| 7 Scaling | CT-ATLaS 4.2.1, 4.2.2, 5.1 | ATLAS-4.2.1, ATLAS-5.1.1, ATLAS-5.1.2, ATLAS-5.1.3, ATLAS-5.1.4, ATLAS-5.1.5 |
| 8 Alignment and improvement | CT-ATLaS 4.1.3; CTAL-AT 3.4.1, 3.4.2 | ATLAS-4.1.3, AT-3.4.1, AT-3.4.2 |
| 9 Assemble | CT-ATLaS 4.1.2 | ATLAS-4.1.2 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **test-planning**: use it for the plan of one project, release or iteration that applies this strategy (scope, schedule, entry and exit criteria).
- **test-monitoring-and-reporting**: use it to define and produce the metrics and reports that this strategy calls for.
- **test-automation-strategy**: use it to decide in detail what to automate, at which level and with which architecture.
- **continuous-testing**: use it to design the test stages and feedback of the delivery pipeline.
- **risk-based-testing**: use it to rate risks that decide where the quadrants need more weight.

## References

Read a file only at the step named.

| File | Read when |
|---|---|
| references/quadrant-strategy-map.md | Steps 2, 4 and 5: context factors and their consequences, the quadrant model with typical tests, balancing and production feedback. |
| references/quality-ownership-and-scaling.md | Steps 3, 6 and 7: quality assistance, responsibility table, organisational strategy, Definition of Done minimum, teams of teams, service groups, transparency metrics. |
| references/assessment-and-improvement.md | Step 8: baseline assessment, test-specific retrospectives, experiments, choosing improvement measures from metrics. |
