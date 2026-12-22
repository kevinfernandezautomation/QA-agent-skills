# MBT test implementation, execution, adaptation, change handling and deployment

Read this during Steps 8 and 9 of the workflow. Sources: ISTQB CT-MBT v1.1 chapter 4 (sections 4.1 to 4.2) and chapter 5 (sections 5.1 to 5.2). Statements marked "(practice note)" are additions beyond the syllabus.

## 1. High-level and low-level test cases — MBT-4.1.1

| Aspect | High-level test case | Low-level test case |
|---|---|---|
| Values | No concrete implementation-level input data or expected results | Concrete input data and expected results |
| Steps | Not specified in fine detail; sequences of coarse test actions | Very detailed steps |
| Data form | May name equivalence partitions instead of representatives | Representative values chosen |
| Audience | Review by business analysts | Direct execution by testers or tools |

The model may contain several abstraction levels, serving different work products and different stakeholders.

To move from high-level to low-level, add complete test actions, concrete and complete input values and concrete expected values. The additions can be stored in the model (as documentation of its work products, actions, verifications and data) or outside it, for example in a data table that maps abstract values to concrete ones.

Practice note, mapping table:

| Abstract value (in the model) | Concrete value (in the test) | Source of the value |
|---|---|---|
| quantity in valid range | 50 | representative of the partition |
| quantity at upper limit | 99 | boundary value |
| approver user | a named test account | test data set |

## 2. Kinds of test execution — MBT-4.1.2

- **Manual**: generate the tests in a format a person can follow; it helps to export them to the test management tool.
- **Automated**: generate in an executable form, either by converting directly into scripts for the execution tool or by using an adaptation layer, a wrapper around the test object similar to keyword-driven testing. The layer separates test design from details that depend on the version, variant or configuration of the system. The generated scripts can be published to the test management tool.
- **Offline MBT**: scripts with expected results are generated first and executed afterwards.
- **Online (on-the-fly) MBT**: generation and execution run together; every step is generated after the previous one has been executed, so execution results can influence the path through the model.

Choice (practice note): offline gives repeatable, reviewable tests and fits regression; online fits long exploratory sequences and nondeterministic systems where the next step depends on the actual result, but needs a more complete oracle in the tool and is harder to reproduce, so log the path.

## 3. Test adaptation — MBT-4.2.1

Adaptation closes the gap between the abstraction of the model and the concrete interfaces and data of the test object.

**Manual execution.** Document the generated tests so they are complete: concrete values (for example representatives of boundary values), full steps, expected results. The result is a manual test script ready for use.

**Automated execution.** Integrate the generated work products into the execution framework, supporting keyword-driven and data-driven testing.

*Keyword-driven*: the keywords are defined in the model and used in the generated tests. To get working scripts:
1. Export the tests as scripts in the language of the execution tool, by hand or with an exporter.
2. Implement the keywords in that language (by the test automation specialist or the developer).

*Data-driven*: the model carries abstract input data and expected results (for example derived from equivalence partitions). To get working scripts:
1. Provide the concrete inputs and expected results, in a table or spreadsheet.
2. Link the data of the model to the concrete data in the execution tool or harness.

**Preconditions between scripts.** Each script assumes initial preconditions. To chain scripts, either let the postconditions of one script serve as the preconditions of the next (not always possible), or set up the precondition at the start of each script (the more robust choice, practice note).

**Timing.** Prepare the adaptation while modeling, writing the adaptation specification at the same time as the model elements.

Adaptation specification (practice note):

| Model element or keyword | Operation on the test object | Parameters | Observation for the verdict |
|---|---|---|---|
| submit | call the submit operation of the interface | request ID | status of the request |

## 4. Impact of changes — MBT-4.1.3

Changes are to be expected. Decide what to update with this table.

| Change | Model | Selection criteria | Test data | Adaptation layer | Notes |
|---|---|---|---|---|---|
| Requirement, test object or its environment changes behavior | Update (actions, conditions and expected results, data) | May need revision | Update | Update, if it exists | Regenerate, then review the difference in the generated tests |
| Interface changes but the functional behavior does not (a small change in the user interface) | No change | No change | No change | Update only | The reason to keep the adaptation layer thin and separate |
| Test objective or test conditions change | Update | Update | Check | Check | Re-decide the criteria and their reasons |

