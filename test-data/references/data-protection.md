# Data privacy and data protection in test data

Read at Steps 3 and 5 of the workflow. Citations: [FT-4.3] data privacy and data protection in finance testing, [TA-1.3.5] test data requirements (confidentiality). The classes and methods below are general; the same principles apply outside finance. Statements marked "(practice note)" go beyond the syllabi. This is testing guidance, not legal advice: where a regulation applies, ask the data protection officer or legal owner.

## 1. Two ideas to keep apart

- **Data privacy** is about handling personal and financial information correctly over its whole life, from collection through use, storage and sharing to deletion, as the law, regulators and the organisation require [FT-4.3].
- **Data protection** concerns safeguarding sensitive information, especially in test environments [FT-4.3].

For test data this means: real production data should be avoided unless it is strongly masked or anonymised under strict controls, and wherever possible synthetic, anonymised, pseudonymised or masked data should be used [FT-4.3]. Where required, observe data protection regulations such as GDPR in the European Union and HIPAA in the United States [TA-1.3.5].

## 2. Terms used by the syllabus

| Term | Meaning | Note |
|---|---|---|
| Synthetic data | Made-up data with controlled variability, shaped to reflect production patterns, distributions and outliers | May overlook defects that appear only with real-world data [TA-1.3.5] |
| Pseudonymised data | Personal information replaced by artificial identifiers | Related records stay linked; the mapping must be protected [TA-1.3.5] |
| Anonymised data | Identifiable information about individuals removed | Cannot be turned back into the individual [TA-1.3.5] |
| Masked data | Sensitive values obscured or altered while preserving test usability [FT-4.3] | The masking method decides how safe and how usable it is |

## 3. Classify first

Classify the data by sensitivity so that appropriate controls can be applied [FT-4.3]. A starting scheme (practice note):

| Class | Examples | Default rule for test environments |
|---|---|---|
| Restricted | Credentials, keys, tokens, full card or account numbers, government identifiers, health data | Never copied from production; synthetic or tokenised only; secrets never in data files or logs |
| Personal | Names, addresses, contact details, dates of birth, device and online identifiers, transaction history tied to a person | Pseudonymised, anonymised or synthetic; access restricted |
| Confidential business | Prices, contracts, internal ratings, institution information | Masked or synthetic; access restricted |
| Internal / non-sensitive | Reference tables, product catalogues, configuration | May be copied; check for hidden sensitive columns |

Classify per field, not per table. Free-text fields, comments, attachments and logs often hold sensitive content that the schema does not show (practice note).

## 4. Masking and replacement methods (practice note)

Keep what the tests need: formats, lengths, uniqueness, check digits, relations between records, value distributions, and edge cases such as the longest name.

| Method | How | Preserves | Watch out for |
|---|---|---|---|
| Substitution | Replace with realistic fake values from a list or generator | Format, plausibility | Duplicates; the same input must map to the same output where relations depend on it |
| Shuffling | Reorder values within a column | Distribution | Individuals may still be identifiable by combination of other fields |
| Pseudonymisation | Replace identifiers with artificial ones, consistently across tables and systems | Referential integrity | The mapping table is itself sensitive |
| Tokenisation | Replace a value with a token that has the same format | Format, length, validation rules | Token vault protection |
| Nulling or redaction | Remove the value | Safety | Breaks tests that need the field |
| Generalisation | Reduce precision (age band instead of birth date; region instead of address) | Aggregate behaviour | Tests that need exact values |
| Date shifting | Move dates by a consistent offset | Intervals, sequences | Business calendar, age rules |
| Noise on numbers | Add small random changes | Totals roughly, distribution | Balances, reconciliation, rounding tests |

Rules:
- After masking, check that cross-system keys still match if the systems are tested together (practice note).
- A masked copy that can be linked back to individuals by combining fields is not anonymised; treat it as pseudonymised data and keep the controls.
- Never test masking only on a sample; run a scan over the whole result for patterns of personal data (names, numbers in known formats, email patterns) (practice note).

## 5. Controls around the data

From the data protection areas of the finance syllabus [FT-4.3]; the wording below is generic.

| Control | Test data meaning |
|---|---|
| Classification by sensitivity | Every field has a class before any data is loaded |
| Masking or anonymisation preserving usability | Rules defined, applied, and checked against the test needs |
| Pseudonymisation | Identifiers replaced; mapping stored apart and protected |
| Restricted access | Only authorised people and processes can read the test data and the environment |
| Retention only for the required period, then secure removal | Each data set has an expiry date and a removal method |
| Protection of logs and monitoring output | Test logs, error output, traces and screenshots do not show confidential data in plain text |

Practice notes: do not copy test data to personal devices or shared chat and documents; treat test data in defect reports and screenshots with the same care as the data itself; remove data from decommissioned environments and from backups on the same schedule.

## 6. Privacy-related areas to test (when the tests themselves cover privacy)

These areas are listed for finance testing [FT-4.3]; they apply to other systems as well.
- Access to sensitive data matches user roles and responsibilities.
- Sensitive data is hidden or restricted on screens, in reports, in exports and in error messages.
- Personal data is used only for authorised purposes and according to consent.
- Retention and deletion rules are implemented correctly.
- Data is shared through interfaces and external systems in a controlled way.
- Access to and actions on sensitive data are logged to support accountability and audit.

The test data for these tests needs users with different roles, records with different consent and retention states, and records that should be deleted or hidden; specify them as data sets in the data requirements.

## 7. Checklist before data goes into a test environment (practice note)

- [ ] Every field is classified; free text and attachments are covered.
- [ ] A rule exists per class for source, access, retention and removal.
- [ ] Masking or pseudonymisation rules are documented, applied to the whole data set and verified by a scan.
- [ ] The masked data still supports the tests (formats, keys, distributions, relations).
- [ ] The mapping and any keys are stored apart with restricted access.
- [ ] Logs, screenshots and defect attachments are covered by the same rules.
- [ ] An owner, a retention date and a removal method are recorded.
- [ ] A legal or data protection owner has confirmed the approach where regulations apply.
