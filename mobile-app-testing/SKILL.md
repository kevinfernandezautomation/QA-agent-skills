---
name: mobile-app-testing
description: Plans and designs tests for mobile apps the ISTQB way. Profiles the app (business model, device types, native, browser-based or hybrid, architecture, connectivity), uses mobile analytics and risk to choose a device and platform portfolio and coverage strategy, selects mobile-specific test types and levels, designs tests for displays, sensors, input methods, orientation, interrupts, permissions, power, notifications, connectivity, installation and upgrade, adds field, app store approval and exploratory tests (tours, personas, mnemonics), chooses emulators, simulators and test labs, and plans automation. Use when asked to "test a mobile app", "which devices should we test on", "write a mobile test plan", "test interrupts and connectivity", "emulator or real device", "app store release testing", "field testing" or "mobile test automation approach". Backend load goes to performance-testing.
metadata:
  title: "Mobile App Testing"
  activity: "Industry & platform"
  version: "0.1.0"
  status: "draft proof of concept — not an official ISTQB product"
  syllabus: "ISTQB CT-MAT v1.0 (2019)"
  glossary: "ISTQB Glossary terminology"
  summary: "Plans mobile app tests: device and platform coverage, mobile-specific test types, environments and automation."
---
# Mobile App Testing

Turn a mobile app and its market into a focused test approach. Mobile apps meet conditions that desktop and server software rarely face: many devices and operating system versions, sensors, interrupts, changing networks, scarce device resources, store approval and highly visible user feedback [MAT-1.7.1]. This skill decides which devices and platforms to cover, which mobile-specific test types apply to this kind of app, what to test in each, where to run it (emulators, simulators, real devices, labs, the field) and what to automate.

Citations in square brackets name the learning objective (for example `[MAT-2.1.7]`) or the CT-MAT section a statement is based on. Statements marked "(practice note)" are practical guidance added beyond the syllabus.

## When to use

- A user asks how to test a native, browser-based or hybrid mobile app, or for a mobile test plan, test strategy or test cases.
- A device and operating system portfolio must be chosen from market data, risk and cost.
- Mobile-specific conditions must be covered: interrupts, permissions, sensors, orientation, notifications, connectivity changes, power, installation and upgrade.
- A decision is needed on emulators, simulators, real devices, a device lab, field testing or store approval testing.
- A mobile test automation approach or tool evaluation is wanted.

## When not to use

- Load and capacity of the backend, or performance of the whole system → **performance-testing**; here only the device side is covered.
- Standards-based accessibility review of an app or its web view → **accessibility-review**; here only the need and the device settings are covered.
- Detailed usability evaluation with users → **usability-testing**.
- General exploratory test sessions without a mobile focus → **exploratory-testing**.
- General test automation architecture or strategy → **test-automation-strategy**.
- Security testing beyond the mobile examples listed here → a security testing skill (**security-test-design**).

## Inputs

Required: a description of the **app**: purpose, target platforms, main features. Everything else sharpens the result; when it is missing, record an assumption and continue (practice note).

| Input | Used in | If missing — record an assumption and continue |
|---|---|---|
| Target market, regions, analytics on platforms, OS versions, devices, screen sizes | Step 2 | Assume the two or three most widespread platforms of the stated market; tag the portfolio PROPOSED |
| Business model (free, freemium, advertising, transaction, fee-based, enterprise) | Steps 1, 3 | Infer from the description; ask |
| App type and architecture: native, browser-based, hybrid; client and server structure; connectivity needs; data sync | Steps 1, 3 | Assume native with a server back end and partial connectivity |
| Sensors, hardware and OS features used (camera, location, short-range radio, biometrics, notifications) | Steps 4–5 | List the features the description implies |
| Release plan: stores, enterprise distribution, upgrade path | Steps 6–7 | Assume a public store and upgrades of existing installs |
| Available devices, lab, remote device services, budget, team skills | Steps 8–9 | Assume few real devices and emulators or simulators |
| Requirements, user stories, risks, defect history | Steps 3–6 | Derive test conditions from the description and mark ASSUMED |

If you can run the app on an emulator, simulator or device, execute what that environment can show, label the rest "needs real device" or "needs field", and never report a pass for a test you did not run. If you can only reason about the app, deliver the test design.

## Workflow

### 1. Profile the app and its context

