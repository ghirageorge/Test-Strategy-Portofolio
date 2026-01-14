# Test Data Strategy

- Use **seeded, synthetic data**; no production PII.
- Provide **builders** for runtime variation (e.g., account with/without contacts).
- Reset state via **sandbox refresh** or **API data loaders** where possible.
- Keep small, deterministic datasets for nightly suites; larger randomized sets for exploratory.
