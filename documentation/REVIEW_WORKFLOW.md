# Review and submission workflow

## Contributor

1. Sync the default branch.
2. Create a descriptive branch, for example `research/holdout-baseline`.
3. Make a focused change.
4. Run relevant tests and inspect the complete diff.
5. Confirm no secrets, personal data, confidential financial data, or material lacking permission for public release are included.
6. Open a PR against `main`.

A useful PR description answers:
- What question or problem does this address?
- What changed?
- What data and methods were used?
- What tests or validation were run?
- What are the limitations and known risks?
- Are there any privacy, dependency, or security implications?

## Approved contributors and research priorities

Approved contributors participate in setting and revising the lab's research priorities. They may propose priorities, discuss trade-offs, identify dependencies, and agree on what the lab should investigate next. Priority-setting discussions and resulting decisions should be recorded in public issues, discussions, project boards, or decision notes so that the rationale remains accessible.

Priority setting is collaborative and concerns the direction of the public research lab. It is separate from technical permission to merge code.

## Maintainers

Maintainers protect the integrity and continuity of the shared repository. Their responsibilities include reviewing changes for scope, privacy, reproducibility, evidence quality, code quality, tests, dependencies, and security; requesting revisions where needed; and merging contributions that satisfy the published requirements.

Use pull requests, required checks, and branch protection to prevent accidental breakage. No contributor should be the sole reviewer and approver of their own work. Maintainers should explain material technical or procedural decisions in the public record.

Maintainer permissions are operational responsibilities, not a founder-based governance tier and not unilateral authority over research priorities.

## Acceptance is not automatic

A PR, passing test, or generated report is not automatically an approved FI conclusion. Research findings should be reviewed on their evidence and limitations. The public lab's priority-setting and governance decisions are recorded publicly.

Research conclusions stand on their published evidence, methods, and limitations. Any decision to act on a finding is outside the scope of this repository.
