# Data protection and protective technology tests

Read this during Step 5 of the workflow when the target is an encryption mechanism, obfuscation or masking, a hardened system, a firewall or network zone, an intrusion detection tool or a malware scanner. Sources: ISTQB CT-STE v1.0.1 sections 2.2.4–2.2.5; ISTQB CT-SEC (2016) sections 5.1, 5.3–5.7. Statements marked "(practice note)" are additions beyond the syllabi. Test only inside the written authorisation, in the agreed environment. No mechanism is sufficient alone; test each line of defence for what it adds [CT-SEC 5.1].

## 1. Encryption and data protection — STE-2.2.4, AS-5.3.1, AS-5.3.2

Encryption encodes data with an algorithm and secrets so that only authorised parties can read it. It protects data stored (databases, drives) and data in communication. Symmetric encryption uses a shared secret key; asymmetric encryption uses a key pair and certificates managed through a public key infrastructure. Hashing and salting are methods used when storing secrets such as passwords.

Group the tests by where the weakness originates:

| Origin | Test ideas |
|---|---|
| Conformance | compare the implementation with the security requirements and the chosen standard (algorithm, mode, key size, key storage, rotation) |
| By design | check the symmetric mode in use is appropriate; check key lengths against current guidance (too-short keys, static keys); check certificate validity and that clients warn on self-signed or invalid certificates; test replay of captured messages; test the strength of the cryptographic protocol against known attacks |
| By construction | code review (for example a weak standard random generator used for keys or seeds, hard-coded keys); fuzzing of the cryptographic interface; timing analysis of cryptographic operations; power analysis for hardware devices |
| By configuration | review the protocol configuration on server and client (permitted protocol versions, cipher suites and their order); test whether a weaker cipher can be forced or negotiated again (downgrade, renegotiation); check certificate chain and expiry |
| Ageing | re-assess mechanisms that were adequate when chosen and may now be weak |

Further conditions (practice note): sensitive data is encrypted wherever stored and transmitted; no sensitive data in clear text in logs, cookies, temporary files or backups; keys stored apart from the data; endpoints that expose or store data unencrypted are found by a scan. Under a zero trust view, data should be encrypted on every hop, not only at the perimeter, so test each hop.

## 2. Obfuscation and data masking — STE-2.2.5, AS-5.7.1, AS-5.7.2

Obfuscation makes data or code hard for a human to understand. It protects against copying and reverse engineering, and masks production data so that testers and support staff can work with non-sensitive data. Techniques include encodings, bit-level mixing, renaming, shuffling and removal of whitespace; encryption is also a form of obfuscation but stays readable to holders of keys. Attackers use obfuscation too.

Tests:
- keys and obfuscated data stay in step: verify the correct key version decodes the data and that configuration control prevents mismatches (otherwise data becomes unusable);
- try brute-force and dictionary attempts to recover plain values from obfuscated or masked data; masked data must not be reversible and must not leave identifying combinations of fields (practice note);
- for code obfuscation, try reverse engineering (decompiling byte code, retrieving source from managed code) and brute-force attempts against weak obfuscation such as simple XOR;
- accept that code cannot fully protect itself from de-obfuscation; the test result is the effort needed, not a yes or no.

Sensitive information, such as personal health data, must not be shown to testers; use masked data for tests.

## 3. System hardening — STE-2.2.5, AS-5.1.1, AS-5.1.2

Hardening reduces the attack surface step by step by applying security policy and layers of protection: remove unneeded software, libraries, developer tools, accounts, applications, network services and ports; patch promptly; update configurations; follow coding rules; send logs to a remote server so a compromised host cannot erase them. It can be applied to a component, product, system or system of systems.

Tests show whether hardening works, is applied in the right places and in the right way, and whether any protection is stricter than the risk requires and hurts use of the system.

