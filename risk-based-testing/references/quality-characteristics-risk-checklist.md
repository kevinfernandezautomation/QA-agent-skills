# Quality characteristics risk checklist

Use this file in **Workflow Step 2** to sweep every test item across all product quality characteristics, and in **Step 6** to pick the test types, earliest test levels and static testing that address each characteristic.

Basis: product risks relate to product quality characteristics such as those of ISO/IEC 25010 (CTFL 5.2.2). The model below is the ISO/IEC 25010:2023 product quality model as summarised in CTAL-TA v4.0 Appendix F. CTFL 2.2.2 lists the same non-functional characteristics under the earlier names usability and portability, noting that they are also known as interaction capability and flexibility; the earlier names are shown here in parentheses. The test analyst categorises product risks by the quality characteristic they affect (CTAL-TA 2.1).

The **risk prompts** are generic questions written for this skill (practice note). They are prompts, not a closed list: add risks they do not cover.

## How to use

1. For each test item `TI-n`, go through sections 1–9 below and then section 10 (cross-cutting).
2. For each prompt whose answer is "yes" or "unknown" and whose failure would matter, write a product risk statement: `[what could be wrong] in [test item] → [consequence] for [who]`.
3. If a characteristic yields no risk for a test item, record a one-line reason and say which case it is: *not applicable* (e.g., "no user interface — interaction capability not applicable") or *applicable, no significant risk* (e.g., "unchanged code; maintainability covered by routine static analysis"). Group test items that share the same reason.
4. Tag each risk with the characteristic and sub-characteristic names used here. If a risk spans two characteristics (e.g., a cause in the target environment and a consequence for ease of use), tag the one whose test type will mitigate it first and name the second.

---

## 1. Functional suitability

Sub-characteristics: functional completeness, functional correctness, functional appropriateness.

Risk prompts:
- Could a specified task, rule, variant or user objective be missing or only partly implemented?
- Are there calculations, conversions, rounding, precision or aggregation that could be wrong?
- Are there input domains with limits or ranges, or several interacting input variables?
- Are there business rules with many conditions or combinations of conditions?
- Does behaviour depend on the current state or on the order of events?
- Is invalid or unexpected input handled correctly?
- Do the implemented functions actually help users accomplish their tasks, or do they add unnecessary steps?

Mitigation guidance from the syllabus (CTAL-TA 4.1):
- **Completeness**: address it early by reviewing requirements or by discussing user stories and acceptance criteria; test it dynamically at system, system integration and acceptance test levels; behaviour-based techniques such as scenario-based testing fit well; traceability from test basis to test conditions to test cases is needed to show completeness.
- **Correctness**: needs a test oracle that gives detailed expected results; can be tested at any level, but most of it belongs in component and component integration testing (shift left); all black-box, experience-based and collaboration-based techniques are suitable.
- **Appropriateness**: user interface design reviews; dynamic testing from system and acceptance testing onwards, or demonstrations in iterative development; exploratory and collaboration-based testing are the best fit, with behaviour-based techniques also suitable.

## 2. Performance efficiency

Sub-characteristics: time behaviour, resource utilisation, capacity.

Risk prompts:
- Could response or processing times exceed what users or connected systems tolerate, at normal or peak load?
- Could resource use (memory, storage, connections, processing) grow over time or with data volume?
- Are there capacity limits (concurrent users, transactions, records, throughput) that the change could approach?

Mitigation guidance: often evaluated best through scripted system tests, because the interaction of internal components matters (CTAL-TM 1.4.1); some non-functional testing can start at component test level as a form of shift left (CTFL 2.1.5). Deeper treatment: ISTQB Performance Testing and Technical Test Analyst syllabi (CTAL-TA Appendix F).

## 3. Compatibility

Sub-characteristics: co-existence, interoperability.

Risk prompts:
- Is data exchanged with other components or systems, and could its format, encoding, units, version or meaning be transformed or interpreted wrongly?
- Could communication flows or protocols fail, or behave differently when the partner answers with an error, late, or not at all?
- Must the exchange comply with a published interface standard?
- Could the test object interfere with, or be disturbed by, other software sharing its environment?

