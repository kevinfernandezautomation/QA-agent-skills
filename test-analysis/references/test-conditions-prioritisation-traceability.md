# Test conditions, prioritisation and traceability

Read this file at workflow step 8, before writing test conditions. Use it again at steps 9 and 11. It is based on CTFL 1.4.1, 1.4.3, 1.4.4, 2.2.2 and 5.2, and on CTAL-TA 1.2.1, 1.3.1, 2.1 and 4.1–4.4. Lines marked "(practice note)" are additions that go beyond the syllabus.

## 1. Terms

These are paraphrases; see the ISTQB Glossary for the authoritative definitions.

- **Test basis**: all the information (documents, models, conversations) from which test analysis and test design work out what to test and how.
- **Test condition**: an aspect of the component or system that can be tested and has been chosen as something to test.
- **Coverage item**: an attribute, or a combination of attributes, that a test technique derives from test conditions and that is used to measure coverage. Coverage items belong to test design; do not produce them here.
- **Test case**: preconditions, inputs, actions, expected results and postconditions, specified together and derived from test conditions. Test cases belong to test design.

## 2. The boundary between analysis and design

| Test analysis (this skill) | Test design (test-design) |
|---|---|
| Answers "what to test?", against measurable coverage criteria (CTFL 1.4.1) | Answers "how to test?" (CTFL 1.4.1) |
| Produces prioritised test conditions, plus defect reports on the test basis when the defects are not fixed directly (CTFL 1.4.3) | Produces prioritised test cases, test charters, coverage items, and test data and test environment requirements (CTFL 1.4.3) |
| States the behaviour to verify, and values only where the test basis states them | Chooses concrete inputs and expected values, for example boundary values |

A neutral illustration of the boundary, for an input field that TB-3 specifies as accepting integers 1–100:
- *Test condition (analysis):* "Verify that integers outside the accepted range 1–100 are rejected [TB-3]." The range comes from the test basis, so the condition may state it.
- *Test case (design, do not produce):* "Enter 0, expect error message M-1." Choosing 0, the invalid value next to the boundary 1, is a boundary value analysis decision, and that decision belongs to test design.

High-level test cases indicate which test conditions they cover, without concrete data. Low-level test cases contain concrete data (CTAL-TA 1.3.1). This skill stops before both.

## 3. Writing test conditions

Rules (practice note, consistent with CTFL 1.4.1 and CTAL-TA 1.2.1):
- State one testable aspect per condition. If a condition contains "and" joining two independent behaviours, split it. Several observable outcomes of the same behaviour, such as an input being rejected, the stored state staying unchanged and a message appearing, form one aspect and stay in one condition.
- Phrase each condition as a verifiable statement about the test object: "Verify that <subject> <observable behaviour> [when <circumstance>]".
- Trace each condition to at least one TB, AC or assumption ID.
- Use terms from the test basis or glossary. Do not introduce new names.
- Use only values that the test basis states. Use placeholders for unknown values.
- Work in stages, as CTAL-TA 1.2.1 describes. Start with high-level conditions, such as "the functionality of feature F". Refine them into more detailed conditions, such as "feature F rejects a value that is shorter than the minimum length stated in TB-n". This supports sufficient coverage and lets test design start early on parts that are already clear.

Choose how detailed to make each condition (practice note):
- Make it **more detailed** where the risk level is high, where the test basis is precise, where someone else will design the tests, or where automation is planned.
- Make it **less detailed** where experience-based testing is planned. There, test conditions can guide test execution directly (CTAL-TA 1.2.2), so high-level conditions or test charter objectives are enough.

### Where test conditions come from (practice note)

Walk the inventory and consider a condition for each of the following:
- each functional statement and each business rule;
- each input and each output, including invalid and missing input (negative conditions);
- each state and each allowed or forbidden transition;
- each error, exception and recovery behaviour;
- each role and permission: both what is allowed and what is denied;
- each interface or integration point;
- each acceptance criterion;
- each relevant non-functional quality characteristic;
- each assumption you made, marked as such.

### Quality characteristics to consider

- **Functional suitability** (CTAL-TA 4.1):
  - Functional completeness: is everything that was asked for present? Traceability from the test basis to the test conditions is essential to show this.
  - Functional correctness: are results correct for valid and invalid inputs? This requires a good test oracle.
  - Functional appropriateness: do the functions actually support the user's tasks and objectives?
- **Non-functional characteristics**, as classified in CTFL 2.2.2 after ISO/IEC 25010: performance efficiency, compatibility, usability (interaction capability), reliability, security, maintainability, portability (flexibility) and safety.
- **What the test analyst contributes** for three of them (CTAL-TA 4.2–4.4):
  - Usability (CTAL-TA 4.2) covers interaction capability, user experience and accessibility. Use knowledge of the target user groups, their goals and their context of use; identify the required accessibility compliance level and the needs of the target groups.
  - Flexibility (CTAL-TA 4.3): for adaptability, identify the intended target environments early, for example the supported versions of mobile operating systems and browsers. Combinations of these environments are later covered with combinatorial testing, which is test design. Installability matters when the item is installed, updated or uninstalled, including permission behaviour of mobile applications.
  - Compatibility (CTAL-TA 4.4): for interoperability, identify every system the test object exchanges information with, including interactions that are not documented, and what is exchanged and how it is used.

