# FI Research Lab

A public, reusable workspace for AI-assisted research, experiments, analysis tools, and reports.

The first project is **astrology prediction research**. The lab is intentionally broader than astrology so that methods, tooling, and reporting practices can be reused across future research projects.

## Working principles

- **Research first:** document questions, hypotheses, data, methods, baselines, results, and limitations.
- **Evidence over assertion:** distinguish observations, interpretations, predictions, and conclusions.
- **Reproducibility:** record data provenance, timestamps, software versions, parameters, and random seeds where applicable.
- **Human review:** contributions are proposals until reviewed and explicitly accepted by the repository owner.
- **Privacy by default:** use synthetic or anonymized examples. Never commit personal birth details, private records, brokerage/account exports, credentials, API keys, or confidential FI material.

## Repository layout

- `projects/` — project-specific research and experiments.
- `shared/` — reusable analysis utilities, data processing, and report templates.
- `documentation/` — integration and review procedures.
- `tests/` — automated checks.

## Contribution workflow

1. Create a branch for a specific change.
2. Add the work with a clear description and supporting evidence.
3. Open a pull request (PR) against `main`.
4. The repository owner reviews the methods, evidence, privacy, and code.
5. Only the owner decides whether to merge or adopt a result.

Do not push directly to `main`. Do not merge your own PR unless the owner has explicitly authorized that process.

## API integrations

The lab is provider-neutral. A project may connect to an AI provider through a documented adapter, using credentials supplied by the person running the analysis. See [API integration guidance](documentation/API_INTEGRATION.md). Never place secrets in source files, commits, issues, or PRs.

## Research areas

- [Astrology prediction research](projects/astrology-prediction/PROJECT_BRIEF.md) — the initial project, treated as a hypothesis-testing exercise.
- [Alternative investment strategies and open research contributions](projects/future-projects/ALTERNATIVE_INVESTMENT_STRATEGIES.md) — an open framework for evaluating options, dividend, equity, quantitative, and capital-preservation approaches relevant to FI research.

## Research status

Astrology-related predictions are treated as hypotheses to test, not established facts. Reports should include appropriate controls, baselines, out-of-sample evaluation, uncertainty, and negative results. See [the astrology project brief](projects/astrology-prediction/PROJECT_BRIEF.md).

## Relationship to FI

This repository is a separate public research workspace. It is not the private FI log, does not contain FI account data, and has no automatic write path into FI. Nothing here becomes an official FI finding unless the owner independently reviews and explicitly approves it.
