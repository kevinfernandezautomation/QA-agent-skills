# Lifecycle, test levels and security test environment

Read this during Steps 5–6 of the workflow. Sources: ISTQB CT-SEC (2016) sections 2.6.1, 3.1, 3.4.1 and chapter 4; ISTQB CT-STE v1.0.1 sections 3.1.2, 3.2 and 6. Statements marked "(practice note)" are additions beyond the syllabi.

## 1. Factors that shape the approach — AS-2.6.1

Answer each question in the plan; the answers decide the blend of techniques, tools and skills.

| Factor | Question |
|---|---|
| Source of the system | built in-house, outsourced, off-the-shelf, open source? |
| Earlier security testing | what was tested, when, with what result? |
| Policies | what do the security policy and security testing policy require? |
| Risk assessments | which are current, and how old? |
| Technical environment | software type and version, frameworks, languages, operating systems |
| Skills and tools | what can the team do, which tools do they know? |
| Common risks | which risks are typical for this technology (injection, weak authentication, weak encryption, misconfiguration)? |
| Structure | test organisation and project team structure, outsourcing |
| Constraints and assumptions | limited time or resources, no access to environments, assumed earlier testing |

The same weakness type shows up in different technologies with different mechanics (for example data protection for web and mobile differs from a mainframe because of transit over the internet). Plan different security tests for different technologies.

## 2. Security activities per lifecycle model — AS-4.1.2, STE-6.1.1, STE-6.1.2

Security is built into requirements, design and code; it cannot be added by testing or patching afterwards [AS-4.1.1]. Start security testing before the acceptance phase.

**Sequential lifecycle.** Risks: needs written early may change without the requirements being updated, so tests look complete but are stale; tests tend to come late; results are hard to act on at the end.

| Phase | Security test activity |
|---|---|
| Requirements | define and review security requirements; develop the security test approach |
| Analysis and design | review architecture; define major security test objectives; structural and functional perspectives |
| Detailed design | refine tests; first model-based security tests |
| Coding | static analysis and security code reviews; component tests; early integration tests |
| System test | end-to-end transaction security: authentication, data storage, firewalls, procedural controls |
| Acceptance | confirm security requirements and business-process scenarios |
| Deployment | check security configuration of the target environment (for example database access rights) |
| Maintenance | security regression after changes; keep security technology current; monitoring |

**Iterative and incremental lifecycle.** Needs appear in stories, acceptance criteria and models and change during the project; test in the iteration in which a risk is identified; a risk may be too big to mitigate in one short release; the test basis is unstable, so automate repeatable security tests and run regression every iteration [AS-4.1.2, STE-6.1.2]. Options for distributing the work: some security testing in each sprint with a focus that rotates; some in most sprints plus one complete test in a dedicated sprint; everything in one late sprint (behaves like sequential). Agile teams usually have no security specialist, so use enabling teams or hired help while the team owns security.

**DevOps and DevSecOps.** Changes are small and frequent, so split security testing into small tasks with fast feedback; run static analysis on check-in and dynamic scans after a build; decide which security tests run on each pipeline run and which run nightly; avoid starving other quality characteristics; keep security a team responsibility [STE-6.1.2].

**Off-the-shelf products.** Mostly black-box; no code access, so no structural testing; frequent patches; clarify which tests are the vendor's and which the customer's [CT-SEC 3.1.2].

**Open-source based.** Code is visible, but published vulnerabilities expose every user of that version; keep patches current and track published issues [CT-SEC 3.1.2, STE-1.4.1].

**Operations and maintenance.** Environment, middleware, firmware and integrations change. Run periodic security regression tests; prefer end-to-end scenarios with fixed security test conditions over single-function checks; usability or performance enhancements often weaken security controls [STE-6.2.1, AS-4.6.1].

## 3. Test level table — AS-4.4.1, AS-4.4.4, AS-4.5.1, AS-4.5.2, STE-3.2.1, STE-3.2.2, STE-3.2.3

| Level | Test basis | Test objects | Typical defects | Coverage measures |
|---|---|---|---|---|
| Component | risk analysis, security function requirements, detailed design, data models | components, dependencies, source code, database modules | wrong logic, weak input filtering, data and call flow problems, dead code, malicious code | % security requirements, % abuse cases, % critical functions, % code (dead code, back doors), % partitions, findings, tool false positives and negatives |
| Component integration | technical architecture, interface specifications, trust level of components | integrated flows, APIs, configuration, third-party or open-source parts | new attack paths from interactions, missing controls at interfaces, weak configuration | % APIs tested, % component interactions tested, findings, findings that should have appeared at component level, tool efficiency |
| System | security requirements with functional requirements | integrated system in a production-like environment, operational configuration | emergent weaknesses, missing end-to-end controls | % security requirements, % critical scenarios |
| Acceptance | security acceptance criteria (often global) | pre-production system, security processes such as rights control and firewall filtering | gaps between goals and delivery | % security processes or scenarios, % secure configuration items, findings that earlier levels should have found, with severity |

- Component level: also check against secure coding best-practice checklists with a documented risk analysis behind them. Verify correct behaviour of security functions with known specification-based techniques, then look for vulnerabilities (for example fuzzing a component interface).
- Integration: as stubs and drivers are replaced by real components, new paths open. Include tests of the overall security architecture, configured flows, integrated APIs and the access one component has to another.
- Define acceptance criteria before the system is developed or bought.

## 4. Security test environment — AS-3.4.1, STE-3.1.2

| Characteristic | Plan decision |
|---|---|
| Isolated | filtered communication or full separation of the system and its dependencies, depending on malware and damage risk; mandatory for destructive tests and untrusted code |
| Complete / representative | same versions, configuration, operating systems, networks, middleware, databases, browsers, access rights, co-existing applications and data as the target |
| Productive | contains tools to plan, prepare, run and report tests, manual or automated |
| Recoverable (restorable) | snapshots or rebuild steps so tests can repeat and corruption can be undone |

- Separate development, test and production, and keep real production data out of test; use engineered or obfuscated data. Regulations often demand this.
- Security tests have risks that other tests lack: destructive tests, contamination of the system under test, data corruption or leakage. Estimate the architecture, interfaces and behaviour of the system under test to size the isolation needed.
- Environment readiness checklist (practice note): isolation verified; tools installed and licensed; test accounts per role created; data prepared and obfuscated; baseline snapshot taken; monitoring and alerting teams informed; contacts for stopping the test known.