- Business model: freemium, advertisement-based, transaction-based, fee-based, enterprise, and in-app purchases. The tester keeps the model in mind: for example advertisements must not hide essential controls, and paid features must unlock correctly [MAT-1.2.1].
- Device types the app targets: basic phone, feature phone, smartphone, tablet, companion or wearable device [MAT-1.3.1].
- App type [MAT-1.4.1]: native (platform SDK, store distribution, all supported devices need testing), browser-based (mobile site, responsive, adaptive or progressive web app; needs browser compatibility testing, not installation testing), or hybrid (native wrapper around a web view).
- Architecture [MAT-1.5.1]: thin or thick client, single- or multi-tier server, connection types, connectivity mode (never, always or partially connected), synchronisation (continuous or store-and-forward; synchronous or asynchronous), distribution channels.
- Summarise this in the app profile table of the output; it drives every later step.

### 2. Set the device and platform portfolio and the strategy

- Use mobile analytics: platform distribution, downloads per platform, OS version distribution, device types by region, screen sizes and resolutions, input methods, camera types [MAT-1.1.1].
- Choose the portfolio as a compromise between market coverage, cost and risk; rank devices by importance and add devices with special features the app uses [MAT-2.1.1].
- Pick a coverage strategy and say why [MAT-1.6.1]: single platform (one device type, OS version, carrier, network), multi-platform (a representative selection covering most customers), or maximum coverage (everything, rarely affordable).
- List challenges and risks and their mitigations: fragmentation (choose by usage), cost of supporting several platforms, new platform versions (pre-release versions), device availability (remote device access, crowd testing, personal networks, bug hunting events), on-the-go usage (field testing) [MAT-1.7.1, MAT-1.8.1].

### 3. Select test types and levels

- Select the tests that suit the app type [MAT-2.2.4]: native → device compatibility and use of device features; hybrid → interaction with native features, wrapper performance, look and feel compared with native apps; browser-based → cross-browser compatibility, scripting engine differences, use of OS features such as date pickers and keyboards, look and feel.
- Add cross-platform conditions when the app runs on several platforms or OS versions [MAT-2.2.5].
- Choose the levels: the usual levels plus field testing, store approval testing and post-release testing [MAT-3.2.1, MAT-3.2.2]. Decide the depth per level from architecture, complexity and audience; expect many manual tests, since mobile projects often invert the test pyramid [MAT-3.4.2].
- Map the test process: planning (device combinations, emulators, challenges, test types), analysis and design (store approval, field tests, device compatibility, lab types), implementation and execution (field tests, install and post-release tests, experience-based tests, guideline-based tests) [MAT-3.4.1].

### 4. Design device hardware and input tests

Use references/device-and-os-test-conditions.md for the condition lists.

- Displays: screen size, aspect ratio and density; scaling, no overlapping elements, no touch problems, images that stay usable [MAT-2.1.2].
- Device features, including absence of a feature (no camera, one camera) [MAT-2.1.1].
- Temperature: long, energy-intensive runs; the app must not misbehave when the device throttles [MAT-2.1.3].
- Input sensors and input methods: location, motion, light, sound; keyboards, gestures, camera input [MAT-2.1.4, MAT-2.1.5].
- Orientation: repeated switches in many states, with and without data, keeping state and data [MAT-2.1.6].
- Interrupts: calls, messages, charger, low memory, notifications, app switching, standby, silent modes [MAT-2.1.7].
- Permissions: refuse, withdraw and grant later; request only what is needed [MAT-2.1.8].
- Power: consumption in foreground and background, data integrity at low or dead battery [MAT-2.1.9].

### 5. Design software-interaction and connectivity tests

- Notifications in foreground and background, direct interaction, deep links [MAT-2.2.1]; quick-access links, including OS versions with and without them [MAT-2.2.2]; OS preferences such as sound, brightness, language and power saving [MAT-2.2.3].
- Several platforms and OS versions: backward compatibility, new platform features, shared code versus separate apps [MAT-2.2.5].
- Co-existence and interoperability with other apps: data transfer, no harm to others' data, conflicting behaviour; test by risk, because all combinations are impossible [MAT-2.2.6].
- Connectivity: modes, switching between them, dead spots, flight mode, short-range radio, and clear messages when functions are limited. Choose how to produce the conditions: emulators, own network with bandwidth shaping, or field testing [MAT-2.3.1].

### 6. Design the mobile non-functional tests

Use references/mobile-test-types-field-and-exploratory.md.

- Installability: install, upgrade and uninstall through each channel; interruptions, data retention, permission prompts [MAT-3.1.1].
- Stress on the device: high processor use, low memory and disk space, battery stress, poor bandwidth, heavy interaction [MAT-3.1.2].
- Security examples: access to sensitive data, unencrypted transfer or storage; test inputs, encryption, temporary data deletion, cleared password fields [MAT-3.1.3].
- Performance on the device: time and resource behaviour, timing of key workflows, perceived performance [MAT-3.1.4].
- Usability on the platform: self-explanatory, tolerant of mistakes, consistent, platform guidelines, information visible at every screen size [MAT-3.1.5].
- Local database: synchronisation, upload conflicts, security, constraints, create-read-update-delete, search, device data integration [MAT-3.1.6].
- Internationalisation and localisation: formats, strings, layout with longer text, date order [MAT-3.1.7].
- Accessibility: device accessibility settings and platform guidelines; see accessibility-review [MAT-3.1.8].

