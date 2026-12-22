# Distribution, lifecycle fit and deployment

Read this at Steps 4, 7 and 8 of the workflow. It covers the shapes of test automation distribution, how to move toward a better one, how automation fits each lifecycle model, and what a deployment plan and its risk register contain. Citations in square brackets name the learning objective a statement is based on. Content marked "(practice note)" goes beyond the syllabi.

## 1. Levels used when drawing the distribution [TAS-3.1.1]

| Level | What it validates | Typical dependence |
|---|---|---|
| Component (unit) | Individual components, code quality | None or test doubles |
| Component integration | UI and API behaviour using test doubles such as mocks and stubs | Test doubles, no real services |
| Contract | The agreement between a service provider and its consumers | Contract definition |
| API | Functional behaviour of a service with real data over real connections | Real services and data |
| UI | End-to-end behaviour through the graphical interface | The whole system |

Draw two pictures: the current state and the target state, each showing how much testing happens at every level and whether it is manual or automated. The target depends on the timeline and what is achievable in it; if feasible, the pyramid is the target [TAS-3.1.1].

## 2. Distribution shapes [TAS-3.1.1]

| Shape | What it looks like | Consequence | Move to make |
|---|---|---|---|
| Pyramid | Many fast, stable low-level tests, fewer at higher levels | Balanced and the usual target | Keep the balance |
| Ice cream cone | Inverse of the pyramid; most defects found at UI level, few component tests | Defects are found late and automation is costly | Add component and service tests |
| Hourglass | Many UI and component tests, almost no service tests | Integration defects slip through | Move UI checks to service level where business logic sits behind services |
| Umbrella | Almost everything depends on costly UI tests | Slow defect turnaround, expensive upkeep | If lower levels are technically impossible, optimise the UI suite for speed and stability instead |

Pick a realistic target shape for the timeline (for example umbrella to hourglass), and set a new target after reaching it [TAS-3.1.2].

## 3. Choosing by SUT architecture and context [TAS-3.1.2]

- The right division of levels depends on organisational culture, engineering maturity, the lifecycle model and whether the SUT is a mainframe or built from microservices.
- Mainframe systems: access usually goes through terminal emulation; batch validation is possible but limited; component testing is harder; API checks of data exchange are often not an option; testing through batch jobs, databases and the screen is common.
- Systems being modernised towards microservices can add API and contract testing for the modernised parts.

## 4. Improvement route and shift left/right [TAS-3.1.3]

1. Fix the current-state distribution and choose the target.
2. Build a roadmap: what to automate (scope), how (strategy), a prioritised backlog and entry criteria.
3. Work bottom-up on an unbalanced distribution. Low code coverage signals missing component tests; write them, then review their quality. Aids: sharing best practice, test-driven development, workshops on test techniques.
4. Use component-style tests with test doubles for UI and API behaviour. They are quicker, less brittle and easy to run in a pipeline because they do not need real services or data.
5. Add contract tests so that a defect in an underlying service shows up at the contract, not at several API or UI tests. A call graph of the APIs shows consumers and producers and highlights weak points.
6. Shift right: after release, evaluate performance in pre-production or production, monitor application and API performance, gather feedback from real users. Combined with observability, automated checks help decide whether a release continues or rolls back. Aims: learn user preferences, support canary releases and dark launches, find production defects early, widen the use of automation, increase coverage.

## 5. Lifecycle fit

| Model | What automation looks like | Consequence |
|---|---|---|
| Waterfall | Automation is built in parallel with or after implementation; runs happen in the verification phase [TAE-1.2.1] | Late, little feedback, lowest return [TAS-3.2.1] |
| V-model | Test levels derive from the design stages; a framework for each level is possible and recommended [TAE-1.2.1] | Better return than waterfall, still late [TAS-3.2.1] |
| Agile | Roadmap and timeline decided jointly by TAEs and business; code reviews, pair programming, frequent automated runs [TAE-1.2.1] | Aim for in-sprint automation: automation work is part of each story's exit criteria; an immature team starts with in-sprint testing and automation one sprint behind [TAS-3.2.2] |
| DevOps | Automation runs in the pipeline that builds the SUT; suites triggered at local, pull request, merge and deploy [TAS-3.2.3] | Lower-level tests dominate; larger UI and API suites run separately; manual effort goes to exploration and user feedback [TAS-3.2.3] |

Speed to market [TAS-4.1.1]: automated tests shorten the test cycle, give quick feedback, allow earlier tests at component level, support quality gates (a measure the software must meet before the next phase) and let tests run in parallel.

## 6. Operational scenarios worth automating [TAS-4.1.3]

Static code analysis with stored results for trends; end-to-end scenarios; failover tests (recovery after hardware or network faults); backup and restore; performance efficiency tests with results compared over time; checks of operational documentation against new features; security tests with stored results; monitoring that reuses test scripts against production and raises alerts. Dedicated suites compared with earlier runs give consistency across releases.

## 7. Deployment strategy checklist [TAS-4.2.1]

| Topic | Questions to answer |
|---|---|
| Test environment | How is the SUT reached in each environment? Can the same script run with a changed address only? |
| Tools | How are they licensed? Is the licence server reachable from every environment? |
| Software access | Which accounts and credentials per environment? Are they parameters, not hard-coded? |
| Script storage | Which repository under configuration management? Are versions tied to SUT versions, with configuration and dependencies stored beside the scripts? |
| Data provisioning | Is static data avoidable? If not, is it preloaded by an administrator (convenient, but dependent on another person) or created by setup scripts (self-sufficient, but one more thing to maintain)? |

## 8. Components, infrastructure and interfaces [TAS-4.3.1, TAS-4.3.2, TAS-4.3.3]

- Components: SUT, platform (cloud, network, virtual machines, containers), test cases and suites, tools, and the framework (driver scripts, common libraries, templates, data-loading scripts, documentation).
- Infrastructure: host machines, network (including linking machines for parallel runs), platform, software dependencies of the tools, and access to the SUT (for web: the right browser type and version).
- Interfaces and data: testing at API end points instead of the UI needs knowledge of call order and data correlation; direct database access can verify stored data; contract testing (consumer-driven, producer-driven, bidirectional) checks that two services remain compatible.

## 9. Deployment risk register [TAS-4.2.2, TAS-4.2.3]

| Risk | Example mitigation |
|---|---|
| Too many abstractions hide what the code does | Limit the number of layers and keywords; review readability |
| Test data tables too large to migrate | Keep data small, versioned and generated where possible |
| Dependence on libraries missing in some environments | Declare and package dependencies; check on a clean machine |
| Staffing and skills | Skills matrix, training, knowledge sharing |
| Unplanned upkeep after SUT updates, late updates | Plan upkeep time; run a regular evaluation |
| Objects the tool cannot capture | Agree testability changes with developers early |
| Obsolete tests waste run time | Retire tests as part of each release |
| First-time deployment: suite longer than the test cycle; environment installation problems | Plan the full run time; provide fixtures that create preconditions |
| Maintenance deployment: new version breaks suites or reports | Test the new automation version, including reports and performance, before it replaces the old; keep release notes of known defects |
| Forgetting that automation is software | Put it under configuration management and test it |
