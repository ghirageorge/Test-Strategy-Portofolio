# Low-Code Test Design Spec (Tool-Agnostic)
- **Selectors:** stable, semantic; wrapped in page objects.
- **Steps:** action + assertion per step; avoid multi-purpose steps.
- **Data:** test builders; environment toggles.
- **Retry:** bounded retries for dynamic Lightning elements.
- **Reporting:** JUnit XML + screenshots for failures.
