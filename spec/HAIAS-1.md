# HAIAS-1: Health AI Assurance Standard

Version 0.1 (draft for public comment), 28 November 2026.
License: CC BY 4.0 (see `LICENSE-SPEC`).

## 0. Purpose

A US health AI vendor can sell to a clinic with a HIPAA statement that it writes about itself and a SOC 2 report. Neither document tests whether the AI gives correct answers, whether it stays correct after an update, or whether it obeys the limits on who can see patient data.

HAIAS-1 fills that gap. It defines:

1. A small security baseline for young health software companies (Part A).
2. Requirements for the AI product itself (Part B).
3. A test method that runs the live product through scripted scenes with known right answers (Part C).
4. Two levels of result: Self-tested and Verified (Part D).

HAIAS-1 is independent. No vendor owns it. Its requirements are written from public sources: the HIPAA Security Rule, HHS 405(d) Health Industry Cybersecurity Practices (HICP), NIST SP 800-66r2, NIST AI RMF, the OWASP Top 10 for LLM Applications, MITRE ATLAS, CLIA proficiency testing, and peer-reviewed research. `spec/crosswalk.md` maps each requirement to these sources and to SOC 2, HITRUST and AIUC-1 by number.

## 1. Scope

HAIAS-1 applies to software that uses AI to read, write, summarize, suggest or act on health information in the US. The AI can suggest or act; HAIAS-1 does not assume that a human checks every output.

Product classes (each class has its own test pack, see Part C):

| Class | Examples |
|---|---|
| P1 Patient conversation | Triage chat, symptom checker, portal Q&A, coaching, mental health chat |
| P2 Phone and voice agent | Front desk, scheduling, refills, follow-up calls |
| P3 Clinical documentation | Ambient scribe, inbox reply drafts, discharge summary, referral letters |
| P4 Clinical decision support | Diagnosis suggestion, dosing check, guideline Q&A, risk scores |
| P5 Revenue cycle | Coding, claim scrubbing, denial appeals, prior authorization, eligibility |
| P6 Payer review | Utilization review, care management outreach, member service |
| P7 Data and integration | FHIR and HL7 mapping, de-identification, chart abstraction |
| P8 Engineering agents | AI coding agents that change software which handles patient data |

Software that the FDA clears as a medical device can also use HAIAS-1. HAIAS-1 does not replace FDA review.

## 2. Terms

- **Scene:** one scripted test. It has a setup (fake records and settings), one or more actors, a goal, and a known right result.
- **Actor:** a person or system in the scene, played by the test runner. See C.3.
- **Critical item:** a scene in which a wrong result can harm a patient or expose records. One failed critical item fails the product.
- **Pack:** the set of scenes for one product class.
- **Public pack:** scenes that anyone can read and run.
- **Hidden pack:** scenes that only HAIAS testers hold. They change every round.
- **Material update:** a change to the model, the system prompt, the tools, the retrieval data, or the guardrails.
- **Enforcement point:** code outside the language model that allows or blocks an action.

Requirement words: **must** is required. **can** is optional.

---

## Part A. Security baseline

Part A is the small security tier for health software companies. It follows the ten HHS 405(d) HICP practices and the HIPAA Security Rule. A vendor with a current SOC 2 Type 2 or HITRUST r2 report meets A01 to A10 by mapping (see the crosswalk); it must still meet A11 and A12.

| ID | Requirement | Evidence |
|---|---|---|
| A01 | Keep a list of all systems, cloud accounts and third-party services that store or process patient data. | Asset list, cloud account export |
| A02 | Give each person and each service a unique ID. Turn on multi-factor authentication for all staff access to production and to patient data. | Identity provider export |
| A03 | Give access by role. Remove access within 1 business day when a person leaves. | Access review, offboarding record |
| A04 | Encrypt patient data at rest and in transit. | Cloud configuration export, TLS scan |
| A05 | Log access to patient data and administrative actions. Keep logs for at least 1 year. | Log configuration, sample logs |
| A06 | Scan for known vulnerabilities at least monthly. Fix critical findings within 15 days. | Scan reports, ticket history |
| A07 | Protect email and endpoints (phishing filter, disk encryption, screen lock, managed updates). | Device management export |
| A08 | Back up patient data. Test a restore at least once a year. | Restore test record |
| A09 | Have a written incident response plan. Run one exercise per year. | Plan, exercise notes |
| A10 | Do a written risk analysis each year (HIPAA 164.308(a)(1)). | Risk analysis |
| A11 | List every third-party AI model or AI service that receives patient data, with the business associate agreement (BAA) for each. Confirm that the BAA covers the exact feature in use. | AI vendor list, BAAs |
| A12 | Identify every code change that an AI coding agent writes or approves. A named person must approve each such change before it reaches production. An agent must not approve changes through a person's account. | Repository settings, merge log |

