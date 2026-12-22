# Identity, access and input handling tests

Read this during Step 5 of the workflow when the target has accounts, roles, login, permissions or inputs. Sources: ISTQB CT-STE v1.0.1 sections 2.1.2, 2.2.1–2.2.3; ISTQB CT-SEC (2016) section 5.2. Statements marked "(practice note)" are additions beyond the syllabi. Run these tests only inside the written authorisation, in the agreed environment, with test accounts. Describe test inputs by class; do not write working attack code into test cases.

## 1. Concepts the tests rely on — STE-2.2.3, AS-5.2.1

| Term | Meaning for test design |
|---|---|
| Identification | asserting an identity |
| Authentication | verifying the identity: a user identifier plus a token (password, one-time password, certificate, biometric, hard token) |
| Authorisation | deciding what the authenticated identity may do and at what access level |
| Accounting | logging and tracking what the identity did |

The three together are the AAA framework. A user who is not authenticated must have no rights or only restricted ones. Authentication may be local, server-based, network-based or single sign-on; the weaker the mechanism, the more the test effort belongs there.

## 2. Authentication tests — STE-2.2.3, AS-5.2.2

| Condition | Test idea | Expected secure behaviour |
|---|---|---|
| Default credentials | try the vendor or installation defaults for every component and administration interface | all defaults changed or disabled |
| Weak password policy | submit passwords that break the stated rules (too short, missing character classes, common, based on personal data, reused) | rejected with a message that does not reveal more than needed |
| Trivial and guessable passwords | on test accounts, try the most common trivial passwords and personal-data based guesses | not accepted; lock-out or throttling engages |
| Brute-force and dictionary attack | a bounded series of attempts against a test account, including offline checks of stored hashes when in scope | attempts are limited, delayed or blocked and logged; stored passwords are not recoverable by precomputed tables |
| Leaked information | search public sources (open source intelligence) for credentials, account names or system details tied to the organisation | nothing sensitive is exposed |
| Account harvesting | compare responses to a valid user with a wrong password and an unknown user (message, timing, status) | the responses cannot be told apart (practice note) |
| Lock-out (practice note) | trigger the lock-out limit, then follow the unlock or recovery procedure step by step | lock message from the limit onward; recovery needs identity checks; new password must meet the policy |
| Authentication bypass by input | submit input meant to change the query or logic behind the login (see section 5) | rejected; no access; event logged |
| Session handling (practice note) | check session identifiers for randomness, expiry, renewal at login, invalidation at logout | no reuse of old or guessed sessions |
| Multi-factor authentication (practice note) | skip, replay or reuse the second factor; recover without it | second factor is enforced on every path |

Design-time cautions (practice note): lock-out rules can themselves be abused to deny service to real users when user names are predictable; test both that attackers are stopped and that legitimate users are not locked out easily. Password guessing tools may expose real passwords to the tester, so use test accounts.

## 3. Authorisation tests — STE-2.2.1, STE-2.2.3, AS-5.2.2

Structural access controls rest on how user rights were set up for data access, functional access and privacy levels, applied by system, security or database administrators or in application configuration.

1. Create test accounts for every access level (for example minimal, manager, administrator).
2. For each account list the actions and data it must reach and those it must not reach: a permission matrix of roles against functions and data (practice note).
3. Test each forbidden cell. A user with minimal access must not perform manager actions; a manager must not perform administrator actions.
4. Test **vertical privilege escalation**: a lower role reaches a higher role's function (direct call to an administration function or address, changed role parameter).
5. Test **horizontal privilege escalation**: a user reaches another user's data at the same level (changed record identifier, another user's file).
6. Test direct access to protected resources by typing or altering an address or path that the interface never offers, including path-traversal style sequences and administration paths.
7. Test the unauthenticated state: every protected function and data item must refuse a request without a valid session.
8. Test that the decision is taken on the trusted side (server), not only hidden in the user interface (practice note).
9. Weaknesses that give extra rights include code defects (missing input filtering, buffer overflow giving a command shell), outdated libraries, default rights and default passwords; add conditions for each.

Functional security controls (for example a transaction above a limit needing a second person's approval) are tested like business rules: build the decision cases from the control, including the case where the approval is missing, replayed or given by the same person (practice note).

## 4. Identity and access management — STE-2.2.2

Reconciliation compares and updates accounts, rights and privileged accounts against an authoritative identity source through approved change requests. It can be full (all accounts and attributes compared), incremental (only changes), or automatic (scheduled by the applications). Recertification is the regular review of whether accounts and rights are still needed; it can be manual (extract, present, manager review) or automated (requests sent to managers).

Test conditions: new account creation; change of credentials or privileges; relocation of an account (remove old access, add new); review of all accounts.

Test objectives and techniques:
- try to switch to, change to or reach another role;
- review whether roles are granular enough for the needs behind them;
- check that identity requirements at registration match business and security needs;
- read the documentation of both processes;
- check whether registrations are vetted by a person or granted automatically on criteria, and which is intended;
- verify that removal requests are vetted and authorised, and that leavers lose access in every application;
- check that account changes take effect in all connected applications;
- submit malformed or unexpected role values to see that the system rejects them;
- review role permissions after applying all gathered modifications.

Look for orphan and unused accounts: accounts outside the formal process are a common way in. Compare the authoritative list with each application's list (grey-box test with read access, practice note). Check conformity with the privacy rules that apply to rights management.

## 5. Input handling tests — STE-2.2.3, AS-5.2.2, AS-5.3.2

Weak input filtering lets an attacker inject commands or queries, bypass authentication or overflow a buffer to gain control.

Procedure (practice note):
1. List every input channel: form fields, parameters, headers, file uploads, programming interface calls, messages, command-line and configuration inputs.
2. For each input record type, length, format, allowed characters and the place the value ends up (query, command, page, file path, log).
3. Apply partitions and boundary values from test-design to length, type and range.
4. Add hostile classes of value, described by class: over-long input; wrong type; special and meta characters of the target syntax; encoded or double-encoded forms; structure-breaking text; query or command syntax; script content; path-traversal sequences; very large files; empty and null values.
5. Expected secure behaviour: invalid input is rejected or neutralised; the response gives no internal details (no stack trace, query text or file path); the failure is logged; no state, data or process changed; the application stays available.
6. Use harmless, identifiable marker values in place of damaging content and stop at the first confirmation of a weakness for each test.

Fuzzing: send generated, malformed or unexpected data to an interface or component and watch for crashes, hangs, memory faults and information disclosure. It suits component interfaces, protocols and network inputs. Run it in the isolated environment with limits on volume and duration; classify it as potentially destructive.

Static checks that complement the dynamic tests (STE-2.1.2, practice note for the list): input validated at the trust boundary; default-deny allow lists; least privilege for services; no sensitive data in error messages or logs; outgoing data sanitised; no direct operating system command construction from user data; secure coding rules applied. A static analysis tool can run many of these checks automatically; its findings need triage (see security-test-reporting).
