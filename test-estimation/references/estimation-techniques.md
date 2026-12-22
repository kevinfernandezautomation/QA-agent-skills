# Estimation techniques: selection, formulas and procedures

Use this file in **Workflow Steps 3 and 4** to choose techniques from the data at hand and to apply each one correctly. Citations in brackets name the syllabus learning objective or section a statement is based on. Numbers in the illustrations are invented for demonstration. Content marked "(practice note)" goes beyond the syllabi.

Sections: 1 Choosing techniques · 2 Ratios · 3 Extrapolation · 4 Wideband Delphi and Planning Poker · 5 Three-point estimation · 6 Other approaches · 7 Calculation hygiene

---

## 1. Choosing techniques (practice note)

Two or more techniques are needed [CTEL-TM LO-6.2.1]. The four in the foundation syllabus split into two families: ratios and extrapolation are metrics-based, Wideband Delphi and three-point estimation are expert-based [FL-5.1.4].

| What you have | Good first technique | Pair it with |
|---|---|---|
| Effort figures of earlier, similar projects, and an estimate of development effort | Ratios | Three-point estimation on the main tasks |
| An iterative project with at least two finished iterations | Extrapolation | Planning Poker or three-point estimation for new kinds of work |
| No history, several experts available | Wideband Delphi (or Planning Poker) | Three-point estimation, a function-point basis, or a rough ratio from industry experience labelled as such |
| No history, one expert | Three-point estimation (single estimator, labelled) | A breakdown structure with a second pass by someone else |
| Size in function points known | Function-point basis | Ratios or three-point estimation |

Reject a technique visibly when its data is missing (for example, ratios without history) and say so.

## 2. Estimation based on ratios (FL-5.1.4)

Idea: figures from the organisation's own earlier projects give "standard" ratios for similar projects. The organisation's own history is usually the best source.

Procedure:
1. Choose earlier projects that are similar in product type, lifecycle, technology, team maturity and test scope.
2. For each, take the effort of the test activity set and the effort of the base activity (for example development) with the same boundaries as the new estimate.
3. Form the ratio. Practice note: add the test effort of all chosen projects and divide by the sum of their base effort, rather than averaging individual ratios; report the spread (lowest and highest project ratio).
4. Multiply the expected base effort of the new project by the ratio.

Illustration: earlier projects had a development-to-test effort ratio of 5:2. Development of the new project is expected to take 250 person-days, so test effort = 250 × 2 / 5 = 100 person-days. The spread of project ratios (4:2 to 6:2) gives a range of 83–125 person-days.

Watch for (practice note): a ratio from a different mix of test levels; a base estimate that itself is uncertain; changes in automation share; the ratio hides the influencing factors, so adjust it where the new project differs.

## 3. Extrapolation (FL-5.1.4)

Idea: measure as early as possible in the current project, then approximate the remaining effort by extrapolating those observations, usually with a mathematical model. It suits iterative lifecycles well.

Procedure:
1. Choose the measure that tracks test effort (effort per iteration, effort per test case, test cases run per day).
2. Collect the observations. The more observations, the better; two or three is the minimum for a model that is more than a guess (practice note).
3. Choose the model and state it: for example the average of the last three iterations, or a straight-line trend.
4. Apply the model to the remaining work and give a range from the minimum and maximum observation.

Illustration: effort in the last three iterations was 24, 30 and 27 person-hours. Average-of-last-three gives 27 person-hours for the next iteration; the observed spread gives a range of 24–30.

Second illustration (practice note): 120 of 400 planned test cases were run in 6 working days, 20 per day. The remaining 280 need 14 more working days at the same rate. Adjust for the expected rate of retests of failed tests and for work still to be designed.

Watch for: a change in team size or scope between observations; early observations that are atypical (set-up phases); extrapolating beyond the range of observed conditions.

## 4. Wideband Delphi and Planning Poker (FL-5.1.4)

