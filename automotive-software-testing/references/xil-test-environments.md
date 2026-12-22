# XiL test environments: MiL, SiL, HiL

Read this in Step 6 of the workflow, before assigning test objectives to environments. Source: ISTQB CT-AuT v2.1.1, sections 2.3 and 3. Citations in square brackets name learning objectives; four-level objectives are written with a space (for example [AUT-3.2.3.1]). Statements marked "(practice note)" go beyond the syllabus.

Sections: 1 Why and what · 2 Closed and open loop · 3 ECU interfaces · 4 MiL · 5 SiL · 6 HiL · 7 Comparison criteria · 8 Test objective assignment · 9 V-model and standards · 10 AUTOSAR · 11 Assignment procedure

## 1. Why a test environment, and its parts [AUT-3.1.1, AUT-3.1.2]

- Conflict to solve: test early to find defects early, yet test in a setting realistic enough to expose the defects of the finished product. Matching environments to development phases resolves it: tasks can run before the final ECU exists, and situations that are hard to produce in a vehicle (short circuits, open circuits in the wiring harness, overloaded networks) can be simulated.
- A test environment replaces whatever is missing and gives the tester a point of control (PoC) to drive the inputs and a point of observation (PoO) to see results.
- Parts of a test environment: hardware (control computer, real-time computer where needed, test bench, development kit); software (operating system, simulation software, environment models); communication facilities (network access, data logger); tools (oscilloscope, measuring tools); laboratory (shielding from radiation and noise).
- The environment model imitates the real world: engine, transmission, sensors, other ECUs, even driver and road. Access points let the tester observe, measure, influence or control the test object.

## 2. Closed-loop and open-loop systems [AUT-3.1.3]

| Aspect | Closed loop ("in the loop") | Open loop |
|---|---|---|
| Stimulation | Takes the outputs of the test object into account through the environment model and feeds them back to its inputs | Inputs are fixed by the tester in the test procedure; outputs have no effect on inputs |
| Typical test objects | Controllers: motor and gear control, anti-lock braking, vehicle dynamics control | Reactive behaviour or state-machine-like behaviour; much interior and chassis electronics (lights, switches) |
| Consequence | The environment model must simulate the plant faithfully | Simple stimulus-response procedures suffice; fits state transition style test design (practice note) |

## 3. ECU functions, databases and protocols [AUT-3.1.4]

- An ECU is an embedded system of hardware and software. It reads analogue and digital inputs (voltage, current, temperature) and receives data over communication buses from sensors and other ECUs; it keeps data in memory and drives outputs over analogue and digital pins, buses and diagnostic interfaces.
- Databases define the input and output signals of the ECU, including descriptions, the control units involved and conversion formulas. Communication protocols define the exchange over the physical interfaces, that is which voltage or bit sequence stands for which signal value.
- Choice depends on the ECU function. For diagnostics the tester needs the database format and the protocol in use; the syllabus names diagnostic services per ISO 14229 and service-oriented diagnostics as examples.

## 4. Model-in-the-loop (MiL) [AUT-3.2.1.1, AUT-3.2.1.2]

- Structure: the test object is an executable model (not compiled for target hardware) inside the modelling environment, optionally with an environment model; access points can be placed anywhere in either model; easy to run closed loop.
- Use: test the functional system design, single components up to the whole system, early (left side of the V-model). Functional suitability of models.
- Boundaries: the environment model grows with the function scope and execution time grows disproportionately, so the effort stops being worthwhile from some phase on (this applies to all XiL types). Bus, diagnostics and physical effects such as cable breaks are usually not modelled; other environments do this more cheaply. Runs in simulation time, not real time; the run can be paused for analysis.

## 5. Software-in-the-loop (SiL) [AUT-3.2.2.1, AUT-3.2.2.2]

- Structure: the code is compiled for a computer architecture that needs no special hardware. A wrapper (extra software, no functional task) gives access to signals that would otherwise be unreachable and defines the access points. An environment model is needed.
- Use: first place to see differences between model and generated code, for example floating-point model data types against fixed-point code or different memory layout. Back-to-back testing compares model and code behaviour. Typical test types: functional suitability, interface and regression tests. Performance efficiency and reliability tests are unusual because they depend on target hardware.
- Boundaries: runs in simulation time (can be shorter or longer than real time depending on calculation and model complexity); pause possible. A tool is needed to create the wrapper.

## 6. Hardware-in-the-loop (HiL) [AUT-3.2.3.1, AUT-3.2.3.2]