Create a condition for a characteristic when the test basis or a known risk calls for it. If a characteristic seems relevant but no target is specified, log an omission and ask a question. Do not invent a threshold.

Stakeholders often name a quality concern in everyday words. Map each word to the characteristic or sub-characteristic it could mean before writing conditions (practice note). For example, "responsive" can mean adaptability to screen sizes and devices, or time behaviour (performance efficiency); "works everywhere" can mean adaptability or interoperability; "easy" means usability. If more than one reading fits, log an Ambiguity, ask which is meant with the candidates as options, and cover every candidate until it is answered.

## 4. Prioritising test conditions

CTFL 1.4.1 requires test conditions to be prioritised with the related risks and risk levels taken into account.

- The **risk level** is a function of risk likelihood and risk impact (CTFL 5.2.1).
- A risk assessment can be **quantitative**, where the risk level is likelihood multiplied by impact, or **qualitative**, where the risk level comes from a risk matrix, or a mix of both (CTFL 5.2.3).
- When estimating likelihood and impact, the test analyst considers these factors (CTAL-TA 2.1): how often and how critically the affected features are used; how critical the affected business objectives are; possible financial, environmental or reputational harm; the quality of the test basis; and legal or safety needs.
- Risk is often not spread evenly. Break the test object into test items, such as features, interfaces and components, and assess each one separately (CTAL-TA 2.1).

Procedure when no risk register is given (practice note):
1. Rate likelihood and impact separately as Low, Medium or High, each with a one-phrase reason. Rate impact per test condition, by the consequence if that aspect fails; a secondary message or a convenience aspect of a critical feature rarely has the feature's full impact. Blocking or Major findings raise likelihood by one level, not more.
2. Combine them with this matrix:

   | Impact \ Likelihood | Low | Medium | High |
   |---|---|---|---|
   | **High** | Medium | High | High |
   | **Medium** | Low | Medium | High |
   | **Low** | Low | Low | Medium |

3. Map the risk level to a priority: High → 1, Medium → 2, Low → 3. In the handoff list, order the conditions by priority and put Blocked conditions last within each priority, because they cannot be designed yet. The condition table itself (output section 5) is one table in ID order, with the quality characteristic, likelihood, impact and risk level of each condition in its own column.
4. Check the spread. If more than about half of the conditions are priority 1, re-check the impact ratings; if the result stands, say why in the handoff.
5. Label every level "provisional", and recommend risk-based-testing for a proper product risk analysis.

When a risk register is given, use its risk likelihood, impact and risk levels in the condition table, cite the risk IDs in the "Traces to" column, and do not re-rate them. If you see a reason to change a rating, raise it as a question.

## 5. Traceability (CTFL 1.4.4)

Traceability between test basis elements and the testware derived from them supports coverage evaluation and impact analysis of changes. It also makes test reports understandable to stakeholders. This skill establishes the first links, between test basis elements, findings, acceptance criteria, test conditions and risks. Test design and later activities extend those links.

CTFL 1.4.4 names risks among the testware associated with test basis elements, so the matrix includes them. Matrix template (the same columns as output section 7). The risk column shows the risk ID and level from a given risk register, or otherwise the highest provisional risk level among the element's test conditions; the last column gives the element's status or the reason it is uncovered (practice note):

| TB element | Risk ID / level | Findings | Acceptance criteria | Test conditions | Status / note |
|---|---|---|---|---|---|
| TB-1 | R-2 / High | F-1 | AC-1, AC-2 | COND-1, COND-2 | Blocked by Q-1 |
| TB-2 | Low (provisional) | None | AC-3 | COND-3 | Ready |
| TB-3 | n/a | None | None | None | Informative only; no testable statement |

- Uncovered: TB-3, informative only.

Other forms are equally valid (practice note): a matrix of TB elements against test conditions, with a mark in each cell where they are linked, or a list with one entry per TB element. Use the form that suits the size of the analysis and the user's tool.

Check the links in both directions:
- **Forward:** every in-scope TB element has at least one test condition, or a stated reason why not (out of scope, informative only, or blocked by F-n).
- **Backward:** every test condition traces to a TB, AC or assumption ID. Remove any condition without a trace, or turn it into a finding plus a question, because it may indicate an omission in the test basis.

Analysis coverage (practice note) = the number of in-scope TB elements with at least one test condition, divided by the total number of in-scope TB elements, × 100 %. Report the count and the percentage, and list the uncovered elements. When acceptance criteria exist, also report the number of acceptance criteria with at least one test condition out of the total number of acceptance criteria. Measurable coverage criteria like these help demonstrate how far the test objectives have been achieved (CTFL 1.4.4).

## 6. Changed test basis

When analysing a change to an existing test basis, compare it with the previous version. Mark each element as new, changed, deleted or unchanged. Update or retire the affected test conditions. List the existing conditions that the change may affect as candidates for regression testing, and hand the selection decision to test design or risk-based testing (CTAL-TA 1.2.1; regression scope is treated in CTAL-TA 2.2).

## 7. Stakeholder review of test conditions

Ask stakeholders to review the test conditions. Their review confirms that the test basis was understood correctly and that testing matches the test objectives (CTAL-TA 1.2.1). State this request in the handoff section, and list the conditions that rest on assumptions first.
