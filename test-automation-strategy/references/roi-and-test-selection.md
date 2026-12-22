# ROI model and test selection

Read this at Steps 3 and 5 of the workflow. It gives the time-based return-on-investment model, a worked example, sensitivity checks, and the questions used to decide which tests to automate. Citations in square brackets name the learning objective a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

## 1. The model

The syllabus defines ROI as savings divided by investment, expressed in time units rather than money; if only costs are known, convert them to time with a rate that fits the project, and if you want money, multiply the time of manual testers and engineers by their labour costs [TAS-5.1.1].

ROI = savings / investment

The reason automation saves anything is that the same tests run in far less time than manually, so they can also run more often [TAS-5.1.1].

Inputs for the savings side [TAS-5.1.1]:

- time to run one test case manually
- time to run one automated test case
- number of test cases
- number of test runs

Inputs for the investment side [TAS-5.1.1]:

- time to set up test automation
- average time to develop an automated test script
- number of automated test scripts implemented
- average maintenance time of one automated test script
- time to run an automated test script
- percentage of automated scripts that fail
- number of test cases defined
- number of test runs

A concrete form of the formulas (practice note). Let n be the number of tests automated, N the number of runs, and:

| Symbol | Meaning |
|---|---|
| t_man | manual execution time of one test |
| t_run | automated execution time of one test (count only human time if runs are unattended, and say so) |
| t_dev | average development time of one script |
| t_set | one-off setup time of the automation (tools, environment, framework) |
| t_mnt | average maintenance time per script per run |
| p_fail | share of automated scripts that fail per run |
| t_ana | time to analyse one failed script (an assumption you state; the syllabus lists the failure share as an input but not this time) |

- Savings(N) = n × t_man × N
- Investment(N) = t_set + n × t_dev + N × (n × t_run + n × t_mnt + n × p_fail × t_ana)
- ROI(N) = Savings(N) / Investment(N)
- Turning point = smallest N for which Savings(N) is at least Investment(N), that is ROI(N) at least 1. The syllabus shows the turning point on a graph by sprint; the exact threshold used here is a practice note, so state it next to the result.

For Agile projects forecast by sprint: put the number of runs per sprint in N and read off the sprint in which automation has repaid its investment [TAS-5.1.1].

Two rules from the syllabus [TAS-5.1.1]:

- If the planned project duration is shorter than the turning point, introducing automation is not worth it; manual execution saves time and effort.
- Because execution time dominates the investment, placing tests at the right level of the test pyramid cuts that time and improves the return.

## 2. Worked example (neutral figures)

A suite of 100 tests, each taking 10 minutes manually. Each automated test runs in 0.5 minutes. Developing one script takes 60 minutes. Setup takes 1,200 minutes. Maintenance averages 1 minute per script per run. Five per cent of scripts fail per run and each failure takes 15 minutes to analyse.

| Item | Calculation | Result |
|---|---|---|
| Savings per run | 100 × 10 | 1,000 min |
| Fixed investment | 1,200 + 100 × 60 | 7,200 min |
| Investment per run | 100 × 0.5 + 100 × 1 + 100 × 0.05 × 15 | 225 min |
| Run 9 | savings 9,000 against investment 7,200 + 9 × 225 = 9,225 | ROI 0.98 |
| Run 10 | savings 10,000 against investment 7,200 + 10 × 225 = 9,450 | ROI 1.06 (turning point) |
| Run 20 | savings 20,000 against investment 11,700 | ROI 1.71 |

Reading: with one run per sprint this suite repays in the tenth sprint. A project of six sprints should keep these tests manual; a product with a nightly run repays after about ten nights.

## 3. Sensitivity and honesty checks (practice note)

1. Mark every input as given (measured), estimated or assumed. Do not show an ROI to two decimals on assumed inputs; show a range.
2. Recompute with development time per script and number of runs each 50% lower and 50% higher. If the recommendation flips, say which input it depends on and propose measuring it in a pilot.
3. Add the cost of the transition period, when manual and automated testing run in parallel [TAS-6.1.1].
4. Check which tests are in the n. Flaky or hard-to-maintain tests inflate t_mnt and p_fail; see flaky-test-analysis for measuring those.
5. If you can read past pipeline or test management data, replace estimates with measured durations, failure rates and run counts.
6. Report non-time benefits separately and do not convert them into ROI: tests that cannot be done manually, earlier feedback, consistency across cycles [TAE-1.1.1].

## 4. Suitability questions for each candidate test

Ask all of these [TAS-3.3.1]; the answer set, not a single answer, drives the decision.

| Question | Why it matters |
|---|---|
| Can it be implemented technically with the available interfaces and tools? | Blocks everything else if no |
| Are there technical challenges that would delay delivery? Is the team ready and trained? | Feasibility and schedule |
| Does the coding effort pay back (see the model above)? | Return |
| Is there value in running it frequently? | Frequent runs create the savings |
| Is it functional or non-functional, and in which suite (smoke, regression, confirmation)? | Decides placement and run frequency |
| Is it repeatable with the same result? | Unrepeatable tests cannot be trusted |
| Is it easy to maintain when the SUT changes? | Maintenance eats the return |
| Does it cover a frequently used business workflow? | Business value |
| Does it overlap with other tests so steps and data can be reused? | Reuse lowers the cost |

Decision rule (practice note):

- Automate now: feasible, repeatable, run often, and the return is adequate.
- Automate later: valuable but blocked by a missing interface, data, environment or skill; record the blocker as a backlog item.
- Keep manual: subjective or human-judgement checks, rarely run tests, tests that change with every release.

## 5. Challenges only automation can address [TAS-3.3.2]

Manual execution takes too long; executions must be synchronised; results must be available in a pipeline; large logs must be parsed for defects; precise timing is required; permutations across operating systems, browsers, devices, locations or configurations are needed; very high volumes of executions or inputs are needed for coverage; non-functional testing needs automated monitoring and analysis or the input of very many users, such as stress or reliability testing.

## 6. Conditions that are hard to automate [TAS-3.3.3]

- Subjective checks such as the look and feel or consistency of a design across platforms.
- Processes needing a lot of human interaction or judgement (for example an application reviewed by a person who may contact the customer).
- Technical blocks such as operating-system restrictions that prevent a UI tool from reaching a message sent outside the SUT.
- Long time dependencies, such as waiting two hours for a session to expire, unless time can be controlled with a test double, a server response or the system clock.
