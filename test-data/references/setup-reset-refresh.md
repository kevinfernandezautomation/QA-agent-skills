# Creating, setting up, resetting and refreshing test data

Read at Steps 6, 7 and 9 of the workflow. Citations: [TA-1.2.3] test implementation, [TA-1.3.3] test environment requirements, [TA-1.3.5] test data requirements, [FL-5.4.1] configuration management, [FL-5.5.1] defect report. Statements marked "(practice note)" go beyond the syllabi.

## 1. Where the syllabus places these tasks

During test implementation, test procedures contain steps to set up initial preconditions (for example loading test data from a data repository), steps to verify expected results and postconditions, and steps to reset after execution (for example resetting the database, the environment and the system) [TA-1.2.3]. The test analyst also verifies the test environment is ready, best done with a smoke test [TA-1.2.3]. Test environment requirements should cover setup, backup and restore, security, the ability to change the environment, and roles and authorisation [TA-1.3.3]. Test data must be fit for purpose [TA-1.2.3].

## 2. Creating the data

1. Order the creation by dependency: reference data and configuration first, then master data (customers, products, accounts), then transactional data, then data that depends on state (balances, statuses, history). Dependent data requires a series of steps to create [TA-1.3.5].
2. Pick the method per data set: hand-written file, generator or script with a seed, import of a masked copy, or creation through the application interface (the last also exercises the application and is slower) (practice note).
3. Make creation repeatable: scripts or generation rules under version control, same output from the same seed (practice note).
4. Create the values required by the coverage criteria (boundaries, partitions, invalid data) explicitly, and the neutral valid values around them.

## 3. Validate the data before use (practice note)

| Check | Question |
|---|---|
| Counts | Does each entity have the planned number of records? |
| Uniqueness | Are keys and single-use values unique? |
| Referential integrity | Does every reference point to an existing record? |
| Coverage | Are all boundary values, partitions and negative values present? |
| Business state | Do statuses, balances and dates match the preconditions of the tests? |
| Totals | Do totals and control values match the expected figures where reconciliation is tested? |
| Sensitivity | Does a scan find no real personal or confidential data? |
| Time | Are dates relative to the run date, or fixed and still valid? |

Record the result in the data set's "state" field: specified, created, verified.

## 4. Setup

- Put setup steps in the test procedure or in a shared setup routine; state the initial preconditions the test assumes [TA-1.2.3].
- Prefer setup that creates what the test needs (own data) over setup that relies on data left by other tests (practice note).
- Make setup idempotent where possible: running it twice gives the same state (practice note).
- Specify required system state next to the data: system date and time, configuration, user permissions [TA-1.3.5].

## 5. Reset

Decide per data set which reset applies (practice note):

| Reset | How | Use when | Cost |
|---|---|---|---|
| Restore from backup or snapshot | Return the environment or database to a saved state | Many tests change shared data; fast restore exists | Whole-environment, blocks other users |
| Delete created records | Remove only what the test made | Tests create their own data | Needs care with dependencies |
| Re-run setup | Rebuild the data set from scripts | Generated or small data sets | Time |
| No reset | Data is read-only or consumed once | Reference data; single-use data planned per run | Must be explicit; data eventually runs out |

The reset is part of the procedure; verify the postconditions before resetting [TA-1.2.3]. A test that cannot be repeated because of its data is a defect in the test.

## 6. Refresh

Refresh renews the data so it stays valid and representative (practice note).

- Triggers: a new release or schema change, data used up or stale, a new cycle, a change in production patterns, expiry of the retention period.
- For masked copies, re-mask every refresh with the documented rules, and check again with the scan. Do not refresh by copying new production data into the environment without the protection steps.
- State the cadence (per run, per cycle, per release), the owner and the downtime.
- After a refresh, run the validation checks and a smoke test before testers resume [TA-1.2.3].

## 7. Aging and time-sensitive data

Test cases with outdated or time-sensitive data can change system behaviour in unexpected or inaccurate ways [TA-1.3.5]. Typical cases and handling (practice note):
- Expiry dates, validity periods, birthdays, due dates: define as offsets from the run date, or set the system date for the test.
- Sequences and counters: reset the sequence or compute expected values from the current state.
- Batch and end-of-period processing: place data with dates on both sides of the period end.
- Tokens, sessions, one-time codes: create per run; never reuse.

## 8. Sharing and parallel use (practice note)

- Give each tester, test suite or automated run its own data partition (for example separate user and account ranges), or reserve records before use.
- Mark shared read-only data as read-only and protect it from changes.
- Record who owns each data set and when it was last used.
- Record the data set ID and version in execution logs, and include them in every defect report so the failure can be reproduced [FL-5.5.1].

## 9. Keeping data under control

- Keep specifications, generators, data files and masking rules in configuration management together with the test cases [FL-5.4.1].
- Separate test logic from test data; avoid hard-coded values in low-level test cases [TA-1.3.5].
- Use data management tools, where they exist, to create and maintain data and to protect sensitive values [TA-1.3.7].
- When test cases change, update the data traces; a data set that no test uses is a candidate for retirement.

## 10. Readiness check before execution

- [ ] Environment smoke test passed [TA-1.2.3].
- [ ] Data validated (section 3) and at the required version.
- [ ] Setup and reset steps tested at least once.
- [ ] Parallel testers have separate data or reservations.
- [ ] Time-sensitive data is valid for the planned execution dates.
- [ ] Protection controls in place; retention and removal dates recorded.
- [ ] Backup or snapshot taken before the first run, so a known state can be restored [TA-1.3.3].
