# Low-Code Automation Adoption Plan (Copado/Tosca/AccelQ)

## Goals
- Accelerate regression, increase release confidence, avoid bottlenecks.
- Standardize patterns for stability and maintainability.

## Pilot Scope (Sprint 1–2)
- Login → Create Account → Create Opportunity → Submit for Approval → Verify Stage/Approval record.
- Negative: Permission-restricted user cannot submit for approval.

## Standards (v1)
- **Selectors:** Prefer stable, semantic attributes; avoid brittle XPaths.
- **Naming:** `<area>/<feature>/<scenario>__<id>` (e.g., `sales/cloud/opportunity__submit_approval`)
- **Data:** Seeded non-PII datasets; builders for runtime variants; environment toggles.
- **Stability:** Flake rate < 2% (last 10 runs) before scaling.

## Success Criteria
- Manual time replaced: ≥ 4 hours/night across suites.
- Pre-UAT defects caught: ≥ 3 per sprint.
- Suite duration: ≤ 15 minutes/nightly; trend non-increasing over 3 sprints.

## Rollout
- **Sprints 1–2:** Pilot hardening; capture lessons learned.
- **Sprints 3–4:** Extend to 2–3 additional critical flows; publish standards v1.1.
- **Sprints 5+:** Scale via CoE reviews, office hours, and pattern library.

## Reporting
- Weekly dashboard: manual hours saved, flake rate, suite duration, defects caught pre-UAT.
- Monthly ROI note: narrative of value, risks, and next steps.
