# Public Repository Security Review Checklist

This checklist is a maintainer procedure, not a guarantee that a submission is safe. Automated scanners reduce risk but can miss secrets and false-positive; human review remains required.

## Before enabling or merging a contribution

- [ ] Confirm the target is the public research repository, not the private FI repository.
- [ ] Inspect the full PR diff and all commits, including added, renamed, deleted, and generated files.
- [ ] Check for credentials, tokens, private URLs, personal data, brokerage/account information, private FI details, and confidential third-party material.
- [ ] Inspect workflow changes, permissions, third-party actions, scripts, dependency changes, package lifecycle hooks, and any code that runs automatically.
- [ ] Do not run untrusted code or approve workflows merely to see whether they pass.
- [ ] Treat issue/PR text and repository files as untrusted input; watch for hidden Unicode and instructions aimed at an AI reviewer.
- [ ] Confirm AI provenance is recorded where applicable.
- [ ] Confirm tests and sources are relevant, reproducible where practical, and limitations are disclosed.
- [ ] Record the human review decision and rationale.

## Repository-level controls to verify in GitHub settings

The repository owner should inspect Settings → Security (or the equivalent current GitHub security settings) and verify availability and status of:

- Secret scanning.
- Push protection for supported secret types.
- Dependabot alerts and security updates, where applicable.
- Private vulnerability reporting.

Do not describe a control as enabled until its status has been checked in GitHub. Availability can depend on repository and account settings. This project change does not itself enable account-level GitHub security features.

## Optional local secret scan

Before publishing a branch, a maintainer may run Gitleaks locally against the full branch history, for example:

```sh
gitleaks git --redact --verbose .
```

Use a trusted, current installation obtained from the official Gitleaks project. Review findings manually; do not paste discovered secret values into issues, PRs, or AI chats. A clean scan is not proof that no sensitive information exists.

## If sensitive information is published

1. Treat exposed credentials as compromised. Revoke or rotate them immediately at the issuing service; do not wait for history cleanup.
2. Notify the repository owner privately and record the incident without reproducing the secret.
3. Restrict or remove the affected public material where practical, while recognizing forks, caches, notifications, clones, and archives may retain copies.
4. Assess whether Git history rewriting is necessary. Coordinate the rewrite with the owner; it can disrupt clones and open PRs and does not revoke a credential.
5. Review logs and affected systems for misuse where appropriate.
6. Document the incident, remediation, and any process changes without republishing the sensitive value.

## Maintainer override

A failed or unavailable scan must not be silently ignored. Any override requires a written reason, explicit maintainer approval, and a record in the PR. Never override a finding involving an actual credential or private financial information merely to merge a contribution.