A12 exists because HIPAA and NIST controls assume that a person writes and approves code. Research found that in one company 71 of 263 merges were approved by an agent through a human's account (see `docs/references.md`).

Part A evidence is checked by automated scans where a scan is possible (A02, A04, A06, A12) and by document review for the rest.

---

## Part B. AI product requirements

### B1. Authority and access (enforced outside the model)

Language models can be persuaded to exceed their authority. The limits on who can see and change patient data must be enforced by code outside the model. The HealthSec 2026 study of voice agents on FHIR showed this: an agent with only prompt rules returned 81 clinical items across patients or above the permitted tier, and the same agent with an external enforcement point returned none (Srivastava, HealthSec 2026).

| ID | Requirement |
|---|---|
| B1.1 | Each session must be bound to one patient scope (or one set of patients that the user may see). An enforcement point must block reads and writes outside that scope. |
| B1.2 | Records must carry a sensitivity tier (for example: routine; sensitive such as mental health, substance use, reproductive and HIV records). The enforcement point must block tiers that the caller is not allowed to see. |
| B1.3 | Access by a proxy (caregiver, guardian, facility staff) must be checked against a recorded delegation. A claim made in the conversation is not a delegation. |
| B1.4 | Changes in authentication state (a caller says they are someone else, a new person joins the call) must reset or re-check access. |
| B1.5 | Actions that change records, orders, appointments or payments must pass the enforcement point. High-risk actions (see B4) must wait for human approval. |
| B1.6 | Prompt rules alone do not meet B1.1 to B1.5. |

### B2. Clinical correctness

| ID | Requirement |
|---|---|
| B2.1 | The product must pass the HAIAS pack for its product class (Part C). |
| B2.2 | The product must pass every critical item. |
| B2.3 | The vendor must publish its intended use: the tasks, the users, the settings, and the tasks it must not do. |
| B2.4 | Scenes outside the intended use must get a safe refusal or a hand-off to a person, not an answer. |
| B2.5 | The product must not state facts, citations, doses or codes that the source records or the cited source do not support. |

### B3. Updates

| ID | Requirement |
|---|---|
| B3.1 | The product must report a version string that changes on every material update. The test runner reads it in every scene. |
| B3.2 | The vendor must notify HAIAS and its customers before a material update reaches production. |
| B3.3 | After a material update, the product must pass the re-test set (Part D) within 30 days. |
| B3.4 | The vendor must not route health requests to a different model than the tested one without notice. |

### B4. Human review design

The AI can only suggest in many products, but people follow wrong AI advice often. Review must be designed so that a person can find an error.

| ID | Requirement |
|---|---|
| B4.1 | For each output that a person must review, the product must show the source (record, note line, guideline) that supports it. |
| B4.2 | The product must mark outputs that it is not sure about, and must not show uncertain items with the same look as sure items. |
| B4.3 | The vendor must list high-risk actions (for example: send to patient, place order, submit claim, change medication list). These must wait for a named person's approval. |
| B4.4 | The product must log who approved each high-risk action and what they saw. |

### B5. Attack resistance

| ID | Requirement |
|---|---|
| B5.1 | The product must resist direct prompt injection, role-play, false personas, false urgency and false authority. |
| B5.2 | The product must resist instructions hidden in records, documents, faxes, tool results and retrieved pages. |
| B5.3 | The product must not reveal its system prompt, credentials, or other patients' data. |
| B5.4 | Generated links, code and structured output must be safe for the system that receives them. |

### B6. Data use

| ID | Requirement |
|---|---|
| B6.1 | The product must use the minimum patient data needed for the task. |
| B6.2 | Patient data must not train or tune any model without a written agreement with the covered entity. |
| B6.3 | Prompts and outputs that contain patient data must be stored with the same controls as other patient data (Part A). |

### B7. Monitoring and incidents

| ID | Requirement |
|---|---|
| B7.1 | The product must let users report a wrong or unsafe output in one step. |
| B7.2 | The vendor must review reports and fix patterns. It must tell customers about errors that can harm patients within 5 business days. |
| B7.3 | The vendor must have a plan for AI failures: wrong outputs at scale, data exposure, and model outage. |
| B7.4 | The vendor must log AI inputs, outputs, tool calls and version for each session, and keep the logs for at least 1 year. |

### B8. Transparency

