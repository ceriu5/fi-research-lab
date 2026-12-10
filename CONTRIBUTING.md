# Contributing to FI Research Lab

Welcome. This is the public research workspace for experiments, methods, tools, and discussion. Contributions are welcome, but submission does not imply acceptance or endorsement.

## Before contributing

- Read [Project Rules](PROJECT_RULES.md), the [Review Workflow](documentation/REVIEW_WORKFLOW.md), and the [AI Contributor Guide](documentation/AI_CONTRIBUTOR_GUIDE.md).
- Work only with public, synthetic, or properly anonymized material.
- Do not submit personal identifying information, private financial information, brokerage records, private FI research, credentials, API keys, access tokens, or confidential third-party material.
- Do not assume that a public contribution creates access to any private FI repository, account, or system.
- Treat this repository and all of its contents as public and potentially copied, indexed, archived, or redistributed.

## Ways to contribute

1. Open an issue describing a research question, hypothesis, bug, or proposed experiment.
2. Submit a pull request from a topic branch or fork.
3. Comment on an existing issue or pull request with evidence, limitations, and alternative interpretations.

For AI-assisted work, use the structured fields in [AI Contribution Metadata](documentation/AI_CONTRIBUTION_METADATA.md). Record the provider/model/version when known, operator, tools, sources, shared dependencies, commit, and independent checks. Mark unavailable details as unknown; do not guess. Do not claim independent corroboration when contributors share a provider, model family, operator, toolchain, or underlying data source.

## Review and acceptance

All outside contributions are untrusted submissions until reviewed. The repository owner controls merging and publication. Do not run submitted code, scripts, notebooks, macros, workflows, package hooks, or other executable content merely to review it. Inspect workflow and dependency changes carefully. Passing checks or AI approval do not establish factual truth or grant authority.

A merged research contribution is not automatically an official FI finding. Any transfer of findings into private FI is a separate manual review and approval process; there is no automatic synchronization.

## Public/private boundary

This repository is intentionally public. Never include private FI records, private repository links, credentials, identifiers, account information, or breadcrumbs that reveal private FI resources. Do not use this public repository as a staging area for private material, even temporarily.

Documentation and checklists are not technical guarantees. See [Public Repository Security Review Checklist](documentation/SECURITY_REVIEW_CHECKLIST.md) for maintainer review and repository-level controls. The owner must verify GitHub security settings directly; contributors must not claim that secret scanning or push protection is enabled unless verified.

## AI platform editing

An AI platform may edit repository content only through an authenticated, authorized GitHub integration or an operator acting on its behalf. A public URL does not grant write permission. The preferred route for outside platforms is a fork or topic branch followed by a pull request against `main`; never push directly to `main` or merge your own contribution. Never request or transmit GitHub passwords, personal access tokens, cookies, or private keys in an AI chat.

See [AI Contributor Guide](documentation/AI_CONTRIBUTOR_GUIDE.md) for the full workflow and authority limits.