- Structure: a prototype or finished ECU is tested. Typical parts: power supply with adjustable voltages, real-time computer running the environment model, real components not modelled, signal conditioning for signal type and amplitude, fault insertion unit (FIU) for cable breaks and shorts, breakout box as extra access in the harness, residual bus simulating missing bus participants.
- Use: component, integration and system tests; finds functional and non-functional defects in software and hardware. A single ECU as test object is a component HiL (functions of the control unit); several ECUs form a system HiL (data exchange between ECUs and system tests).
- Boundaries: the most complex environment. Always runs in real time; no pausing or stopping. A wrong access point can make results useless, so know the access points and their connections.
- PiL and ViL exist but are outside the syllabus scope.

## 7. Comparison criteria [AUT-3.2.4.1]

| Criterion | MiL | SiL | HiL |
|---|---|---|---|
| Closeness to reality | Low: reality abstracted, focus on structure and logic | Low to medium: compiled real software runs without hardware | High: integrated system runs |
| Debugging effort | Low: defects sit in the model | Medium: defects sit in programmed software | High: defects appear at system level |
| Effort to build and maintain | Low: environment model | Medium: environment model plus wrapper | High: environment model plus wiring of hardware |
| Effort to prepare tests | Low: quick set-up | Medium | High: design, implementation and evaluation are costly |
| Maturity of test object needed | Low: system models simulated | Medium: first functions with target software | High: executable ECUs or partial systems tested as completely as possible |
| Detail of test basis needed | Medium: models may cover an incomplete specification | Medium to high: software-level information such as a detailed component specification | High: complete system specification |
| Access to the test object | High: all signals in the model | Medium: signals the wrapper exposes | Low: only signals on hardware or communication |

## 8. Assigning test objectives [AUT-3.2.4.2]

Key: + recommended, o possible, - not sensible.

| Test objective | MiL | SiL | HiL |
|---|---|---|---|
| Customer requirements (inputs, reactions, outputs at the exit point) | o | o | + |
| Detection and handling of random hardware faults and software faults, transition to a safe state | + | + | + |
| Reaction to configuration data | o | + | + |
| Diagnostic functions (fault detection, fault memory, reset) | - | + | + |
| Interaction at internal and external interfaces | o | + | + |
| Usability | - | o | + |

Rule of thumb from the syllabus: MiL finds general design defects, SiL mostly technical software defects, HiL technical hardware-software defects. Apart from reliability, performance efficiency and usability evidence, all test types concentrate on functional suitability.

## 9. V-model and standards [AUT-3.2.4.3]

- MiL tests the technical system design on the left of the V; with a refined model it also covers component and integration tests.
- SiL fits once single components are programmed and compiled: component and integration tests on the right of the V.
- HiL fits system tests once functions are fully developed.
- Optimising the mapping aims at: lower product risk (find level-specific failure types, for example performance efficiency at system level on HiL), lower test cost (right test types per level, move tests to earlier, cheaper virtual levels) and conformity to standards (the method tables recommend environments depending on the ASIL).
- The test manager assigns scope to environments in the test strategy; testers synchronise regularly across environments to align objectives, avoid duplication and run each test where it fits the phase.

## 10. AUTOSAR influence [AUT-2.3.1, AUT-2.3.3]

- Project objectives: portability and scalability of software, support for different functional domains, data exchange with non-AUTOSAR systems, an open architecture, dependable systems, partner collaboration, alignment with standards and state-of-the-art technology.
- Classic structure per ECU: hardware-independent application layer (software components), standardised basic software, and the runtime environment in between.
- Effect on testing: components and their integration can be tested early in a virtual environment (SiL) with simulated basic software and runtime environment; on a real ECU the tester can reach the runtime-environment communication to observe and control a component; an AUTOSAR acceptance test (optional) checks conformity at communication and application level; system integration tests can simulate not-yet-implemented functions across ECUs.

## 11. Assignment procedure (practice note)

1. List test objectives from the requirements (customer requirements, fault handling, configuration, diagnostics, interfaces, usability, performance, reliability).
2. For each, read the rating in section 8 and drop any environment rated "-".
3. Check the maturity of the test object and the detail of the test basis (section 7); an environment the project cannot yet feed is not an option now.
4. Among the remaining options pick the cheapest environment that still shows the failure type of interest; keep HiL for what only real hardware shows.
5. Record the choice, the rejected options and why; list what remains for later environments.
