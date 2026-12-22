# Mobile test types, field testing, store approval and exploratory testing

Use at Steps 6 and 7 of the mobile-app-testing workflow. Sources: CT-MAT 3.1 to 3.4. Items marked "(practice note)" go beyond the syllabus.

## 1. Installability [CT-MAT 3.1.1; MAT-3.1.1]

Installation, update and removal are tested through each channel the users have:

| Channel | Notes |
|---|---|
| Platform application store | Public users; also post-release testing |
| Enterprise distribution (a link or a distribution service) | Enterprise app users |
| Sideloading | Copy the installation file to the device and install it, where the OS allows |
| Desktop installer application | Install via a cable from a desktop tool, which may also remove apps |

Delivery methods: over the air (Wi-Fi or cellular) or data cable.

Conditions:
- Install, uninstall and upgrade, on internal and on external storage where supported.
- Reinstall after uninstalling with app data retained, and after uninstalling without retaining it.
- Cancel or interrupt installation or removal (switch the device off, lose the connection), then resume.
- Permissions requested at installation; behaviour and user message when the user denies.
- Upgrade the app and verify that no data is lost.
- Devices with administrative rights removed by users (jailbroken or rooted) need testing only if the app requires or supports them; platform providers usually do not support them and legal consequences may exist.

## 2. Stress on the device [CT-MAT 3.1.2; MAT-3.1.2]

Stress here targets the mobile device; backend load belongs to performance-testing. Conditions to create: the processor kept busy; memory exhausted; storage nearly full; the battery drained or strained; component failures; weak bandwidth; and a flood of user actions (realistic network conditions may be needed for the last one). Produce them with a random-event generator that the platform's development kit supplies (a command-line tool), or manually with large files and other demanding apps.

## 3. Security examples [CT-MAT 3.1.3; MAT-3.1.3]

Principal issues: access to sensitive data on the device; unencrypted transfer or unsafe storage. Conditions: inputs checked for code injection and overflow; encryption of data in transit; encryption of data stored locally; deletion of temporary data after use or after an abnormal end; clearing of text in password fields. Also explore a recognised list of the most common mobile vulnerabilities. For deeper work use a security testing skill.

## 4. Performance on the device [CT-MAT 3.1.4; MAT-3.1.4]

- Users abandon an app that does not appear fast enough; the syllabus gives about three seconds as an example expectation.
- Test performance on the device itself, in interaction with the backend and with other devices; whole-system performance follows the test strategy and is not mobile-specific (performance-testing).
- Measure the time of the most important workflows (for example log-in, address change, money transfer) and compare with similar apps.
- Consider perceived performance: user experience changes how long users will wait.

## 5. Usability [CT-MAT 3.1.5; MAT-3.1.5]

- Many users uninstall within minutes because of poor usability or performance. The user experience should follow the look and feel of the platform.
- Evaluate with heuristics, test tours and personas; a usability lab is optional. Findings are mostly findings, not defects: explain them to the team and the product owner.
- The app should be self-explanatory and intuitive; tolerate user mistakes; be consistent in wording and behaviour; follow platform design guidelines; keep needed information visible and reachable at each screen size and type.
- For a structured evaluation use usability-testing.

## 6. Database [CT-MAT 3.1.6; MAT-3.1.6]

Local storage (files or databases): synchronisation; upload conflicts; data security; constraints on data; create, read, update, delete; search; integration with data provided by the device (contacts) or other apps (pictures, videos, messages); speed of storing data on the device.

## 7. Internationalisation and localisation [CT-MAT 3.1.7; MAT-3.1.7]

- Internationalisation (globalisation): different locations; date, number and currency formats; replacement of real strings by pseudo-strings to expose hard-coded text.
- Localisation: the app with the localised strings, images and workflows of a region.
- Small screens aggravate longer translated strings: check clipping and overlap as a standard test.
- Check date order (year-month-day versus day-month-year) especially.

## 8. Accessibility [CT-MAT 3.1.8; MAT-3.1.8]

