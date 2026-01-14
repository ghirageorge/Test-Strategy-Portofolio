# Salesforce Demo Test Plan (Critical Path)
Flows:
1) Login with permitted profile
2) Create Account
3) Create Opportunity
4) Submit for Approval
5) Verify Stage/Approval record
Negative: Restricted profile cannot submit for approval

Data: seeded accounts and users; no PII.
Evidence: screenshots, JUnit XML, logs.