Mitigation guidance (CTAL-TA 4.4): interoperability testing is usually done during integration testing (component integration or system integration). Data-based techniques suit the exchanged data, behaviour-based techniques suit interpretation and use of the data and end-to-end functionality, rule-based techniques suit data transformations; experience-based techniques complement them. Co-existence testing is covered by the Technical Test Analyst syllabus.

## 4. Interaction capability (usability)

Sub-characteristics: appropriateness recognisability, learnability, operability, user error protection, user engagement, inclusivity, user assistance, self-descriptiveness.

Risk prompts:
- Could intended users fail to complete key tasks effectively, efficiently or satisfactorily?
- Could users make errors the system does not prevent or help them recover from?
- Could users with disabilities, or with different languages or cultural backgrounds, be unable to use the system (accessibility)?
- Is a required accessibility conformance level stated or implied?
- Could first-time or infrequent users fail to understand what the system does or how to use it?
- Could tasks become hard to complete in some intended contexts of use or target environments (e.g., small screens, other input methods, changed display or text settings)? If the cause is the environment, also sweep flexibility (adaptability), section 8.

Mitigation guidance (CTAL-TA 4.2): usability reviews (informal to inspection, with criteria tailored to user groups and context of use); usability test sessions with representative users performing predefined tasks; user questionnaires; accessibility testing against the required conformance level. For some characteristics such as usability, system testing in a representative environment is preferable (CTFL 2.2.1). Deeper treatment: ISTQB Usability Testing syllabus.

## 5. Reliability

Sub-characteristics: faultlessness (formerly maturity), availability, fault tolerance, recoverability.

Risk prompts:
- Could failure of a dependency, network or resource cause a crash or data loss instead of controlled degradation?
- Could data be left inconsistent after an interruption, restart or partial failure?
- Could the system degrade or fail during long or continuous operation?
- Is there an availability or recovery-time expectation?

Mitigation guidance: deeper treatment in the Technical Test Analyst syllabus (CTAL-TA Appendix F).

## 6. Security

Sub-characteristics: confidentiality, integrity, non-repudiation, accountability, authenticity, resistance.

Risk prompts:
- Could data or functions be reached by someone not authorised to do so?
- Could input be crafted to change behaviour, data or access rights?
- Could data be altered without detection, or actions be performed without a reliable record of who did them?
- Could identities be spoofed or sessions hijacked?
- Does the change add new interfaces, data stores, permissions or third-party components (new attack surface)?

Mitigation guidance: security risks may need a combination of static and dynamic testing, for example an architecture review plus dynamic testing of the integrated system for vulnerabilities (CTAL-TM 1.3.4). Deeper treatment: ISTQB Security Tester and Technical Test Analyst syllabi (CTAL-TA Appendix F).

## 7. Maintainability

Sub-characteristics: modularity, reusability, analysability, modifiability, testability.

Risk prompts:
- Is the changed area complex, duplicated or tightly coupled, so that future changes are likely to introduce defects?
- Is the test object hard to observe, control or isolate for testing?

Mitigation guidance: maintainability can often be evaluated more effectively and efficiently by static code analysis or code review than by dynamic testing (CTAL-TM 1.4.1, 1.3.4). Deeper treatment: Technical Test Analyst syllabus (CTAL-TA Appendix F). Practice note: poor testability also raises the likelihood rating of other risks in the same test item, because defects there are harder to detect.

## 8. Flexibility (portability)

Sub-characteristics: adaptability, scalability, installability, replaceability.

Risk prompts:
- Must the test object run on several target environments (hardware, operating systems, platform versions, runtime versions, screen sizes, configurations)?
- Could installation, update, uninstallation or reconfiguration fail, leave residue, or leave the system unusable?
- Is installation or update performed by end users, and could they fail to do it correctly?
- Must the system scale up or out as load grows?
- Must it replace another product, or be replaceable, without loss of function or data?