Test the app under each device accessibility setting; use the guidelines that platform providers publish for their platforms; take feedback from people who need accessibility; for mobile web, also use the published guidance for mobile web accessibility. For a standards-based review use accessibility-review.

## 9. Field testing [CT-MAT 3.2.1; MAT-3.2.1]

An extra test level for apps whose value depends on real conditions of use.

| Plan item | Content |
|---|---|
| Networks | Towers, networks, Wi-Fi, cellular; switching while the app is in use |
| Conditions | Varying download speed and signal strength; blind spots |
| Logistics | Suitable devices, Wi-Fi access, data plans on several carriers, modes of transport, routes, time of day |
| Usability and environment | Include usability and environmental factors such as temperature |
| Technique | Tours work well for field testing |

Field testing is hard to reproduce, so log the route, network, time and device for every observation (practice note).

## 10. Store approval and post-release testing [CT-MAT 3.2.2; MAT-3.2.2]

- Before submission, pass the checklist-based tests that the store will apply: platform guidelines for user interface design and for using store libraries and APIs. Run them yourself before the platform provider does, to avoid rejection.
- Upgrades also need upgrade-related tests.
- Approval takes time and a rejection means a new submission; build the time into project and test planning.
- Post-release testing: download and install the published app from the store.

## 11. Experience-based techniques [CT-MAT 3.3; MAT-3.3.1, MAT-3.3.2, MAT-3.3.3]

### Personas

Fictional characters standing for real customers, with motivations, expectations, problems, habits and goals; they can have a name, age, income, education and location, and in the mobile context the other apps they use and how often they check the device. Use them to mimic real user behaviour.

### Mnemonics

A memory aid in which each letter stands for a technique or focus. Two are given in the syllabus.

| SFiDPOT (general, 7 letters) | Focus |
|---|---|
| S | Structure: interface elements and their order and call hierarchy |
| F | Function: features work as required |
| I | Input: keyboard, sensors, camera and other inputs processed correctly |
| D | Data: stored, changed, added, deleted as defined, including external storage |
| P | Platform: OS functions per device settings, including the store |
| O | Operations: what normal users do, such as moving between mobile networks and Wi-Fi |
| T | Time: time zones, times and dates |

Mobile-specific mnemonic with twelve letters: Inputs; Store; Location; Interactions and interruptions; Communication; Ergonomics; Data; Usability; Platform; Function; User scenarios; Network.

### Heuristics

A rule of thumb that does not guarantee the best result but is good enough for the immediate goal. Most mnemonics serve as heuristics, but not all heuristics are mnemonics.

### Tours

A tour explores the app from a particular viewpoint, to learn how it works, model workflows and gain test ideas; tours suit field testing and combine well with session-based management.

| Tour | Subject |
|---|---|
| Supermodel | Look, feel and usability |
| Landmark | The most important features |
| Sabotage | Robustness |
| Feature | New features |
| Scenario | Whole workflows combined with user stories |
| Connectivity | The connection types in use |
| Location | Correct language, dates and numbers |
| Light | Visibility in dark, outdoor and other lighting |
| Low battery | Data loss at low energy |
| Gesture, Orientation, Change your mind, Motion, Comparison, Consistency | Use all gestures; change orientation; go back; move around; compare with other devices; check consistency of screens |

A Landmark tour compares the visit to a city's landmarks with parts of the app: old districts correspond to legacy code, business areas and rush hour to the core business logic and start-up and shutdown, tourist areas to the parts newcomers use.

Feature tour (practice note procedure): list the new or changed features; for each, run the main path, then variations in data, state, orientation, connection and permissions; repeat on the portfolio classes that differ in features; write down questions and anomalies.

### Session-based test management

Time-boxed exploratory testing; a session has three tasks: setup, test design and execution, issue investigation and reporting. A session sheet holds the charter with test objectives and records what was done. Exploratory testing is an effective, experience-based technique for mobile apps.
