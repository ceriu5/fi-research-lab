# Security and privacy reporting

This repository is public. Do not open a public issue containing credentials, tokens, personal information, private financial data, private FI details, or exploit details that could expose a private system.

## Reporting

If you believe you found a security issue:

1. Do not publish exploit details or sensitive material in an issue or pull request.
2. Use GitHub's private vulnerability reporting for this repository if enabled, or contact the repository owner through a private channel.
3. Include only the minimum information needed to investigate.
4. Do not include the secret itself in a report, screenshot, log, or AI prompt.

## If a secret or private information is exposed

Treat any exposed credential as compromised:

1. Revoke or rotate the credential immediately at the issuing service. Removing a file or rewriting Git history does not make an exposed credential safe.
2. Notify the repository owner privately. Do not repeat the sensitive value in the notification.
3. Remove or restrict the exposed public material where practical. Assume copies may remain in forks, clones, caches, notifications, archives, and third-party indexes.
4. The repository owner should assess whether Git history rewriting is needed. Coordinate it carefully because it affects clones and open pull requests and does not replace credential revocation.
5. Review relevant service logs and accounts for possible misuse.
6. Record the incident and remediation without preserving the exposed value.

## Repository safeguards

The maintainer should verify GitHub secret scanning, push protection, Dependabot features, and private vulnerability reporting in repository settings where available. Do not assume these features are enabled merely because this file describes them.

Before merging, follow [the Public Repository Security Review Checklist](documentation/SECURITY_REVIEW_CHECKLIST.md). Treat all external text and code as untrusted. Do not execute external contributions or enable automation based solely on a contributor request.

This guidance reduces risk but cannot guarantee that public submissions are free of sensitive information.
