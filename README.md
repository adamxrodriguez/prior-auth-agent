# Prior auth agent

Before a health plan pays for some treatments, a doctor's office has to prove the patient qualifies. That's prior authorization.
This agent will read a made-up patient's chart, match it to a real Medicare policy, and quote both.

Three rules it's being built around:

1. **It can't deny anything.** In Medicare Advantage, a physician or another appropriate professional has to review a medical-necessity denial first
   ([42 CFR 422.566(d)](https://www.ecfr.gov/current/title-42/section-422.566)). The agent approves clear cases and hands the rest to a person.
2. **The model proposes, plain code decides.** Quotes, numbers and dates can be checked without a model, so they will be.
3. **Every patient is made up.** This is a demonstration, not a medical or coverage tool.

Work in progress.
