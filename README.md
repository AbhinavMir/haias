# HAIAS: Health AI Assurance Standard

An open, independent standard for testing health AI products in the US.

A health AI vendor can sell to a clinic with a HIPAA statement it writes about itself and a SOC 2 report. Neither one tests whether the AI gives correct answers, stays correct after updates, or obeys the limits on who can see patient data. HAIAS does.

- **Part A:** a small security baseline for health software companies, based on HHS 405(d) and the HIPAA Security Rule.
- **Part B:** requirements for the AI product: authority enforced outside the model, clinical correctness, re-tests after updates, review design, attack resistance, data use, monitoring, transparency.
- **Part C:** a test method. A Docker runner plays patients, caregivers, clinicians, attackers and record systems in scripted scenes with known right answers.
- **Part D:** two result levels: Self-tested (public pack) and Verified (hidden pack, assigned tester).

## Files

| Path | Content |
|---|---|
| `spec/HAIAS-1.md` | The standard, version 0.1 draft |
| `spec/crosswalk.md` | Map to HIPAA, 405(d), SOC 2, OWASP LLM, NIST AI RMF, AIUC-1 |
| `docs/testing.md` | How testing works |
| `docs/references.md` | Evidence behind the requirements |
| `packs/schema.md` | Scene format |
| `packs/phone-agent/` | Sample pack for phone and voice agents |
| `site/` | Website for haias.org |

## Status

Draft 0.1 for public comment. Open an issue or a pull request to comment.

## License

The standard text (`spec/`, `docs/`, `packs/`) is CC BY 4.0 (`LICENSE-SPEC`). Code is Apache 2.0 (`LICENSE`).
