# Naming Convention

```
<domain>/<capability>/<flow>__<id>
examples:
sales/cloud/opportunity__submit_approval
service/case/creation__basic_happy
```
- Keep scenario names short; include **intent** rather than internal element names.
- Prefix **neg** for negative tests: `sales/cloud/opportunity__neg_permission_denied`.
