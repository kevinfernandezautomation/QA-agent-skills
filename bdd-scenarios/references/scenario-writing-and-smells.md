# Writing Given/When/Then scenarios, the smell checklist and automation readiness

Read this during Steps 5–8 of the workflow. Sources: ISTQB CTFL v4.0.1 sections 4.5.2 and 4.5.3; ISTQB CTAL-AT v2.0 sections 4.1.1 and 5.3. Statements marked "(practice note)" are additions beyond the syllabi; the syllabi give the Given/When/Then format and the smell catalogue, the style rules and patterns below are practice.

## 1. Structure of a scenario

Scenario-oriented acceptance criteria are written in Given/When/Then form [FL-4.5.2]. Test cases for stakeholders use natural-language sentences with the preconditions, the inputs and the postconditions [FL-4.5.3].

| Keyword | Role | Rule (practice note) |
|---|---|---|
| Feature | Names the capability and restates the value of the story | One feature per story or slice |
| Background | Steps shared by every scenario of the feature | Only for context that every reader needs; keep it to a few steps |
| Scenario | One example of one rule | Title = rule and outcome |
| Given | The situation before the action: state, data, who the actor is | Past or present state, never an action under test |
| When | The one action or event under test | Exactly one per scenario |
| Then | The observable consequence | Observable by the actor or by the business; no internals |
| And, But | Continue the previous keyword | Do not use to hide a second When |
| Scenario Outline with Examples | The same behavior for several data rows | Use for one rule only |
| Tags | Labels such as story, rule and criterion IDs | Keep traceability in the file |

## 2. Style rules (practice note)

1. **Declarative, not imperative.** Describe what the user achieves, not which controls they operate. The same scenario then survives changes of the interface.
2. **Business language.** Use the glossary terms of the story. Inconsistent phrasing for the same action is the Click-Push-Press smell [AT-5.3.1].
3. **Concrete values.** "A customer with a balance of 120" instead of "a customer with enough money"; if the exact number does not matter for the rule, say so in the title.
4. **One behavior per scenario.** A scenario that needs "and then" in its title tests more than one thing.
5. **Observable outcomes.** The Then step states what can be seen or measured: a message, a status, an amount, a record. Never "the system works".
6. **No branching.** A scenario has no "or", no "if" and no alternative expected results; split it [AT-5.3.1, ORacle].
7. **Independent.** The scenario sets up everything it needs in its own Given steps and does not rely on another scenario having run [AT-5.3.1].
8. **Minimal data.** Show only the data that matters for the rule; move other defaults out of the text.
9. **Title as a sentence.** A title that states rule and outcome reads well in a test report: "Member discount is not applied below the minimum order value".

Before and after (neutral illustration):

```gherkin
# Imperative, fragile, three behaviors
Scenario: Discount
  Given I open the shop page
  And I type "member1" in the user field and "pw" in the password field and click "Login"
  When I add item A to the basket, click "Basket", and click "Apply code"
  Then the total is correct or an error is shown

# Declarative, one behavior, concrete
Scenario: Member discount applies at or above the minimum order value
  Given a member with an active membership
  And a basket with an order value of 50.00
  When the member checks out
  Then a discount of 10 percent is applied
  And the payable amount is 45.00
```

## 3. Patterns (practice note)

**Background** for a shared starting context:

```gherkin
Background:
  Given a member with an active membership
```

Use it only when every scenario needs that context. If one scenario does not, move the step into the scenarios that do.

**Scenario Outline** for one rule with several data rows:

```gherkin
Scenario Outline: Discount depends on the order value
  Given a member with an active membership
  And a basket with an order value of <order value>
  When the member checks out
  Then the discount is <discount>

  Examples:
    | order value | discount |
    | 49.99       | none     |
    | 50.00       | 10%      |
```

- The rows come from the test design of the rule, for example the two sides of a boundary or the columns of a decision table [FL-4.5.3].
- Do not put rows for different rules into one outline. Add a column for the expected result so each row is a complete example.
- Name the columns in business words.

**Data table inside a step** for structured input (a list of items with amounts).

**Rule grouping**: when a feature has many rules, order scenarios by rule and keep the rule ID in a tag.

**Tags**: `@S-1`, `@R-2`, `@AC-3` for traceability; `@wip`, `@manual`, `@slow` or similar for execution control. Use the tag vocabulary of the team if there is one.