Idea: iterative, expert-based estimation. Each expert estimates in isolation. The estimates are collected. Where an expert's estimate is outside the agreed boundaries, the experts discuss their current estimates. Each expert then estimates again in isolation. This repeats until consensus is reached. Planning Poker is a variant common in agile teams, in which estimates are made with cards bearing numbers that stand for the size of the effort.

Procedure (details are practice notes):
1. Prepare: task list with enough description for each task, assumptions, the unit, and the agreed boundary (for example "all estimates within 20 % of the median").
2. Brief the experts on the tasks and assumptions; answer questions.
3. Round 1: each expert writes down an estimate per task, without discussion.
4. Collect, show the estimates anonymously, and mark the tasks where an estimate lies outside the boundary.
5. Discuss only the marked tasks: the experts holding the lowest and highest values explain their assumptions. Record new assumptions and risks that surface.
6. Round 2 (and further): estimate again in isolation. Stop when all tasks are within the boundary or after a maximum of three or four rounds; then record the remaining spread rather than forcing agreement.
7. Take the median or the agreed value as the result, record the range.

Planning Poker specifics (practice note): one item at a time; all cards are revealed at the same moment; values come from a coarse scale, so large items are split before estimating.

When you are the only estimator: prepare steps 1 and 2 as session material and, if asked for a number, give a single-estimator three-point estimate and say it is not a Delphi result.

## 5. Three-point estimation (FL-5.1.4)

Idea: experts give three values per task: an optimistic one (a), a most likely one (m) and a pessimistic one (b). The estimate E weights these three values and takes their mean, with the most likely value counting four times as much. The widely used version has these formulas:

- E = (a + 4m + b) / 6
- SD = (b − a) / 6, a measure of the estimation error
- Result: E ± SD

Illustration: a = 4, m = 7, b = 16 person-hours. E = (4 + 28 + 16) / 6 = 8. SD = (16 − 4) / 6 = 2. The estimate is 8 ± 2 person-hours, that is 6 to 10.

Rules for the inputs (practice note): a ≤ m ≤ b; a must be a value the expert would be surprised to beat, and b a value the expert would be surprised to exceed; the values describe the same scope and conditions; record the reason for b (which risk makes it large).

Combining tasks (practice note, assumes the tasks are independent):
- Total E = sum of the task E values.
- Total SD = square root of the sum of the squared task SD values. It grows more slowly than the sum of the SDs.
- Illustration: tasks with (E, SD) = (8, 2), (12, 3) and (20, 4) give total E = 40 and SD = √(4 + 9 + 16) ≈ 5.4, so about 40 ± 5 person-hours. When tasks share a cause of delay (the same environment, the same defect-prone component), they are not independent, so take the wider sum of SDs (9) as the more cautious range.

## 6. Other approaches named in the expert syllabus (CTEL-TM 6.2.1)

These can serve as the second technique when you can find the data for them:

- **Brainstorming with the project team:** collect estimates, look for what they have in common, and discuss outliers so that all use the same assumptions.
- **Developer hours as a basis:** derive test hours from developer hours using historical data for similar projects in similar organisations (a ratio method).
- **Test point analysis:** a formal method that derives total test hours from size and other weighted factors; use only when you have its model and weights.
- **Historical heuristic:** a rule of thumb from the same or a similar organisation and project.
- **Work breakdown or product breakdown structure:** scope the work and estimate each element; also gives high-level schedules.
- **Function points:** use the size in function points (or a conversion from code size) to estimate the number of test cases, then estimate the time to create and to execute those test cases.

Illustration of the function-point basis (practice note): 120 function points × 1.5 test cases per function point = 180 test cases. At 1.0 person-hour to design and 0.5 person-hour to run each, and 1.3 runs on average because of retests: 180 × (1.0 + 0.5 × 1.3) = 297 person-hours.

## 7. Calculation hygiene (practice note)

- Write every formula with its numbers, then the result, then the unit.
- Recompute each result once, preferably by a different route (for example the total as sum of tasks and as top-down).
- Keep the unit constant. Convert person-days to person-hours with a stated hours-per-day value.
- Round only at the end. State the rounding.
- Never present a result with more precision than the inputs justify.