Mitigation guidance (CTAL-TA 4.3): for adaptability, identify the target environments early (e.g., supported operating system and browser versions) and cover their combinations, often with combinatorial testing; depending on the product risk, run smoke tests or a fuller test suite on each target environment. Adaptability defects can also limit ease of use, for example on different screen sizes; monitor environment-specific defects and support the tests with automated cross-platform testing. Installability testing checks that installation works across environment configurations, that the test object works after installation or update, that installing, uninstalling and updating is easy for users (including a review of the installation documentation), and permission-related behaviour. Scalability is covered in the Performance Testing syllabus and replaceability in the Technical Test Analyst syllabus (CTAL-TA 4.3).

## 9. Safety

Sub-characteristics: operational constraint, risk identification, fail safe, hazard warning, safe integration.

Risk prompts:
- Could a failure of the test object itself endanger human life, health, property or the environment?
- Is there a safe state the system must reach on failure, and could it fail to reach it?
- Must the system warn about hazards, or stay within operational limits?

Indirect consequences (e.g., a person relying on a service that is delayed or lost) are not safety risks by themselves: rate them as impact under the characteristic that fails, and ask about the system's safety classification (practice note; `risk-assessment.md` §8).

Mitigation guidance: if a safety risk in this sense is plausible, flag the need for a heavyweight technique (CTAL-TM 1.3.5) and for checking which techniques and coverage the applicable safety standard prescribes (CTAL-TM 1.3.4; CTAL-TA 3.5.1). All transitions coverage should be the minimum for state transition testing of mission- and safety-critical software (CTFL 4.2.4), and a high level of independence of testing may be needed (CTFL 1.5.2). Deeper treatment: ISTQB Automotive Software Tester syllabus (CTAL-TA Appendix F).

## 10. Cross-cutting prompts (any characteristic)

- **Regression** (CTFL 2.2.3): could the change adversely affect unchanged parts of the same component, other components, connected systems or the environment? Regression is not a quality characteristic: tag the risk with the characteristic of the unchanged behaviour that could break (often functional correctness) and add "(regression)" (practice note).
- **Maintenance triggers** (CTFL 2.3): does the change include an environment upgrade or platform migration, data conversion or migration from another application, or retirement requiring data archiving, restore and retrieval?
- **Test basis quality** (CTAL-TA 2.1): is the specification for this test item incomplete, ambiguous or changing? (Raises likelihood; also record the gaps as by-products.)
- **Legal, regulatory and contractual obligations**: could non-compliance result from a failure? (Raises impact.)

## Summary table: where each characteristic is typically mitigated

Practice note: a quick-reference condensation of the mitigation guidance above; the cited sections remain the authority.

| Characteristic | Typical test types and approaches | Earliest useful test level | Static testing contribution |
|---|---|---|---|
| Functional suitability | Functional, black-box, experience-based, white-box at component level | Component | Reviews of requirements, user stories and acceptance criteria |
| Performance efficiency | Non-functional (performance), scripted system tests | Component for algorithms; system for end-to-end behaviour | Architecture and design review, static analysis |
| Compatibility | Interoperability testing, co-existence testing | Component integration / system integration | Interface specification review |
| Interaction capability | Usability reviews, usability test sessions, questionnaires, accessibility testing | System, acceptance | Usability review of designs and prototypes |
| Reliability | Non-functional (reliability), failure and recovery tests | Component integration / system | Design review, static analysis |
| Security | Non-functional (security), static analysis, review, dynamic vulnerability testing | Component (static analysis) / system | Architecture review, code review, static analysis |
| Maintainability | Static analysis, code review | Component (static) | Primary mitigation |
| Flexibility | Adaptability testing (combinatorial over environments), installability testing, smoke tests per environment | System | Review of installation documentation |
| Safety | As required by the applicable standard; heavyweight analysis | All levels | Formal reviews, hazard analysis |