## 4. Test smells applied to scenarios — CTAL-AT 5.3, AT-5.3.1

The syllabus describes these smells for manual test cases. The right-hand columns show how they appear in scenarios (practice note).

| Smell (category) | Meaning in the syllabus | In a scenario | Fix |
|---|---|---|---|
| Interdependent Tests (dependency) | A test relies on another test running first or leaving data behind | A scenario needs data created by an earlier scenario | Create the data in its own Given steps |
| Hidden Dependencies (dependency) | Data or configuration changes that the preconditions do not mention | Behavior depends on a setting nobody wrote down | State the setting in Given or Background |
| Call on Me (dependency) | Chaining test cases or passing parameters between them | A scenario that calls or re-uses another scenario | Share steps, not scenarios; keep each scenario self-contained |
| ORacle (dependency) | Decision logic in steps, several possible expected results | "Then the page shows A or B" | Split into scenarios with a fixed outcome each |
| No Clear Expected Results | Actions without pass/fail criteria | A scenario ends with a When, or with a vague Then | Add a measurable Then with a trace to the criterion |
| One More Step | Expected results hide extra actions ("check", "verify") | A Then that contains an action | Move the action to a When of its own scenario or step |
| Ambiguous Steps | Vague wording | "valid", "some", "appropriate" | Use concrete terms and data |
| Hotstepper | Steps that have no effect | Repeated navigation steps | Remove or merge them |
| Bulk Steps | Many actions in one step | One step that logs in, searches and buys | One action per step |
| Overly Long or Detailed Test Case | Many steps or all navigation details before each action | A scenario with a long preface | Shorten, use Background, split by behavior |
| God Test Case | One test for many alternatives or the whole system | One scenario covering several rules | One scenario per example |
| Hardcoded Test Data | All data written into every test | Identical literals repeated across scenarios | Keep only the data that matters; use Examples tables or named data |
| Environment Assumptions | Undocumented environment conditions | A scenario that needs a particular region, clock or stub | Document it in preconditions or tags |
| No Cleanup or Teardown | No statement how test data is handled afterwards | Records left behind | Define cleanup in the automation, state it in the notes |
| Invalidation Heaven | A separate test for each invalid input type | Ten scenarios, one per invalid value | One Scenario Outline with an invalid-value column |
| Copy-Paste Duplication | Tests that differ in a few values only | Near-identical scenarios | Merge into a Scenario Outline; keep the rule traceable |
| Unstructured Formatting | No structure or numbering | Free text instead of keywords | Use the keywords and a template |
| Typos | Spelling mistakes | Misspelt terms hide mismatches | Run a spellchecker |
| Click-Push-Press | Inconsistent terminology | Several verbs for one action | Use a glossary of standard phrases |

Two smells pull in opposite directions: Invalidation Heaven and Copy-Paste Duplication call for merging, God Test Case calls for splitting. Merge only scenarios that show the same rule with different data; split scenarios that show different rules.

## 5. Automation readiness checklist (practice note)

A scenario is ready to automate when all of these are true:

- [ ] Its rule is confirmed by the team and the expected outcome is unambiguous.
- [ ] Every step phrase maps to an action or an observation that code can perform; none of them needs human judgment.
- [ ] The data it needs can be created by the scenario or provided by a documented data set.
- [ ] It does not depend on the order of execution, on real time or on random values unless these are controlled.
- [ ] The level at which it will run is chosen: through an interface below the user interface where the rule allows it, through the user interface only where the interface itself is the behavior.
- [ ] It is stable enough to be worth the maintenance, and valuable enough in risk terms.

Step inventory format:

| Step phrase (with parameters) | Kind (Given / When / Then) | Used in scenarios | Notes |
|---|---|---|---|
| a basket with an order value of {amount} | Given | 3 | needs a way to create a basket |

Reuse is the aim. Two phrases that mean the same thing are one defect in the making; merge them.

## 6. When you can run the scenarios (practice note)

1. Check syntax first with the project's own tool. A parse error says nothing about the product.
2. Run with step code if it exists and classify every scenario: passed, failed (a product, test or data problem), undefined (no step code yet), skipped.
3. Do not edit an expected result to turn a failure green. A failing scenario is a finding; give it to **defect-reporting**, or if it fails unpredictably, to **flaky-test-analysis**.
4. Report what was run and what was not.
