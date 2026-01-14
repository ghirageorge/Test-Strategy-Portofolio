# Release Gates & Reporting

| Stage | Gate (min) |
|---|---|
| PR → QA | Smoke pack green; no critical flakes; duration within budget (+15%) |
| Nightly | Critical-path suite green; **flake < 2%** (last 10 runs); new failures triaged before 10:00 CET |
| Pre-UAT | Coverage: critical path ≥ 90%; no Sev-1; data seeding plan; evidence attached |
| UAT Exit | All showstoppers closed; UAT scripts executed and signed; defects triaged with owner/ETA |
| Pre-Prod | All checks green in target env; rollback plan; QA/Delivery/Business sign-offs |