### 7. Add field, store approval and experience-based tests

- Field testing where real usage matters: real networks, switching between Wi-Fi and cellular, varying speed and signal, blind spots, routes and times, environmental factors [MAT-3.2.1].
- Store approval and post-release: checklist tests based on platform guidelines and store rules, run before submission; allow for review time and resubmission; test installation from the store after release [MAT-3.2.2].
- Exploratory testing: personas and mnemonics as aids [MAT-3.3.1]; heuristics and tours as exploratory techniques [MAT-3.3.2]; run a mobile tour, such as the Feature tour [MAT-3.3.3]; manage the work in time-boxed sessions with charters (session-based test management).

### 8. Choose the test environment and the lab

- Decide per test level and test type where to run: simulators and emulators early and for what they can show (functionality, limited usability and interface checks, network, orientation, interrupts and location settings), real devices for sensors, touch, power, heat, performance and the final level [MAT-4.3.1, MAT-4.3.2].
- Know the difference: a simulator models the runtime environment and runs a specially built app; an emulator models the hardware and runs the real build. Neither fully replaces a device [MAT-4.3.1].
- Choose the lab: on-premise (control, sensors, battery, proximity; cost, availability), remote device access (no local devices needed; slower, limited gestures, hard for short-range radio and battery), or a mix [MAT-4.4.1]. Evaluate any remote provider for requirements and security.
- Recall the platform tools: development environments with mobile support and the kit utilities for logs, screenshots, random events, monitoring and virtual devices [MAT-4.1.1, MAT-4.2.1]. See references/environment-and-automation.md.

### 9. Plan the automation

- Pick the approach by app type: user-agent based testing for mobile web, device-based testing for all types; capture and replay, data-driven, keyword-driven and behaviour-driven styles apply as elsewhere [MAT-5.1.1].
- Pick the object recognition method: object identification or image and text recognition, weighing reliability, speed, maintenance and authoring effort [MAT-5.2.1].
- Evaluate tools on organisational fit and technical fit [MAT-5.3.1].
- Decide the lab for automation: local devices with emulators early, a full device lab for regression and non-functional tests, remote labs to complement; stability of the lab matters at scale [MAT-5.4.1].
- Automate what is repeatable on stable interfaces; keep exploratory, field, sensor and visual-judgment tests manual (practice note).

### 10. Assemble the approach and state coverage

- Produce the output below. For each test type and condition, record the applicable app types, levels, environments, priorities and whether it will be automated.
- State coverage honestly: which devices and OS versions are covered, by which kind of environment, which conditions are covered per portfolio device, and what is uncovered with its reason. Report coverage as counts (devices, conditions, test types applied versus identified), never as a general claim of "all devices".
- Link each device and test type to the risk or analytics datum that justifies it.

## Output format

```markdown
# Mobile test approach — <app and version>

## Summary
- App profile: <type, platforms, business model, connectivity mode>
- Portfolio: <n> devices / <n> OS versions; strategy <single | multi-platform | maximum coverage>; real <n>, emulated <n>
- Test types selected: <n> of <n> applicable; field testing: yes/no; store approval: yes/no
- Automation: <approach, share of tests>
- Main risks and gaps: <2–4 lines>
- Status: AI-generated draft; portfolio and priorities need confirmation against the analytics

## 1. App profile
| Aspect | Value | Test implication |
|---|---|---|

## 2. Device and platform portfolio
| ID | Device or class | OS version | Why (analytics, feature, risk) | Environment (real / emulator / simulator / remote) | Priority |
|---|---|---|---|---|---|

## 3. Risks and challenges
| ID | Risk or challenge | Mitigation | Related tests |
|---|---|---|---|

## 4. Test types and conditions
| ID | Test type | Condition | Applies to (app types, portfolio items) | Level | Environment | Priority | Automate |
|---|---|---|---|---|---|---|---|

## 5. Field, store approval and exploratory plan
- Field test routes, networks and schedule:
- Store checklist and submission timing:
- Charters (tours, personas, mnemonics):

## 6. Environment and lab
- Emulators and simulators: use and limits; real devices; lab approach:

## 7. Automation approach
- Approach, object recognition method, tool criteria, lab:

## 8. Coverage and gaps
| Dimension | Covered | Identified | Not covered (reason) |
|---|---|---|---|

## Assumptions & open questions
- **A-1**: <assumption>. Affects: <step or test>. Blocking: no
- **Q-1** (confirms A-1): <question>. Blocking: yes / no
```

