# Usability tests, user surveys and reporting

Use at Steps 3 to 8 of the usability-testing workflow when the method is a test or a survey. Sources: CT-UT 5.2 to 5.8 and 6.1 to 6.3. Items marked "(practice note)" go beyond the syllabus.

## 1. Three steps of a usability test [CT-UT 5.2, UTFL-5.2.1]

1. Prepare: plan, recruit, script, tasks, pilot.
2. Conduct sessions: prepare, brief, pre-session interview, moderate, post-session interview.
3. Communicate: analyse findings, write the report, "sell" the findings.

A test is a series of sessions in which a participant performs representative tasks with the product or a prototype. A neutral moderator runs each session; observers watch. Conditions should be as close to real use as possible, and stakeholders should be able to watch.

## 2. Usability test plan (one or two pages) [CT-UT 5.3.1, UTFL-5.3.1]

- Goals: key tasks, and objectives: check that requirements are met; uncover problems; (testing only) show stakeholders convincingly that serious problems exist.
- User groups and roles: moderator (neutral, expert, the only one who speaks to the participant); participant (representative user); note-taker (usability expert who records findings); observers (stakeholders such as users, support, trainers, writers, developers, managers, designers, marketing; attendance optional).
- Reference to the usability requirements (if the test checks a design against them).
- Principal techniques, for example think aloud, which exposes the participant's thoughts and vocabulary.
- Number of participants; schedule and session length; named moderator; resource and cost estimate (person hours, incentives).
- Location: face to face by default; remote (participant and moderator in different places, using messaging or conferencing); unmoderated.
- How the findings will be communicated.

Stakeholders review the plan and changes are made until it is accepted.

## 3. Usability test script [CT-UT 5.3.2, UTFL-5.3.2]

A checklist for the moderator, with: preparation before the participant arrives; briefing instructions; pre-session interview questions; tasks; post-session interview questions.

Template (practice note on the layout):

```markdown
### Session script — <test name>
Preparation: hardware and software ready, data reset, recording on, task sheets printed, consent form
Briefing (read aloud): purpose of the test; the product is being tested, not you; think aloud; you may stop at any time; recording is used only for analysis
Pre-session questions: background and experience with this or similar products
Tasks: T-1 ... T-n (see task template)
Post-session questions: Which two or three things did you like most? Which two or three most need improvement? <task-specific follow-ups>
Close: thanks, incentive, reminder of confidentiality
```

## 4. Usability test task [CT-UT 5.3.3, UTFL-5.3.3]

