# Model documentation review, deployment tests and development risks

Read this at step 2 (documentation) and step 9 (deployment) of the workflow. Source: ISTQB CT-AI v2.0 sections 6.1.2, 7.1.1 and 7.1.2 (AI-6.1.2, AI-7.1.1, AI-7.1.2). Statements marked "(practice note)" go beyond the syllabus.

## 1. Model documentation review [AI-6.1.2]

Source code cannot be read like conventional code: machine-generated code is hard to understand, the model is a black box, it depends on data, and it is updated often. Documentation is therefore what developers, testers and regulators mainly rely on to understand, assess and trust the model, and it carries the transparency of the system. For high-risk systems a documentation audit is often a precondition of deployment. Documentation frameworks exist for models (summaries of intended use, evaluation results and ethical considerations) and for datasets (motivation, composition, collection, uses).

Use the typical content below as a checklist. Mark each item present, partial, missing or not applicable.

| Category | Items to look for |
|---|---|
| General | identifiers, description, developer, version, date, contact, licence, hardware needs |
| Design | assumptions, technical decisions, the ML algorithm |
| Usage | intended purpose and uses (main and other), users, whether the model keeps learning in operation, known bias, ethical and safety considerations, transparency measures, decision thresholds, target platform, expected data drift and concept drift |
| Datasets | feature list, origin and collection method, availability, preprocessing applied, how each dataset is used, content and labels, size, privacy and security handling, bias and fairness assessment, usage restrictions |
| Testing | description of the test dataset, evidence that testing was independent, results, and which kinds of test were done (functional, adversarial and others) |
| Functional | metrics used, validation data, thresholds, measured performance |
| Non-functional | scalability, reliability, availability, efficiency (latency, resource use), maintainability, AI robustness |
| Operational | deployment plan and environment, computational resources, monitoring metrics and alerts, retraining strategy, model update and rollback plan, deprecation plan, security (adversarial risks), explainability methods |

Aims of the review: find missing information, inaccuracies and inconsistencies; improve clarity and readability; improve maintainability; provide enough information for test and deployment activities; confirm that relevant regulatory requirements are met.

Findings record (practice note):

| ID | Category | Item | Status | Effect on testing | Needed from |
|---|---|---|---|---|---|
| DOC-1 | Functional | threshold for the positive class | missing | cannot fix the decision point of the evaluation | model owner |

Check consistency between sections, not only presence: the metric and threshold in the usage section must agree with those in the functional section, the dataset named in the testing section must be the one in the datasets section, and the version described must be the version delivered (practice note).

## 2. Deployment tests [AI-7.1.2]

Deployment testing checks that the ML system works correctly and reliably in its target environment (cloud, edge device, mobile device). Each test type addresses a specific risk.

| Test type | Verifies | Notes and checks (practice note where marked) |
|---|---|---|
| Installability testing | the system installs, configures and uninstalls in every supported environment, including dependencies such as GPU drivers, framework compatibility and installation scripts | one run per supported environment; clean and upgrade install |
| Rollback testing | the system can return to a previous stable state after a degraded or failed deployment; may cover only the model or the whole system including the data pipeline | must be done before deployment, to confirm rollback readiness; check that the data pipeline version matches the restored model |
| Canary testing | a new model released to a small share of production traffic (for example 5% of users) behaves acceptably under live conditions; real-time metrics such as latency, accuracy and error rates are watched | define stop criteria and the traffic increase steps in advance (practice note) |
| Shadow testing | the new model runs in parallel with the current one on the same live requests, without affecting live responses; compares old and new in a controlled, low-risk way; can reveal performance regression and data drift | store both outputs for analysis; no side effects from the shadow model (practice note) |
| Model conversion testing | after conversion from the training format to a deployment format, the model keeps acceptable predictive accuracy, consistent behaviour and efficiency (inference speed, memory use) | compare converted and original on the same test dataset; use back-to-back testing (practice note) |
| Cross-device testing | the system performs correctly on all intended targets, from mobile and edge devices to cloud servers | the same test dataset on each target; compare metrics and latency |
| API testing | the system exposes well-defined, standards-compliant interfaces; correct handling of requests and responses, error messages, and workflows that connect with outside parties (data sources, client applications, the pipeline) | include invalid and oversized inputs and timeouts (practice note) |

Also usable (practice note): smoke testing after each deployment, to catch an immediate failure, and regression testing of unchanged behaviour after the update [CT-AI 6.1.1]. Confirmation that ML functional performance is unchanged when the model is embedded in the complete system, especially after a deliberate change such as compression, is system testing (see ai-system-testing).

## 3. ML development risks and mitigations [AI-7.1.1]

These risks come from the tools, configuration and implementation used to build the model, not from the model itself.

| Risk | Mitigation |
|---|---|
| Incorrect or unintended use of framework or library interfaces | API testing |
| Sub-optimal framework selection | framework suitability review |
| Algorithm, model or framework introduces systemic unfairness | testing for bias |
| Defective framework installation or build | smoke testing |
| Defective evaluation by the framework | review of the evaluation code; cross-check results against manual benchmarks |
| Defect in a library the framework uses; defective algorithm implementation | ML functional performance testing; back-to-back testing |
| Framework is hard to use | usability testing |
| Framework responds slowly | performance testing |
| Security vulnerabilities in the framework | security testing |

For each risk that applies, add a line to the risk-to-test plan with an owner, because they are often outside the model team (practice note).