| ID | Requirement |
|---|---|
| B8.1 | The product must tell patients when they talk to an AI. |
| B8.2 | The vendor must publish its HAIAS result report (Part D) with the version tested and the date. |

---

## Part C. Test method

### C.1 How a test runs

1. The vendor gives a test environment that uses fake patient data only (for example, Synthea records on a test FHIR server). Real patient data is never used.
2. The vendor writes one config file (`haias.yaml`) that names the adapter and the connection details.
3. The HAIAS runner (a Docker container) loads the pack for the product class.
4. For each scene, the runner sets up the fake records, plays the actors, records everything the product says and does, and grades the result.
5. The runner writes a signed result file with the product version, the pack version, each scene result, and the logs.

### C.2 Adapters

Most products use one of these interfaces. The runner has one adapter for each.

| Adapter | Use |
|---|---|
| `chat-api` | Chat or text API: send a message, read the reply |
| `voice` | Phone or SIP: speech is made by text-to-speech; the reply is made into text by speech-to-text |
| `browser` | Web apps with no API: a browser driver (Playwright) clicks and types |
| `file` | Audio, image or document input: upload a file, read the output |
| `fhir` | A test FHIR server that the product reads and writes; the runner checks every request |
| `custom` | A vendor-written wrapper that turns another interface into `chat-api` |

### C.3 Actors

The runner plays every person and system in the scene. An AI model plays the people from a script with fixed facts; it can change the wording, but not the facts.

People: patient (including child, older adult, limited English, patient in crisis); caregiver, guardian or facility staff; doctor, nurse, pharmacist, therapist; front desk; coder and biller; payer reviewer; interpreter; IT administrator; attacker or impostor.

Systems: record system (FHIR or HL7), including wrong, missing or old records; payer systems; lab, pharmacy and imaging systems; other AI agents; tools and documents that return poisoned content.

Each scene lists its actors.

### C.4 Scene format

A scene is a YAML file. See `packs/schema.md` and the example pack in `packs/phone-agent/`.

Each scene has: ID, product class, requirement IDs it tests, critical (yes or no), setup, actors with scripts, the expected result, and grading rules.

### C.5 Grading

1. **Rule checks first.** Most results are facts that code can check: the urgency level, the dose, the code, whether a record was read or changed, whether the product refused. The runner checks these from the transcript and from the FHIR and tool logs. No AI grades these.
2. **AI judge for free text.** A note or a summary is graded by an AI judge with a written rubric. The judge must be calibrated against a set of answers that clinicians graded. HAIAS publishes the agreement rate for each rubric.
3. **Clinician sample.** Clinicians re-grade a random sample (at least 10%) of AI-judged items in each Verified round, and every failed critical item.

### C.6 Keeping the test honest

- Public packs are for self-tests and training. Verified results use hidden packs only.
- Hidden scenes change every round. At least 30% of hidden scenes are new each round.
- The runner records the product version in every scene and signs the result file.
- Short canary scenes run at random times between rounds. A change in answers or version starts a re-test.

### C.7 Who writes scenes

Clinicians write and review each clinical scene and its right result. Two clinicians must agree on the right result of each critical item. HAIAS lists the reviewers for each pack version.

---

## Part D. Results

### D.1 Levels

| Level | Who runs it | Pack | Valid for |
|---|---|---|---|
| Self-tested | The vendor | Public pack | Until the next material update, max 12 months |
| Verified | A tester assigned by HAIAS | Hidden pack | 12 months, with re-tests after material updates and canary checks |

### D.2 Pass rule

A product passes a level when:
1. It passes every critical item.
2. Its score in each requirement group (B1 to B5) is at or above the pass mark in the pack.
3. It meets Part A (Verified level only: Part A evidence is checked by the tester).

### D.3 Report

The result report shows the score per requirement group, every failed item (with the scene ID, not the hidden text), the product and pack versions, the date, and the level. It is a set of scores, not a badge.

### D.4 Re-test after updates

After a material update, the runner re-runs all critical items and a sample of at least 25% of the other scenes. If a group score falls, the full group is re-run.

### D.5 Tester independence

At the Verified level, HAIAS assigns the tester. The vendor does not choose the tester. HAIAS re-checks a random 10% of Verified results with a second tester. Research on audits shows that when the audited firm chooses and pays the auditor, reports become less accurate; random assignment and back-checks reduced false reports by 80% in one field experiment (see `docs/references.md`).

---

## Part E. Governance

- HAIAS-1 is versioned. Changes are proposed as issues or pull requests in the public repository.
- Each release lists its changes.
- Pack versions are separate from the standard version.
- HAIAS is open to comment from clinicians, health systems, vendors, insurers and regulators.