Change process: impact analysis, exploration of options, application of the change to the work products, and review [MBT-4.1.3]. Every change to the model propagates to all generated tests that depend on the changed element, so review each change carefully before applying it [CT-MBT 1.1.2].

Steps for a change request (practice note):

1. Identify the affected requirements, then the model elements linked to them.
2. List the tests that trace to those elements (the traceability from Step 7).
3. Change the model; re-run the model quality checks.
4. Regenerate with the same criteria; compare the new test set with the old one; mark tests as new, changed, unchanged or obsolete.
5. Update data and adaptation; run the changed and the affected unchanged tests.
6. Update the coverage report and the traceability.

## 5. Good practices when deploying MBT — MBT-5.2.1, MBT-5.2.3

- Place the MBT process and its tools in the existing development process, test process and tool chain.
- Configuration management for all MBT work products: test basis, models and selection criteria, test cases and scripts, adaptation layer. Versioning is mandatory for a working development and deployment process.
- Integrate test generation with continuous integration, especially when MBT supports continuous regression testing.
- Integrate with requirements and backlog management: it should be traceable which tests from which model version with which test objective were used for a backlog item.
- Integrate tools: configuration management, requirements management, test management and test automation. Typical chain: modeling tool with simulator and requirements traceability; generator applying criteria to the model; export of generated tests and trace links to test management and automation framework; configuration management for model and adaptation layer.
- Establish acceptance of the method in the teams who will work with it [CT-MBT 1.2.1]. Plan the roles: testers may own the model, but in agile teams it can be a shared responsibility; developers are interested when generated scripts run in continuous integration [CT-MBT 1.3.1].

## 6. Metrics and KPIs — MBT-5.1.3

Measure the progress and results of MBT with objectives set in advance. Candidates:

| Metric | Why it matters |
|---|---|
| Requirements managed and traced into the model; requirements coverage by generated tests (%) | Completeness of the link and of the tests |
| Size and complexity of the model | Maintainability and review effort |
| Number of generated test cases or scripts; per person-day | Productivity |
| Defects found in the requirements during modeling | Early value |
| Reusability level of model elements between projects | Savings |
| Level of use of the models by business, development and testing | Communication value |
| Efficiency gain against earlier test design: productivity and defect detection | Return |

## 7. ROI factors, objectives and costs — MBT-5.1.1, MBT-5.1.2, MBT-5.2.2

**Savings and benefits to weigh:** early requirements validation; less test design effort by reusing work products and avoiding redundancy (all paths integrated and redundancy-free in one model); less implementation effort through generated work products; earlier defect identification and faster time to market; support for test management through generation strategies and filters; possibly fewer test cases; better design quality, coverage, consistency and traceability.

**Costs to weigh:** introduction costs for the organization (assessment of resources, evaluation of approaches and tools, methods and processes, integration, reporting, archiving, guidelines, training, licences) and for the project (project guidelines, initial model, transforming existing assets, migrating models); recurring costs through the test process (licences and maintenance, training new members, checking testability of the basis, planning models, modeling, refactoring and validating models, choosing criteria, generating tests, developing the adaptation layer, executing, monitoring model quality, traceability of defects, archiving, documenting knowledge).

**Match the approach to the organizational objective** [MBT-5.1.2]:

| Objective | MBT focus | Means |
|---|---|---|
| Better test quality | Better design methods and coverage, traceability, automation that avoids human error | Separate models for design and for testing; defined abstraction level; automated generation and execution; well-defined selection criteria |
| Less effort | Process automation, traceability | Shared and reused models; generated work products; efficient selection criteria |
| Better communication | An approach at the abstraction level of the stakeholders | High-level, business-oriented models for analysts; detailed ones for testers |

Conflicting objectives can be resolved with different models for different test objectives.

Deployment path (practice note, following the adoption stages of the syllabus): awareness of improvement objectives; interest; evaluation against the project context; a pilot with defined KPIs; adoption with training and process change. Do not start by buying a tool; start from measurable objectives, because MBT affects the whole test process and needs management support [MBT-1.1.2].
