# ZIFIT: Enrolment Risk Index for rare disease trials

**Live prototype:** https://mariambadmus.github.io/zifit

ZIFIT scores a clinical trial plan from 0 to 100 for enrolment risk, before sites are chosen and contracts are signed. It shows which part of the plan drives the risk and what to change first.

> Status: prototype, in development. A planning aid, not a prediction.

## How the index works

Five layers, each scored 0–100 and weighted:

| Layer | Weight | What it measures |
|---|---|---|
| Patient pool | 40% | Share of diagnosed patients the trial needs; paediatric-only and under-diagnosis add risk |
| Site readiness | 20% | Past trials in the disease in the planned countries; gene therapy adds risk |
| Competition | 10% | Trials currently recruiting the same patients |
| Regulatory and market | 15% | Highest-risk country in the plan; risk added if a target market expects local data that the plan lacks |
| Participant burden | 15% | Visits, follow-up length, cross-border travel, visas, and restrictive eligibility criteria |

Overall: 0–39 lower risk · 40–64 moderate · 65+ high.

The weights and cut-offs come from clinical operations experience on global rare disease trials, and follow the D.A.T.A. framework described in [4 Steps for Representative Enrollment in Rare Disease Trials](https://www.clinicalleader.com/doc/steps-for-representative-enrollment-in-rare-disease-trials-0001) (Clinical Leader, 2026).

Country ratings (approval, drug import, gene therapy rules, local data expectations) cover 15 countries. Some are the author's own; others are drafts from published regulator and legal guidance, marked as such on the site.

## Limits

- Directional only. Cut-offs and weights have not yet been validated.
- Trial counts are entered by hand from ClinicalTrials.gov.
- The optional eligibility check uses Claude and only runs on the claude.ai-hosted version.
- No patient data is collected.

## Roadmap

1. **Validation:** score completed rare disease trials from ClinicalTrials.gov (on time vs. stopped for poor recruitment) and publish how well the index separates them.
2. **Live trial data:** pull competing trials and site history automatically.
3. **African site data:** map trial-ready hospitals and patient groups, starting with Nigeria. Hospital-level information only.

## How it was built

Designed by Mariam Badmus (scoring framework, weights, country ratings and method). Code written with Claude.