| Condition | Test |
|---|---|
| Default secrets | audit database and application server configuration to see that default passwords were changed |
| Needless services | audit configuration, run a port and service scan to list open ports and running services; compare with the approved list |
| Outdated components | verify versions of components, libraries and applications against known vulnerabilities (software composition checks) |
| Rights | check which groups can run which actions and read which data |
| Coding rules | static analysis for rule violations that introduce weaknesses |
| Remote logging | confirm logs arrive remotely and cannot be altered from the source host |
| Over-restriction | check that business functions still work and that no protection has been switched off for convenience |

A vulnerability scanner eases the assessment of complex or multi-site environments; static analysis and security-oriented analysers help find construction weaknesses [AS-5.1.2]. Treat scanner output as input to triage, not as the result.

## 4. Firewalls and network zones — STE-2.2.5, AS-5.4.1, AS-5.4.2

A firewall enforces a security policy of allowed and forbidden flows between network zones: the public, untrusted zone; one or more demilitarised zones with different trust; and private internal networks. It filters on addresses, protocols and ports, protocol options (such as fragmentation) and data size; a web application firewall also filters on users and data patterns. It can be host-based or network-based.

Tests:
1. Audit the configuration against the written policy; list every rule and its owner (practice note).
2. Build a flow matrix of zone pairs and directions (practice note). For every allowed flow test that it works; for every forbidden flow test that it is blocked and logged. Include flows between internal segments, because zero trust assumes the inside is not trusted.
3. Port scan from each zone to confirm the policy is implemented as written.
4. Send malformed network packets and fuzz protocols to look for unexpected behaviour, including denial of service. Classify as potentially destructive.
5. Try fragmentation to slip traffic past filtering.
6. For a web application firewall, encode, compress or obfuscate attack data to hide it from the filter, and compare with its evaluation criteria.
7. Check that rule changes follow a change process and that obsolete rules are removed (practice note).

## 5. Intrusion detection — STE-2.2.5, AS-5.5.1, AS-5.5.2

An intrusion detection system watches activity from network to application level and raises alerts for deviations from the security policy; unlike a firewall it analyses and signals rather than only stopping traffic.

| Detection model | Rule | Weakness to test |
|---|---|---|
| Signature-based (negative model) | all that is not explicitly forbidden is allowed; known patterns | evasion: changed character encoding, extra white space or line endings, packet fragmentation and segmentation, encryption or obfuscation of the payload, URL encoding |
| Behaviour-based (positive model) | all that is not explicitly allowed is rejected; model of normal behaviour | many false positives and false negatives; the model can be shifted by crafted traffic until intrusive behaviour counts as normal |

- A false negative is an alert that should have been raised but was not. Design tests with known attack samples and measure how many were detected (practice note: detection rate and false-alert rate).
- Include complementary tests that feed malicious traffic gradually to see if it is learned as authorised.
- Keep the accuracy of detection under maintenance: re-test after rule or model updates.
- Tell the monitoring team beforehand or agree how alerts raised by the test will be recognised (practice note).

## 6. Malware scanning — STE-2.2.5, AS-5.6.1, AS-5.6.2

Anti-malware tools detect by signatures (known patterns) and by heuristics for slight variations; new malware without a signature is missed. Behaviour-based tools are hard to test because malicious behaviour is hard to define.

Tests:
- check signature detection with a standard, harmless anti-malware test file instead of real malicious code;
- check detection of the file in compressed, encoded and archived forms and in different delivery paths (email attachment, download, removable media), using harmless test samples (practice note);
- for behaviour-based tools, simulate behaviour that malware authors use, with harmless programs in an isolated environment: unsigned executables that call system functions to change the system, unusual processes started with granted rights, copying executables into unauthorised locations, calls to unusual system interfaces;
- know the techniques that hide malware (library function abuse, string obfuscation, code permutation, inserted unused code, dynamic loading, automatic updates) and check whether the tool copes with them;
- before rollout or an upgrade, test on a representative platform; a false detection of legitimate operating system files can stop a whole organisation.
