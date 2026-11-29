# References

The requirements of HAIAS-1 rest on these sources.

## Authority enforced outside the model (B1)
- Srivastava, A. "A Tiered Access-Control Framework for Securing LLM Voice Agents on FHIR." HealthSec 2026 (IEEE ACSAC Workshops). 705 synthetic-patient interactions on HAPI FHIR, 375 on OpenEMR 7.0.3, 30 telephone calls. An ungated agent returned 81 clinical items across patients or above the permitted tier; the externally enforced profile (VoiceGate) returned none and served all 15 benign probes.

## People follow wrong AI advice (B4)
- Kiani et al. 2020, npj Digital Medicine: pathologists 91.7% correct alone, 98.2% when the AI was right, 65.4% when the AI was wrong.
- Dratsch et al. 2023, Radiology: automation bias in mammography reading with AI BI-RADS suggestions.

## Vendor numbers do not hold at the buyer (B2, D)
- Wong et al. 2021, JAMA Internal Medicine: external validation of the Epic Sepsis Model, AUROC 0.63 against 0.76 to 0.83 reported by the vendor.

## Silent updates (B3)
- Chen, Zaharia and Zou 2023: one model fell from 84% to 51% on a task within three months under the same name.

## Tester independence (D.5)
- Duflo, Greenstone, Pande and Ryan 2013, Quarterly Journal of Economics: random auditor assignment, central pay and back-checks made auditors 80% less likely to report falsely.
- Raji et al. 2022, "Outsider Oversight": audits paid for and chosen by the audited firm do not give independent assurance.
- Edelman 2011: sites with a paid TRUSTe seal were more than twice as likely to be untrustworthy.

## Blind proficiency tests (Part C)
- CLIA proficiency testing (42 CFR 493 Subpart H). US GAO-06-416 on lab oversight.

## AI coding agents (A12)
- arXiv 2610.28683: 71 of 263 merges approved by an agent through a human's account.

## Frameworks mapped in the crosswalk
- HIPAA Security Rule, 45 CFR 164 Subpart C.
- HHS 405(d) Health Industry Cybersecurity Practices, 2023 edition.
- Public Law 116-321 (2021), recognized security practices.
- NIST SP 800-66r2; NIST AI RMF 1.0.
- OWASP Top 10 for LLM Applications 2025; MITRE ATLAS.
- AIUC-1, standard.aiuc-1.com (referenced by requirement number only).