A task is something the participant must accomplish in a given time. Prepare enough tasks to fill the session. A good task: matches a goal in the plan; is meaningful to the participant (placing an order, not changing a password or locating the webmaster's name); matters to stakeholders; is consistent with the other tasks.

Task record:

| Field | Content |
|---|---|
| ID and goal | T-n and the plan goal it serves |
| Scenario text | The exact words handed to the participant |
| Preconditions | State of the product, available resources |
| Importance | Why the task matters and what it evaluates |
| Data given | For example a delivery address, or data present in the product at the start |
| Completion criterion | The intended outcome or expected answer |
| Abandonment criterion | For example no answer after 10 minutes |

Order: first task simple for a quick success (especially for a stressed participant); essential tasks before minor ones; logical order from the participant's view (order something before cancelling it); avoid tasks that depend on earlier ones; last task also simple so the session does not end on frustration.

Unsuitable: opinion-based tasks ("is the home page design appropriate?"), because tests show what users can do, not what they think others can do.

## 5. Location, lab and pilot [CT-UT 5.3.4 to 5.3.6; UTFL-5.3.4, UTFL-5.3.5]

- Locations: a dedicated lab; two rooms connected by video; an office room; the participant's home or workplace; a public place for sessions of about ten minutes or less.
- Observers must be able to talk freely and come and go without disturbing the test. They are the primary users of a test session. Remote observation via screen sharing is possible but loses the discussion among stakeholders.
- Lab: a test room and an observation room, often separated by a one-way mirror, with cameras and monitors. Advantages: shared observation, similar conditions, easy recording, free comings and goings, a visible commitment to usability. Disadvantages: artificial context and high set-up and maintenance cost.
- Pilot session: follows the script to test the script and the set-up. Use real users if possible, otherwise colleagues, never the designers. Repeat after fixing serious script problems. Pilot findings may count as findings.

## 6. Session activities [CT-UT 5.4, UTFL-5.4.1]

| Activity | What happens |
|---|---|
| Preparation | Moderator readies hardware, product and tasks |
| Briefing | Moderator explains purpose, role and contribution |
| Pre-session interview | Participant's background and experience |
| Moderation | Participant solves tasks, thinking aloud; moderator observes quietly and moves to the next task if the participant is completely stuck |
| Post-session interview | Experience and overall impression: which two or three things liked most, which most need improvement |

## 7. Analysis, classification and severity [CT-UT 5.5, 5.6.2; UTFL-5.5.1, UTFL-5.5.2]

Procedure: record observations during sessions; discuss after each session while memories are fresh; after all sessions, moderator and note-taker each extract 20–30 problems and 5–10 positives; merge in a second discussion; log the problems; track to resolution and review fixes (re-test risky ones). Discussions must be honest and based on observations, not opinions. Prioritise; compare with earlier reports for trends.

Classifications: usability problem (needs a severity), positive finding, good idea (a participant's suggestion), functional problem (defect).

| Severity | Meaning (paraphrased) |
|---|---|
| Minor | Slight dissatisfaction, noticeable delay, superficial difficulty |
| Major | Substantial delay or moderate dissatisfaction |
| Critical | Participants gave up; showstopper; strong dissatisfaction; minor financial damage to the user |
| Catastrophic | Existential threat: potential danger to life, bodily harm, substantial financial damage |

Rate from the participants' viewpoint, with a domain expert if useful. Influencing parameters: frequency, impact, persistence.

Each finding in a report: classification and severity; a short heading; description (a general statement needs two or more examples); optional participant quotes; optional recommendation; optional screenshots in an annex. Positive findings give balance, tell developers what to keep and give a full view.

## 8. Report and best practices [CT-UT 5.6.4, 5.6.5; UTFL-5.6.1, UTFL-5.6.3]

| Section | Content |
|---|---|
| Executive summary | Object evaluated, techniques, most important findings, general recommendations; about one page, at the start |
| Contents | Table of contents |
| Findings and recommendations | The prioritised findings |
| Objectives | What the evaluation aimed at |
| Purpose | Reason, with the usability requirements referenced |
| Method | How it was done; physical and technical environment; the script; an anonymised participant list |
| Contacts | Moderator(s) and note-taker(s) |

Best practices: involve and respect stakeholders (let the development team help write, consider differing findings, use their language, avoid jargon); keep it short (at most 25 findings, 20 pages); put a usable executive summary first; be precise and avoid long passages (no lecture on usability, no session transcripts; one- or two-line quotes are welcome); rate every finding; include positive findings; include every required section; keep recruitment details private. In agile teams findings can go straight into backlog items and a verbal briefing, but brevity matters even more.

## 9. Selling findings [CT-UT 5.6.3, UTFL-5.6.2]

Resistance arises from sceptics, from developers who see the interface as an extension of themselves, from low usability maturity, and from opinion-driven debate. Counter by involving stakeholders in the risk assessment, plan, script, tasks and recruitment; inviting and enabling them to observe (convenient times and places, partial attendance, as a group); reviewing the report with them. Watching users struggle persuades better than argument.

## 10. User surveys [CT-UT 6, UTFL-6.2.1, UTFL-6.3.1]

A survey asks a representative sample of users to report subjective evaluations in a questionnaire. Steps: write the survey plan (goals, resources, schedule; stakeholders approve) → interview users and stakeholders, concentrating on recent vivid experience → select a questionnaire, preferring a standard over a self-written one → deploy (recruit, publish, remind non-responders) → analyse responses → report in a way that answers the stakeholders' questions.

| Questionnaire | Size and scale | Focus |
|---|---|---|
| SUS | 10 statements, 5 responses from strongly agree to strongly disagree | Global view of subjective usability |
| SUMI | 50 statements; agree, don't know, disagree | Software usability from the end user's view |
| WAMMI | 20 statements, 5 responses | Websites: attractiveness, controllability, affect, efficiency, helpfulness, learnability |

All three allow benchmarking against a database of earlier results and supply concrete measures that can serve as completion or acceptance criteria.

SUS scoring (practice note): for odd-numbered statements subtract 1 from the response (scale 1 to 5), for even-numbered statements subtract the response from 5; add the ten values and multiply by 2.5 to get 0–100 per respondent; report the mean and the number of respondents. Never compute or report scores for responses you do not have.

## 11. Quality control of the evaluation [CT-UT 5.7, 5.8; UTFL-5.7.1, UTFL-5.8.1]

Checks: plan has the required content and stakeholder approval; script and tasks match the plan's purpose; participant profiles match the plan; attend the first two or three sessions; compare notes with moderator and note-taker, raise missing findings; compare time and resources with the plan when asked; check that findings are communicated per plan; check the report against the best practices; discuss it with representative stakeholders; confirm that communication is two-way.

Ten frequent mistakes: unclear purpose; scheduling too late; critical results overruled; focus on minor details; over-active moderator; no post-session interview; stakeholders not involved; unusable report (too long, too many findings, no summary); no positive findings; findings not categorised.
