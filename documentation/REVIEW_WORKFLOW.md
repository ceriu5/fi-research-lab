# Review and submission workflow

## Contributor

1. Sync the default branch.
2. Create a descriptive branch, for example `research/holdout-baseline`.
3. Make a focused change.
4. Run relevant tests and inspect the complete diff.
5. Confirm no secrets, personal data, private financial data, or confidential material are included.
6. Open a PR against `main`.

A useful PR description answers:
- What question or problem does this address?
- What changed?
- What data and methods were used?
- What tests or validation were run?
- What are the limitations and known risks?
- Are there any privacy, dependency, or security implications?

## Repository owner

Review the change for scope, privacy, reproducibility, evidence quality, code quality, and security. Request changes where necessary. Merge only when satisfied.

## Acceptance is not automatic

A PR, passing test, or generated report is not an approved FI conclusion. The owner must explicitly accept the result. Transfer into the private FI environment, if ever desired, is a separate manual decision and process.
