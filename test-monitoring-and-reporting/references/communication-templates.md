# Audiences, templates and completion activities

Use this file in **Workflow Steps 6 to 8** to choose the audience, medium and level of detail, to write the progress report or dashboard, and to write the completion report and run the completion activities. Citations in brackets name the syllabus learning objective or section a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

Sections: 1 Audience matrix · 2 Media · 3 Progress report guidance · 4 Dashboard · 5 Completion report · 6 Completion activities · 7 Lifecycle differences

---

## 1. Audience matrix (practice note, based on FL-5.3.2 and TM-1.2.1)

Different audiences need different information, which sets the formality and the frequency of reporting [FL-5.3.2]. Stakeholders are interested in testing for different reasons [TM-1.2.1]. Ask who reads the report and what they decide with it.

| Audience | Usually wants to know | Emphasise | Detail | Frequency |
|---|---|---|---|---|
| Testers and developers in the team | What to test or fix next; blockers | Failing tests, blocked tests, defects by area, build status | High, informal | Daily or continuous |
| Test manager, team lead | Progress against plan, causes of deviation, needed actions | Metrics with trends, exit criteria, impediments, control proposals | High | Weekly or per iteration |
| Project or product manager | Will we meet the date and the scope? What decisions are needed? | Schedule status, risks, decisions needed, effort variance | Medium | Weekly |
| Business stakeholders, product owner | Is the product fit for use? Which risks remain? | Risk coverage, acceptance status, unresolved defects in business terms | Low to medium | Per milestone or iteration |
| Senior management, sponsors | Overall status, cost, release readiness | Status line, key numbers, top risks, decision | Low | Per milestone |
| Customers, auditors, regulators | Evidence of conformance | Traceability, coverage, deviations, formal completion report | Formal, per template | Once, at completion |

## 2. Media (FL-5.3.3)

Ways to communicate the status of testing: verbal exchange with team members and stakeholders; dashboards, for example from the build pipeline, task boards and burndown charts; electronic channels such as e-mail and chat; online documentation; formal test reports. Choose by audience, formality required and the organisation's rules; weekly reporting needs the right level and medium for the team and project [CTEL-TM LO-7.4.2]. When you can only produce text, supply the content in a form that can be pasted into the chosen medium (a table, a short message, a document).

## 3. Progress report guidance (FL-5.3.2)

Test progress reports (called test status reports in ISO/IEC/IEEE 29119-3) are produced regularly during monitoring and control and keep stakeholders informed. They contain:

1. **Testing period:** dates and the data cut-off time.
2. **Progress:** ahead of or behind schedule, with notable deviations and their cause.
3. **Impediments and workarounds:** what blocks testing, since when, who owns it, what is done meanwhile.
4. **Metrics:** those defined in the plan, with targets, previous values and trend.
5. **Risks:** new and changed risks in the period.
6. **Next period:** the testing planned.

Writing rules (practice note):
- First line: the overall status and the one thing the reader must decide or know.
- Show deviation from the plan in the same unit as the plan.
- Keep fact, interpretation and recommendation apart ("Fact: 62 of 80 run. Reading: execution is five days behind. Proposal: ...").
- Name an owner and a date for every action requested from the reader.
- Compare like with like: same definitions as in previous reports.
- Short for frequent, informal reports (a status line, a metric table, three bullet points); fuller for milestone reports.

A progress report must carry enough information for the reader to change the schedule, resources or test plan when the situation has deviated from the plan [FL-5.3.2].

## 4. Dashboard (CTEL-TM LO-7.4.1, layout is a practice note)

An effective dashboard is accurate, understandable and suited to its audience.

- Top row: overall status and the dates (data cut-off, next milestone).
- Second row: exit criteria with status and distance to threshold.
- Trend charts for the few metrics that carry the story: execution progress against plan, defects found against closed, open defects by severity.
- Breakdown by area, test level or risk level for the measures that hide a bad area in their average.
- Footer: metric definitions, data sources, cut-off, who to ask.
- Rules: label axes and units; start bar scales at zero; show the target; do not use colour as the only signal; limit to what fits one screen.

## 5. Completion report (FL-5.3.2, CTEL-TM 7.5.4)

Written at test completion, once a project, a test level or a test type has been finished and, ideally, its exit criteria are satisfied. It builds on the progress reports and other data, sums up one specific test activity (a test level, test cycle or iteration) and informs later testing. It follows a set template and is produced once. Contents:

1. **Test summary:** what was tested, in which versions and environments, what was not.
2. **Evaluation of testing and of product quality** against the objectives and exit criteria of the original test plan: each criterion with the final measure and verdict.
3. **Deviations from the plan:** differences in schedule, duration and effort, with reasons.
4. **Impediments and workarounds.**
5. **Metrics** drawn from the progress reports, with the final values. Finalised measures: tests executed against planned and their final status; test cycles used against planned; number and complexity of changes made and tested; schedule and budget adherence and variances; risk mitigation; effective testing time planned against actual [CTEL-TM 7.5.4].
6. **Unmitigated risks and defects not fixed:** each with its consequence in business terms.
7. **Lessons learned** relevant to testing.

At this point no new metrics are introduced; the metrics used here were planned and tracked throughout [CTEL-TM 7.5.4]. The evaluation of the exit criteria covers the whole project, so the report summarises the activities with a total-project view [CTEL-TM 7.5.4].

Release recommendation (practice note): state one of "criteria met", "criteria met except for the listed items, with accepted risk" or "criteria not met", then the facts behind it. The decision to release belongs to the stakeholders.

## 6. Completion activities (TM-1.1.3, CTAL-TM 1.1.3)

Test completion happens at milestones: end of a test level, end of an iteration, end of a project (or cancellation), a release, a maintenance release [FL-5.3]. Typical activities, with a checklist (practice note):

- [ ] Completion report created, approved and communicated to the relevant stakeholders. It draws on test plans, test results, progress reports, earlier completion reports and defect reports.
- [ ] Testware archived: the test cases and other items likely to be reused are made accessible and understandable; test results, test logs and reports are archived in the configuration management system.
- [ ] Testware handed over to those who will maintain or reuse it, with a list of known gaps.
- [ ] Open defects and unmitigated risks recorded with an owner.
- [ ] Test process and product evaluated; improvement actions identified, with owners.
- [ ] Lessons learned recorded in a place the next team will find.

## 7. Lifecycle differences (CTAL-TM 1.2.4)

| Aspect | Sequential | Agile |
|---|---|---|
| Reporting | Milestone-based, automated dashboards optional | Continuous, real-time dashboards and daily status updates |
| Metrics | Traditional test and defect metrics, such as test execution and defect rates | Those plus iteration-tracking metrics, such as team velocity and burndown charts |
| Completion | At the end of test levels and the project | At the end of each iteration and release, plus the project |

Iteration reviews and retrospectives are natural places for the completion information of an iteration (practice note).
