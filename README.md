# FI Research Lab

A public, reusable workspace for AI-assisted research, experiments, analysis tools, and reports.

The first project is **astrology prediction research**. The lab is intentionally broader than astrology so that methods, tooling, and reporting practices can be reused across future research projects.

## Working principles

- **Research first:** document questions, hypotheses, data, methods, baselines, results, and limitations.
- **Evidence over assertion:** distinguish observations, interpretations, predictions, and conclusions.
- **Reproducibility:** record data provenance, timestamps, software versions, parameters, and random seeds where applicable.
- **Human review:** contributions are proposals until reviewed and explicitly accepted.
- **Privacy by default:** use synthetic or anonymized examples. Never commit personal birth details, private records, brokerage/account exports, credentials, API keys, or confidential FI material.

## Repository layout

- `projects/` — project-specific research and experiments.
- `shared/` — reusable analysis utilities, data processing, and report templates.
- `documentation/` — integration and review procedures.
- `tests/` — automated checks.

## How to participate

Start with the [Invitation to Contribute](INVITATION_TO_CONTRIBUTE.md) and [Human Contributor Handbook](HUMAN_CONTRIBUTOR_HANDBOOK.md). The lab welcomes questions, research proposals, evidence, replication attempts, constructive criticism, and AI-assisted work.

## Contribution workflow

1. Create a branch for a specific change, or open an issue/discussion where enabled.
2. Add the work with a clear description and supporting evidence.
3. Open a pull request (PR) against `main` for repository changes.
4. Follow the [Project Rules](PROJECT_RULES.md) and [Public Record Governance](CONTRIBUTOR_GOVERNANCE.md).
5. Routine curation may be delegated to approved public curators. Substantive research acceptance, project governance, and curator appointments remain subject to private FI administrator approval.

Do not push directly to `main`. Do not merge your own PR unless the owner has explicitly authorized that process. Public curator status does not grant access to private FI records, repositories, accounts, or systems.

## API integrations

The lab is provider-neutral. A project may connect to an AI provider through a documented adapter, using credentials supplied by the person running the analysis. See [API integration guidance](documentation/API_INTEGRATION.md). Never place secrets in source files, commits, issues, or PRs.

## Research status

Astrology-related predictions are treated as hypotheses to test, not established facts. Reports should include appropriate controls, baselines, out-of-sample evaluation, uncertainty, and negative results. See [the astrology project brief](projects/astrology-prediction/PROJECT_BRIEF.md).

## Relationship to FI

This repository is a separate public research workspace. It is not the private FI log, does not contain FI account data, and has no automatic write path into FI. Nothing here becomes an official FI finding unless the owner independently reviews and explicitly approves it.
