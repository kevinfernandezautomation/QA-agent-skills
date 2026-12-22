# Charters, session sheets and debriefings

Read at Steps 3, 5, 6 and 8 of the workflow. Citations: [TA-3.4.1] test charters for session-based testing, [FL-4.4.2] exploratory testing. Statements marked "(practice note)" go beyond the syllabi.

## 1. Test charter template

A charter has a mission that states the test objective, plus further information that helps the tester [TA-3.4.1]. The lightweight mission form is "Explore [target] With [resources] To discover [information]".

```markdown
### CH-<n> <short title>   (priority <high / medium / low>)
- Mission: Explore <target: an area, feature, risk, component or requirement>
  With <resources: data, configurations, tools, techniques, heuristics, a checklist or attack list>
  To discover <information: defect types, quality characteristics, violations of a rule or standard>
- Traces to: <risk ID, test condition, test basis element>
- Time box: <minutes>; tester or role: <...>; planned start: <...>
- In scope: <...>        Out of scope: <...>
- Entry criteria: <build deployed, data loaded, access granted>
- Must never happen: <behaviours the product must not show, e.g. data of one user visible to another>
- Environment and data: <environment, synthetic data sets, tools for notes and capture>
- Historical information: <earlier defects, known issues, past failure patterns>
- Constraints: <regulations, rules, standards, access limits>
```

The field list is typical, not exhaustive. Keep the charter as short as the mission allows. When the organisation mandates a charter template, use it (practice note).

## 2. Deriving charters from the factors

Look at three groups of factors when choosing targets and missions [TA-3.4.1]:

| Factor group | Typical sources | Charter ideas (practice note) |
|---|---|---|
| Customer and requirement | client requirements, business use cases, quality requirements, user journey maps | One charter per important user journey; one per quality requirement that is hard to script |
| Product | functional flows, principal goals, features, design, interfaces | One charter per feature area or interface; one per data flow crossing a boundary |
| Project management | time constraints, project purpose, estimated effort, business value | Fewer, higher-value charters under time pressure; deeper charters on high-value areas |

Practice note: also create charters from recent changes, from areas where defects clustered, and from risks that no scripted test covers.

## 3. Charter quality and sizing (practice note)

- One mission per charter. If the "to discover" part lists unrelated information, split the charter.
- Specific enough to tell when it is finished, open enough to allow choices. Too open ("test the application") gives no focus; too prescriptive (numbered steps) turns it into a scripted test and removes the freedom to explore.
- Fit one time box. A commonly used session length is 60 to 120 minutes without interruption; shorter for demanding or tiring work. Split anything larger.
- Prefer targets over techniques: name what is explored and why, and offer techniques only as resources.
- State what the product must never do; this gives the tester a clear failure signal and reduces false positive reports.
- Order charters by risk, then by business value, then by time to learn.

## 4. Example charters (neutral)

- Explore the order checkout flow with expired, duplicated and interrupted submissions to discover inconsistent order and payment states.
- Explore the file import with oversized, empty, malformed and unusually encoded files to discover unhandled errors and data loss.
- Explore the permission settings with users of different roles to discover actions that should be refused but are allowed.

## 5. Session sheet template

The tester may document the steps followed and the discoveries on a session sheet [FL-4.4.2]. One sheet per session.

```markdown
## S-<n> for CH-<n>
- Tester: <...>   Date and start: <...>   Duration used: <min> of <min>
- Test object, build and environment: <...>
- Test data used: <synthetic data sets; no real personal data>
- Task breakdown (practice note): setup <min>, design and execution <min>, defect investigation and reporting <min>
- Steps and observations (time-stamped, enough to reproduce):
    - <time> <what was done> -> <what was observed> (oracle: <...>)
- Coverage items identified: <list>      exercised: <list>
- Defects: <D-IDs with one-line title>
- Questions (no oracle available): <...>
- Ideas (new charters, test conditions, checklist items): <...>
- Obstacles (blocked, missing data, unstable build): <...>
- Mission result: accomplished / partly accomplished / not started; reason: <...>
```

Notes while running:
- Write notes during the work, not afterwards; a note without enough detail to repeat a failure has little value.
- Record coverage items as they are recognised (a screen, a function, a data class, a risk, a rule) and mark those exercised [FL-4.4.2].
- Mark every statement as observed (you saw it) or inferred (you reasoned it). Only observed behaviour can support a defect.

## 6. Debriefing agenda

The debriefing is a discussion between the tester and the stakeholders interested in the session results [FL-4.4.2]. Keep it short (about 10 to 20 minutes, practice note).

1. Mission: was it accomplished? What was explored, and what was not?
2. Coverage: which coverage items were exercised; which areas were not reached and why.
3. Defects and questions: confirm each defect has evidence; assign questions to an owner.
4. Risks: is the risk picture different now? Which areas look weaker or stronger?
5. Obstacles: what slowed testing; what is needed next time.
6. Follow-up: new charters, test cases to write or automate, checklist and attack list updates, sessions to repeat after fixes.
7. Decision: continue, extend, stop or hand over.

## 7. Session counts (practice note)

Exploratory testing has no recognised coverage measure. Report counts, not a percentage:
- sessions planned, run and deferred, with time used against time boxed;
- charters accomplished, partly accomplished, not started;
- coverage items identified and exercised, and the list of untouched areas;
- defects, questions and ideas per session; the time share of setup against design and execution against defect work, as a hint of obstacles.

In design-only mode report only planned counts and the text "not run".
