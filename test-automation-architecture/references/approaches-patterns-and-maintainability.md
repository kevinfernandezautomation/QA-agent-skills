# Development approaches, patterns and maintainability

Read this at Steps 4, 5 and 7 of the workflow. It compares the ways of developing automated tests, lists the principles and patterns that keep the code maintainable, and gives a maintainability checklist. Citations in square brackets name the learning objective a statement is based on. Content marked "(practice note)" goes beyond the syllabus.

## 1. Approaches to automating test cases [TAE-3.1.4]

Teams can produce automated tests with interactive scripting or compiled languages; each approach gives different benefits in different circumstances. Test-driven and behavior-driven development are development methods that, followed properly, also yield automated tests.

| Approach | How it works | Benefits | Drawbacks |
|---|---|---|---|
| Capture and playback | Records interactions while someone performs the steps manually and generates scripts; code may or may not be editable (no-code versus low-code tools) | Quick to set up and use at first | Hard to maintain, scale and evolve; SUT must be available while recording; only for a small scope and a rarely changing SUT; the recording depends on the SUT version it was taken from; recording each test separately instead of reusing building blocks is slow |
| Linear scripting | Scripts written (or edited from recordings) without custom test libraries | Easy to start; easier to modify than recordings | Same maintenance and scale limits as above; needs some programming knowledge |
| Structured scripting | Test libraries hold reusable elements, steps or user journeys | Easy to maintain, scale, port, adapt and evolve; business logic separate from scripts | Needs programming skill; the framework and testware cost time up front |
| Test-driven development | Write a failing test (red), write code to pass it (green), refactor, repeat | Simpler component tests, better code structure and testability, easier to reach code coverage targets, fewer defects reaching higher levels, better communication; stories not checked by UI or API tests can reach their exit criteria | Takes time to learn; doing it badly gives false confidence in code quality |
| Data-driven testing | Structured scripts run repeatedly with test data from files or database dumps | Easy to expand by adding data; cheaper new tests; analysts can specify tests by filling data files | Needs good test data management |
| Keyword-driven testing | Test cases are lists or tables of steps made of keywords (written from the user's view) and the data they use; often built on data-driven testing | Analysts and business people can take part; usable for manual testing as well | Keywords are complex to implement and maintain, hard as scope grows; large effort for small systems |
| Behavior-driven development | Acceptance criteria in a natural given-when-then format stored as feature files that a tool can run | Better communication among developers, business and testers; scenarios double as tests and cover the specification; applicable across test levels | Negative and edge cases still need to be added by the team; often misread as just a writing style without business and developers involved; natural-language steps are complex to maintain; overly complex steps make debugging costly |

## 2. How to choose (practice note)

1. Start from who must write and read tests: engineers only (structured scripting), analysts too (data-driven or keyword-driven), the whole team including business (behavior-driven).
2. Look at SUT volatility: recordings and linear scripts break on every change; use them only for short-lived experiments.
3. Look at scale: more than a few dozen tests need structure and reuse.
4. Look at test level: component level suits test-driven development; end-to-end flows suit structured scripts with data-driven variation.
5. Write down the primary approach per level and the reason. Avoid keyword layers when the system is small.

## 3. Principles [TAE-3.1.5]

- Object-oriented: encapsulation, abstraction, inheritance, polymorphism.
- SOLID: single responsibility, open-closed, Liskov substitution, interface substitution, dependency inversion. They improve readability, maintainability and scalability.

## 4. Patterns [TAE-3.1.5]

| Pattern | Purpose | Where it belongs | Neutral illustration |
|---|---|---|---|
| Facade | Hide implementation details and expose only what testers need to write tests | Core libraries expose facades; business logic uses them | A "browser session" facade with open, click and read operations instead of raw driver calls |
| Singleton | Ensure a single driver instance talks to the SUT | Core or business logic layer | One session object shared by all steps of a test run |
| Page object model | One class per page or screen holding its locators; a SUT change is fixed in that class only | Business logic | A "sign-in page" class holds the locators for user name, password and button |
| Flow model | Extension of page objects: another facade over them storing user actions, so test steps are reused in many scripts (a double facade) | Business logic | A "sign in" flow used by every test that needs a signed-in user |

Rules (practice note):

- Locators live only in page objects; scripts do not contain them.
- A flow calls page objects; a script calls flows; a script never calls a page object directly if flows exist for the same action.
- A pattern must reduce the places you edit when the SUT changes; if it does not, remove it.
- Too many abstractions make the code hard to read and debug; prefer a few clear layers.

## 5. Maintainability checklist [TAE-4.3.1]

| Area | Rule |
|---|---|
| Naming | One convention for classes, methods and variables; names that say what a thing is (for example a sign-in button, not "button1") |
| Structure | A logical, common project layout across TAFs |
| Hard-coding | Avoid it. Take test data from a common source (data-driven testing); put values that rarely change into constants so fewer places need edits |
| Methods | Few parameters, short and simple bodies |
| Logging | Present and consistent |
| Patterns | Used where beneficial and used correctly |
| Testability | Design the automation code so that it can itself be tested |
| Tooling | Static analyzers for quality; code formatters for readability |
| Version control | An agreed branching structure and strategy, with branches for features, releases and fixes so their content is clear |

## 6. Review prompts for existing code (practice note)

- Search for literal addresses, credentials, timing constants and locators outside the layers where they belong.
- Count the places that change when one screen changes; more than one is a finding.
- Look for duplicated step sequences across scripts; these belong in one flow or library function.
- Check that new people can find where to add a test without asking.