## Quality checks before you finish

- [ ] The app profile states the app type, device types, business model, architecture and connectivity mode, and each is used to include or exclude test types.
- [ ] The portfolio cites analytics or an assumption for each device, names the strategy and its trade-off, and says how missing devices are replaced.
- [ ] Tests exist for the absence of a feature, not only its presence, and for permissions being refused or withdrawn.
- [ ] Orientation tests involve several switches; interrupt tests check that state and data survive.
- [ ] Connectivity tests cover switching between modes and loss of the network, with the expected user message.
- [ ] Installation, upgrade (data retained) and uninstallation are covered for every distribution channel used.
- [ ] Each test says where it can run (real device, emulator or simulator, field) and flags those an emulator cannot show.
- [ ] Store approval timing and checklist are in the plan if the app is published through a store.
- [ ] The automation approach matches the app type and states what stays manual.
- [ ] No test is reported as passed unless it was run; coverage is stated as counts with reasons for gaps.
- [ ] The first section is "Summary" and the last is "Assumptions & open questions".

## ISTQB traceability

| Workflow step | Syllabus section | Learning objectives |
|---|---|---|
| 1 App profile | CT-MAT 1.2, 1.3, 1.4, 1.5 | MAT-1.2.1, MAT-1.3.1, MAT-1.4.1, MAT-1.5.1 |
| 2 Portfolio and strategy | CT-MAT 1.1, 1.6, 1.7, 1.8, 2.1.1 | MAT-1.1.1, MAT-1.6.1, MAT-1.7.1, MAT-1.8.1, MAT-2.1.1 |
| 3 Test types and levels | CT-MAT 2.2.4, 2.2.5, 3.2, 3.4 | MAT-2.2.4, MAT-2.2.5, MAT-3.2.1, MAT-3.2.2, MAT-3.4.1, MAT-3.4.2 |
| 4 Hardware and input tests | CT-MAT 2.1 | MAT-2.1.2, MAT-2.1.3, MAT-2.1.4, MAT-2.1.5, MAT-2.1.6, MAT-2.1.7, MAT-2.1.8, MAT-2.1.9 |
| 5 Software interaction and connectivity | CT-MAT 2.2, 2.3 | MAT-2.2.1, MAT-2.2.2, MAT-2.2.3, MAT-2.2.5, MAT-2.2.6, MAT-2.3.1 |
| 6 Mobile non-functional tests | CT-MAT 3.1 | MAT-3.1.1, MAT-3.1.2, MAT-3.1.3, MAT-3.1.4, MAT-3.1.5, MAT-3.1.6, MAT-3.1.7, MAT-3.1.8 |
| 7 Field, store approval, exploratory | CT-MAT 3.2, 3.3 | MAT-3.2.1, MAT-3.2.2, MAT-3.3.1, MAT-3.3.2, MAT-3.3.3 |
| 8 Environment and lab | CT-MAT 4 | MAT-4.1.1, MAT-4.2.1, MAT-4.3.1, MAT-4.3.2, MAT-4.4.1 |
| 9 Automation | CT-MAT 5 | MAT-5.1.1, MAT-5.2.1, MAT-5.3.1, MAT-5.4.1 |
| 10 Approach and coverage | CT-MAT 1.6, 3.4 | MAT-1.6.1, MAT-3.4.1, MAT-3.4.2 |

## Related skills

These are separate skills. If one is not installed, finish the task with this skill alone; where a step hands work to a missing skill, do that part briefly yourself and tell the user which skill would cover it fully.

- **performance-testing**: use it for the backend and whole-system load that this skill leaves out.
- **usability-testing**: use it for a structured usability review, test or survey of the app.
- **accessibility-review**: use it for a standards-based accessibility review of the app or its web content.
- **exploratory-testing**: use it for deeper charter-based exploration; tours and mnemonics here feed its charters.
- **test-automation-strategy**: use it for the automation strategy across the project; this skill supplies the mobile-specific choices.

## References

Read a reference only when you reach the step named.

| File | Read when |
|---|---|
| references/device-and-os-test-conditions.md | Steps 4–5: condition lists for hardware, input, orientation, interrupts, permissions, power, notifications, platform interactions and connectivity. |
| references/mobile-test-types-field-and-exploratory.md | Steps 6–7: installability, stress, security, performance, usability, database, localisation, accessibility, field testing, store approval, personas, mnemonics, tours, sessions. |
| references/environment-and-automation.md | Steps 8–9: emulators versus simulators, device labs, development platform tools, automation approaches, object recognition, tool evaluation. |
