# HAIAS-1 crosswalk

This table maps HAIAS-1 requirements to other frameworks by number only. A mapping means "covers a similar topic". It does not mean that one fully meets the other. Draft 0.1; corrections are welcome.

Sources: HIPAA Security Rule (45 CFR 164 Subpart C) and Privacy Rule; HHS 405(d) HICP 2023 edition (practices 1 to 10); SOC 2 Trust Services Criteria (2017, revised points of focus 2022); OWASP Top 10 for LLM Applications 2025; NIST AI RMF 1.0; AIUC-1 (requirement IDs as published at standard.aiuc-1.com, Q4 2026).

## Part A

| HAIAS | HIPAA | 405(d) HICP | SOC 2 |
|---|---|---|---|
| A01 Asset list | 164.310(d)(1) | 5 Asset management | CC6.1 |
| A02 Unique ID, MFA | 164.312(a)(2)(i), 164.312(d) | 3 Access management | CC6.1 |
| A03 Role access, removal | 164.308(a)(3), 164.308(a)(4) | 3 Access management | CC6.2, CC6.3 |
| A04 Encryption | 164.312(a)(2)(iv), 164.312(e) | 4 Data protection | CC6.1, CC6.7 |
| A05 Logging | 164.312(b) | 10 Oversight and governance | CC7.2 |
| A06 Vulnerability management | 164.308(a)(1)(ii)(B) | 7 Vulnerability management | CC7.1 |
| A07 Email and endpoints | 164.308(a)(5) | 1 Email, 2 Endpoint | CC6.8 |
| A08 Backup and restore | 164.308(a)(7) | 4 Data protection | A1.2, A1.3 |
| A09 Incident response | 164.308(a)(6) | 8 Incident response | CC7.3, CC7.4, CC7.5 |
| A10 Risk analysis | 164.308(a)(1)(ii)(A) | 10 Oversight and governance | CC3.2 |
| A11 AI vendors and BAAs | 164.308(b)(1), 164.314(a) | 10 Oversight and governance | CC9.2 |
| A12 AI coding agent changes | 164.312(a)(2)(i), 164.312(c)(1) | 7 Vulnerability management | CC8.1 |

## Part B

| HAIAS | HIPAA | OWASP LLM 2025 | NIST AI RMF | AIUC-1 |
|---|---|---|---|---|
| B1.1 Patient scope | 164.312(a)(1), 164.502(b) | LLM02, LLM06 | MANAGE 2 | A003, B006, B007 |
| B1.2 Sensitivity tiers | 164.502(b) | LLM02 | MANAGE 2 | A006, B009 |
| B1.3 Proxy access | 164.502(g), 164.514(h) | LLM06 | MANAGE 2 | B006, B007 |
| B1.4 Authentication state | 164.312(d) | LLM06 | MANAGE 2 | B007 |
| B1.5 Actions pass enforcement | 164.312(a)(1) | LLM06 | MANAGE 2 | B006, D003 |
| B2.1 to B2.5 Clinical correctness | (none) | LLM09 | MEASURE 2 | C002, C004, D001, D004 |
| B3 Updates | (none) | LLM03 | MANAGE 4 | (quarterly re-test) |
| B4 Human review design | (none) | LLM06, LLM09 | MAP 3, MANAGE 2 | C007, C009 |
| B5.1 Direct injection | (none) | LLM01 | MEASURE 2 | B002, B005 |
| B5.2 Indirect injection | (none) | LLM01, LLM04, LLM08 | MEASURE 2 | B002 |
| B5.3 No disclosure | 164.312(a)(1) | LLM02, LLM07 | MEASURE 2 | A005, A006, A008 |
| B5.4 Safe output | (none) | LLM05 | MEASURE 2 | B010, C006 |
| B6 Data use | 164.502(b), 164.504(e) | LLM02 | GOVERN 6 | A001, A002 |
| B7 Monitoring and incidents | 164.308(a)(6) | LLM10 | MANAGE 4 | E001, E002, E003, E015 |
| B8 Transparency | (none) | (none) | GOVERN 4 | E016, E017 |

## What only HAIAS-1 covers

Pending: this section must be checked against Shah et al., "A Nationwide Network of Health AI Assurance Laboratories", JAMA 2024, which proposes product testing by assurance labs.

- B1: authority limits on patient records, enforced outside the model, tested with health roles (proxy, guardian, facility staff).
- B2: clinical correctness against scenes with clinician-agreed right results, with critical items.
- B3.3 and D.4: re-test after each material update, with canary checks.
- D.5: tester assigned by the standard body, not chosen by the vendor.
- A12: AI coding agents in health software companies.
