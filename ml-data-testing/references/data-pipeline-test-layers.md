# Data pipeline test layers

Read this at step 8 of the workflow. Source: ISTQB CT-AI v2.0 section 5.1.3 (AI-5.1.3), with 3.2 and 3.1.2 for context. Statements marked "(practice note)" go beyond the syllabus.

The data pipeline turns raw data into the form the model needs, for training and for prediction. Testing it protects data quality across the whole ML workflow. The syllabus describes a layered approach.

## 1. Layers

| Layer | Purpose | What to test | Example checks (practice note) |
|---|---|---|---|
| Design review | Find problems before code exists | Pipeline design reviews in the design phase. What to examine is a practice note: data flow, validation and error handling design, security of data paths | Each transformation has an owner and a specification; failure paths are defined |
| Component testing | Verify each part alone | Ingestion components, transformation scripts, sensor interfaces; implementation of data validation rules; error handling; vulnerabilities that could let malware or poisoned data in. Methods: code review, static analysis, hardware-specific tests for data capture | A transformation given each boundary value of its input range; a malformed row is rejected or quarantined, not silently passed |
| Component integration testing | Verify the flow across internal interfaces | That data is interpreted correctly as it moves between components; mismatched interfaces; wrong assumptions between components | Units, time zones, encodings and category codes agree between producer and consumer |
| System testing | Verify the assembled pipeline | Smoke test of basic function; functional tests of requirements, transformations and routing; non-functional tests of performance under load, scalability with growing volume, security that protects data integrity; fault injection with defective inputs; back-to-back testing of the operational pipeline against the training pipeline | See the fault injection list below |
| System integration testing | Verify interaction with the outside | Data sources, storage platforms, monitoring tools and downstream consumers, including the ML model | The model receives features in the form it was trained on |
| Testing in production | Verify on the live data stream | Back-to-back testing to confirm performance is the same or better than previous versions; A/B testing of new pipeline versions against a baseline, with confirmation of no degradation; continuous monitoring of behaviour and defects | New pipeline version runs beside the old one on the same live data and the outputs are compared |
| Configuration management review | Verify that the right things are used | Correct pipeline code versions, configurations and datasets in training, testing and production | Version identifiers of data, code and settings are recorded with every training run |

## 2. Fault injection ideas (practice note)

Fault injection measures robustness by feeding defective inputs and checking that data integrity is kept [CT-AI 5.1.3].

| Fault | Expected behaviour to specify |
|---|---|
| Missing field, empty file, truncated record | rejected or quarantined with a logged reason; no partial load |
| Wrong type or out-of-range value | handled as the constraint rules say (reject, repair or flag) |
| Duplicate batch delivered twice | loaded once, or flagged |
| Changed column order, renamed or added column | pipeline stops or maps explicitly; no silent shift of values |
| Late, out-of-order or missing feed | defined waiting time, alert, no stale data presented as fresh |
| Encoding, locale, unit or time-zone change | detected, not silently converted |
| Sensor out of service or stuck value | flagged; downstream model receives a defined "unavailable" state |
| Deliberately poisoned records in a test feed | detected by validation, or at least by monitoring |

## 3. Training pipeline versus operational pipeline [AI-5.1.3]

| Aspect | Training pipeline | Operational pipeline |
|---|---|---|
| Typical nature | exploratory, often a prototype | production-grade |
| Testing priority | data integrity | reliability, performance, maintainability |
| Typical depth | component tests of transformations, constraint tests, back-to-back baseline | all layers, with monitoring and rollback |

## 4. Training and operation must agree (practice note)

Many data defects appear as a difference between the pipeline used for training and the one used for prediction. Run the same sample records through both and compare the resulting features value by value; any difference beyond an agreed tolerance is a defect (back-to-back testing). Check scaling and encoding parameters are stored with the model and applied unchanged, and that production efficiency changes did not alter the logic [CT-AI 3.2.1].

## 5. Reporting pipeline results

For each layer report: tests planned, executed, passed, failed; the findings with IDs; and the risk (R-n) each layer addresses. A layer that was only reviewed on paper is reported as "reviewed, not executed".
