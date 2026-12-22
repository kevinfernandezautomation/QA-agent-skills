# Test environments, labs and automation for mobile apps

Use at Steps 8 and 9 of the mobile-app-testing workflow. Sources: CT-MAT 4.1 to 4.4 and 5.1 to 5.4. Items marked "(practice note)" go beyond the syllabus.

## 1. Development platform and tools [CT-MAT 4.1, 4.2; MAT-4.1.1, MAT-4.2.1]

- Integrated development environments for mobile support designing, coding, compiling, installing and removing, monitoring, emulating, logging and testing. Cross-platform development frameworks run on several platforms.
- Development kits supply utilities for screenshots, log extraction, sending random events and notifications to a device, monitoring memory and processor use, and creating virtual devices. A command-line bridge connects the workstation to devices and emulators; the platform vendors also ship monitoring and profiling instruments.
- Use these tools to observe the app during tests: logs, memory and processor curves and screenshots belong in defect reports (practice note).

## 2. Emulators and simulators [CT-MAT 4.3; MAT-4.3.1, MAT-4.3.2]

| Aspect | Simulator | Emulator |
|---|---|---|
| What it models | The runtime environment | The hardware; it uses the same runtime as the physical device |
| App build | Compiled into a special version that runs only in the simulator and is independent of the real OS | Compiled into the real byte-code that a device could also run |
| Fidelity | Lower than an emulator | Closer to a device, but not equal |
| Typical use | Early development; quick deployment and monitoring | Early development; reducing cost of test environments by replacing some real devices |

Limits: an emulator cannot fully replace a device, because it may behave differently and may not support multi-touch, the accelerometer and other hardware; a simulator replaces devices even less well because the tested build differs from the distributed one.

What they are good for:
- Settings of usage parameters: network speed, signal strength, packet loss; orientation; interrupts; location data. Some of these are costly with real devices (global positions, signal strengths).
- Component testing, when the platform's frameworks and instrumentation interfaces are needed; system testing when real devices are not available, for functionality, limited aspects of usability and interface checks.
- Early set-up, which also shows whether device prerequisites will be met on time.
- Testing newly launched devices that are not yet available.

Use a test strategy that starts with emulators or simulators and moves to real devices in later stages; some test types need real devices [CT-MAT 1.6].

Decision aid (practice note):

| Test | Emulator or simulator | Real device |
|---|---|---|
| Functional flow, layout across screen sizes | Yes | Final confirmation on top devices |
| Orientation, interrupts, location, network profiles | Often | If they matter for release |
| Multi-touch, sensors, camera, biometrics | Limited | Yes |
| Battery, heat, power consumption | No | Yes |
| Real performance and memory | Indicative only | Yes |
| Installation through the store | No | Yes |

## 3. Test labs [CT-MAT 4.4; MAT-4.4.1]

| Lab | Strengths | Weaknesses |
|---|---|---|
| On-premise | All devices, emulators and simulators on site; selected by rank in analytics, OS and versions, screen size and density, availability, cost, special features, importance for the audience; good for proximity-based and sensor-specific tests (battery, touch, security) | Large budget to buy and maintain; availability in time; testing in other locations and environments is hard |
| Remote (remote device access) | Devices in a provider's data centre, reached over a network; fits cases where devices or networks are not on site; may offer dedicated physical device versions, generic devices per OS version, robotic arms for touch and gestures, private-network access, cellular connections of several providers, automation tools; scales up and down; different geographic locations help network and location tests | Slow device response; limited multi-touch and gestures; hard to test short-range radio and battery; cheap for occasional use but expensive for long use across many devices; the provider must be evaluated, especially for security |

A lab may use one approach or both, depending on the test types.

## 4. Automation approaches [CT-MAT 5.1; MAT-5.1.1]

| Approach | Description | Use for |
|---|---|---|
| User-agent based | The tool sends a browser identification string to pose as a certain browser on a certain device | Mobile web applications |
| Device-based | The application runs on the device, driven from outside or inside | All app types |

- Mobile web can be tested with the usual desktop web automation tools; native apps may need dedicated tools; platform providers also supply tools.
- Styles known from conventional automation apply: capture and replay, data-driven, keyword-driven, behaviour-driven.
- A mobile automation framework typically needs: object identification, operations on objects, test reports, programming interfaces and extension points, documentation, integration with other tools, and independence from the test development practice.

## 5. Automation methods [CT-MAT 5.2; MAT-5.2.1]

The tester must understand how scripts are recorded or created and how graphical objects (buttons, lists, input fields) are accessed. Identification methods: image recognition, text recognition (optical), and object recognition (web or native, depending on the app).

| Aspect | Object identification | Image or text comparison |
|---|---|---|
| Reliability | Stable as long as identifiers stay constant, even if the layout changes; objects may be operated in code while hidden from the user, so wrong passes can occur | Images scale with screen size but tests fail when the layout changes |
| Authoring | Usually needs hand-written scripting at least to improve recordings | Fully graphical, no scripting |
| Execution speed | Usually faster, especially with the vendor's native tools | Slower: pixel-by-pixel comparison with a reference image |
| Maintenance | Depends on script quality | Mostly refreshing reference images |
| Main challenge | Knowledge of the scripting language and design methods for a sustainable solution | Producing reference images, especially for frequently changing apps |

The chosen method must work across many devices, in parallel and continuously.

## 6. Tool evaluation [CT-MAT 5.3; MAT-5.3.1]

| Fit | Parameters |
|---|---|
| Organisational | The usual tool-selection factors for the organisation (skills, budget, process, vendor support) (practice note) |
| Technical | Requirements and complexity such as biometric log-in or chatbots; environment needs such as varying network conditions, test data import or creation, server-side virtualisation; reporting and feedback loops; ability to run at scale locally or in a cloud lab; integration with other tools; support and documentation for current and future upgrades |

## 7. Labs for automation [CT-MAT 5.4, 4.4; MAT-5.4.1]

- On-premise labs with local devices alongside emulators and simulators serve early development; they take effort to maintain.
- At advanced stages, full regression, functional and non-functional tests belong on a full device lab. A remote lab that is managed and kept up to date complements the local lab and gives enough device and OS combinations, richer reports and more automation capabilities.
- At scale or in a continuous integration job, the stability of the lab decides efficiency and reliability: devices and OS versions must be available and stable.
- Remote labs are not always needed late in development; a well-run on-premise lab can be as good or better.

## 8. What to automate (practice note)

| Automate | Keep manual or exploratory |
|---|---|
| Stable regression flows on the main devices; data-driven checks across screen sizes; smoke tests per build; install and upgrade checks where the tool allows | Field tests; sensor, battery, heat and real-network behaviour; look-and-feel judgment; new features during their first iterations; gesture and ergonomics checks |
