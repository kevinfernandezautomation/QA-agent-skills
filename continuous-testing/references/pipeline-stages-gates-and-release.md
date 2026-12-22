# Pipeline stages, quality gates and release strategies

Read this at Steps 2, 3 and 6 of the workflow. It describes what testing does in each stage of the DevOps loop, a catalogue of quality gates, regression tiers, pull request checks and the release and deployment strategies. Citations in square brackets name the learning objective a statement is based on. Content marked "(practice note)" goes beyond the syllabus.

## 1. Stage by stage

| Stage | Purpose | Testing and quality activities |
|---|---|---|
| Continuous discovery [QDO-2.2.1] | Decide what value to build next: discover, plan, understand | Stakeholder needs validated early; quality characteristics and risks identified while slicing features into stories; test-first examples (acceptance test-driven or behavior-driven work, specification by example); definition of ready and definition of done as agreed checklists |
| Continuous integration, commit stage [QDO-2.2.2] | Show the software works at technical level | Compile, automated low-level tests, static analysis; code review by teammates usually follows a passing commit stage |
| Continuous integration, automated acceptance stage [QDO-2.2.2] | Show the software conforms to the specification and meets user needs | Any test type or level needed to accept the software; parallel execution |
| Continuous delivery [QDO-2.2.3] | Keep the software always deployable to production | Deploy to production-like environments, smoke tests then planned tests (automated, experience-based or both), parallel environments; deployment automation with an audit trail, standardised environments and data, infrastructure as code |
| Continuous deployment [QDO-2.2.4] | Deploy every change that passes automatically | Trust in the automated suite; deployment and release strategies; rapid rollback or roll forward; testing in production before exposing users |
| Release on demand [QDO-2.2.5] | Release when the business wants, separate from deployment | Feature management, independently releasable building blocks, release of non-software items (manuals, training, notices); stability and security in operation |
| Continuous monitoring [QDO-2.2.5, QDO-4.2.7] | Check quality against agreed objectives and act on degradation | Telemetry and observability, alerts, service desk feedback, business metrics |

When several teams contribute, each often has its own CI part feeding a shared organisational CD part [QDO-2.2.2].

## 2. Commit stage and acceptance stage details [QDO-2.2.2, QDO-2.2.6]

- Everything in configuration management: automated tests, deployment scripts, test data, environment configuration.
- Pipeline scripts should make the investigation of failed builds easy (clear step names, retained logs and artefacts).
- Small increments, wait for green, stop and fix on red; the fix may be a rollback.
- The commit stage grows from build and unit tests to static analysis, vulnerability and dependency scanning, and a selection of component, integration and system tests. When it takes too long (the syllabus example is more than five minutes) split it into parallel jobs.
- The acceptance stage starts with a few tests of each type and grows evenly, instead of automating most tests of one type first.

## 3. Gate catalogue (practice note)

A gate is an enforced condition to proceed to the next stage. State for each: the check, the threshold, who owns it, and whether it blocks (enforced) or only reports (informational).

| Gate | Typical check | Example threshold to agree |
|---|---|---|
| Build | Compiles, packages, dependencies resolved | Zero errors |
| Static analysis | Coding standards, defect patterns, secrets in code | No new blocking findings |
| Fast tests | Component and unit tests of the change | All pass; duration within the target |
| Coverage | Code or requirement coverage of the change | Not lower than the agreed floor |
| Security | Dependency and vulnerability scan | No known critical vulnerability [QDO-4.2.8] |
| Contract | Consumer and provider contracts verified | All contracts hold [QDO-3.2.2] |
| Deployment check | Smoke tests after deployment [QDO-2.2.3] | All pass |
| Acceptance | Functional and non-functional acceptance suites | All enforced tests pass; informational ones reported |
| Pull request | Review approved and checks green [QDO-2.1.4] | Required reviewers, green status |
| Release | Manual or automated decision with collected evidence [QDO-2.2.6] | Defined criteria met |
| Production health | Post-release indicators | Error and latency within objective; otherwise roll back |

Rules: put the fastest, most decisive gate first; every gate has an owner and a failure action; do not enforce gates on tests whose results are unreliable (route them to quarantine, see flaky-test-analysis).

## 4. Regression tiers [QDO-3.2.1]

| Tier | When | Selection | Notes |
|---|---|---|---|
| Pre-merge | Before the change enters the main line | Tests for changed code and its dependants, chosen by risk, tags or filters | Short; protects the shared line |
| Post-merge | After merge | Wider set including component integration and key flows | Parallel environments of the same type |
| Overnight | On a schedule | Large suites, non-functional checks | Report in the morning |
| Pre-release | Before release | The full regression suite | Required before releasing |

Running everything on every execution is possible in theory but wasteful in time, cost and energy. Select by risk (for example heat maps of changed code) and by features affected by the change. Regression tests usually run in parallel on several environments of the same type. Test automation first covers new functionality and then becomes regression testing. Balance the optimisation of the number of tests against the coverage needed before release.

## 5. Pull request checks [QDO-2.1.4]

A pull request asks teammates to review code before it is merged into the main line; the branch is a separate line of work. Checklist: small change; automated tests started by the request; static analysis results visible; coding standards confirmed; reviewers from teams affected; traceability to the story or defect; accountable approver.

## 6. Release and deployment strategies [QDO-2.2.4, QDO-2.2.5, QDO-4.2.2]

| Strategy | What it does | Testing consideration |
|---|---|---|
| Blue-green deployment | Two identical environments; test the new version on the idle one, then swap | Fast rollback by swapping back |
| Canary release | Expose a small group first, then widen if no critical defects | Choose the group (random share, known beta users, a region); monitor closely |
| Rolling release | Replace instances gradually | Check availability throughout |
| Phased rollout | Release by region or user group | Monitor and fix between phases |
| Progressive delivery | Canary plus phased | Precise validation and feedback |
| Hotfix deployment | Urgent fix for a critical defect | Speed over thoroughness; plan the follow-up regression |
| Dark launch | Feature runs in production but hidden from users | Observe performance and behaviour with real conditions |
| A/B testing | Variants shown to different user segments and compared with statistics | Keep the better variant and remove the others |

Organisations often combine strategies, for example a hotfix released as a phased rollout [QDO-4.2.2]. Deployment to production does not mean release to users; release on demand and feature toggles separate the two [QDO-2.2.5].

## 7. Feature toggles [QDO-4.2.4]

| Type | Use |
|---|---|
| Release | Enable new features in line with release-on-demand goals (for example a canary) |
| Operational | Real-time control of system behaviour |
| Experiment | A/B testing for user segments |
| Permission | Feature access for particular users or roles |

Toggles add conditional logic. Track, document and retire them. Test with the toggle on and off, and test interdependent features.
