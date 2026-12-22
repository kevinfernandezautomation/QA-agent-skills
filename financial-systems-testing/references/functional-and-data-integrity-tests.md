# Functional and data integrity tests for financial systems

Read at Steps 1 and 5 of the workflow. Citations: [FT-1.1.1] objectives, [FT-1.1.3] key systems and workflows, [FT-1.2] domain knowledge, [FT-5.1] functional testing. Statements marked "(practice note)" go beyond the syllabus. Use test-design to derive the concrete test cases from the focus areas below; the figures are artificial illustrations.

## 1. What functional testing must achieve here

Financial systems handle sensitive financial data and real monetary transactions, so the cost of failure is very high; functional testing must be comprehensive, compliant and risk-based, cover critical business flows, and rely on solid domain knowledge and awareness of regulations and risks [FT-5.1]. Black-box techniques play a key role in demonstrating functional correctness [FT-5.1]. The objectives to keep in view are accurate calculations with defined precision and tolerance, regulatory compliance, data integrity and security [FT-1.1.1].

## 2. Focus areas

| Area | What to test (practice note) | Technique to hand to test-design |
|---|---|---|
| Calculations | Interest, fees, tax, currency conversion, premiums, benefits, instalments, balances; the order of operations; rounding mode and rounding point; precision and units; tolerance for comparisons | Equivalence partitioning, boundary value analysis, decision tables, domain testing, metamorphic relations |
| Limits and thresholds | Per-transaction, daily, monthly and product limits; minimum and maximum amounts; age, term and tariff bands; the value exactly at the limit and next to it [FT-5.1] | Boundary value analysis, equivalence partitioning |
| Transaction lifecycle | States such as initiated, authorised, pending, posted, settled, rejected, reversed, expired; allowed and forbidden transitions | State transition testing, scenario-based testing |
| Duplicates and retries | Same request sent twice; timeout then retry; message replay; partial failure | Error guessing, scenario-based testing |
| Time and calendars | Cut-off times, business days, holidays, value dates, time zones, end of day, month and year processing, leap years | Boundary value analysis on dates, scenario-based testing |
| Rules with many conditions | Eligibility, pricing, risk classification, approval routing, fee waivers | Decision table testing |
| Permissions and approvals | Who may initiate, approve, release; four-eyes rules; separation of duties; delegations | Decision tables, CRUD-style role matrices |
| Customer-facing information | Statements, notices, confirmations, disclosures: amounts, dates, wording and language | Checklists, scenario tests |
| Reports and regulatory submissions | Content, totals, format, deadline, resubmission | Scenario-based testing, reconciliation |
| Data conversion and migration | Mapping, truncation, precision loss, status mapping, open items at cut-over | Reconciliation, back-to-back testing |

## 3. Expected results and oracles

- Take the expected value from the specification, the product terms, the regulation text or a trusted independent calculation, never from the system's own output [FT-5.1]. Write the formula and the rounding rule beside the value (practice note).
- Where no specification exists, test input-output relationships and the assumptions for variable inputs with a domain expert, and record the expected result as assumed until confirmed [FT-5.1, FT-1.2].
- Compare monetary values exactly or within a stated tolerance; never with unstated floating-point comparison (practice note).
- Domain knowledge decides many expected results (day-count conventions, value dates, fee rules); mark each such result with its source or the name of the expert who must confirm it [FT-1.2].

## 4. Approaches to checking calculation results

The functional testing section of the syllabus presents approaches for checking calculations and results, with their advantages, disadvantages and challenges [FT-5.1]. Two are worth planning for explicitly.

- **Domain-knowledge-based checking of results**: a qualified tester judges result values from domain knowledge without working out every calculation in full. Test cases verify input-output relationships, test the assumptions behind variable inputs, apply limit values (for example exceeding the transfer limit) and use exploratory testing to find calculation defects. Strengths: quick execution, broad coverage, low overhead. Weaknesses: it cannot be built into automation frameworks or delivery pipelines, and it needs strong qualifications and domain knowledge [FT-5.1].
- **Back-to-back testing**: execute two variants (for example the old and the new system, or an implementation and an independent model) with the same inputs, compare the outputs and analyse each difference. Practice note: classify every difference (defect in the new variant, defect in the reference, accepted change, rounding within tolerance) and record the decision.

## 5. Exploratory testing for calculation defects (practice note)

Use short charters (see exploratory-testing), for example: "Explore the repayment calculation with unusual terms, early repayment and rate changes to discover wrong amounts or rounding drift". Error guessing candidates: negative and zero amounts, the smallest unit, very large amounts, repeated small operations that accumulate rounding error, currency pairs with unusual decimals, changes of rate in the middle of a period, leap day, month end on a weekend.

## 6. Data integrity and reconciliation

Transaction records and financial data must remain consistent, accurate and uncorrupted across databases and integrated systems [FT-1.1.1]. Practice note on tests:

| Check | Idea |
|---|---|
| Record-level | Every source record appears once in the target with the same key, amount, currency and status |
| Balance-level | Opening balance + postings = closing balance for each account and period |
| Control totals | Counts and sums per batch, per day and per product agree between systems |
| Double-entry | Debits equal credits for every transaction and for the ledger as a whole |
| End to end | A transaction followed from entry through each system to the report shows the same values and a continuous audit trail |
| Exceptions | Rejected, held and duplicate items appear in an exception list, not silently dropped |
| Tolerance | Differences within the stated rounding tolerance are explained, others are defects |

Plan reconciliation as part of every multi-system workflow test and as a post-run check for migrations; define tolerance and matching keys up front.

## 7. Typical workflows and test ideas by system type (practice note)

| System | Workflow | Test focus |
|---|---|---|
| Payments | Initiation, validation, authorisation, clearing, settlement, confirmation, return | Limits, duplicates, cut-off, status mapping, screening, charges, return and reversal handling |
| Accounts and deposits | Opening, funding, interest, statements, closing | Balances, interest accrual, fees, dormant accounts, closing with open items |
| Lending | Application, scoring, approval, disbursement, repayment, arrears, closing | Scoring rules, repayment schedule, early repayment, penalties, restructuring |
| Cards | Issuance, authorisation, clearing, disputes, limits | Authorisation rules, limits, currency conversion, chargeback flow |
| Investments and trading | Order entry, validation, execution, allocation, settlement, valuation | Order states, price and quantity checks, time stamps, corporate actions, valuation |
| Insurance | Quote, issue, endorsement, claim, payout, renewal | Premium and benefit rules, eligibility, claim states, payout limits |
| Pensions and leasing | Contributions or instalments, valuation, benefit or residual calculation | Long-term calculations, date arithmetic, rule changes over time |
| Reporting and ledgers | Postings, closing, consolidation, submissions | Balances, classification, period closing, report totals |

Keep the table generic: use the product terms of the actual system instead.
