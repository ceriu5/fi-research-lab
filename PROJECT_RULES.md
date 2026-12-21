# Project and contribution rules

## 1. Scope and authority

This is a public research workspace supporting Financial Intelligence (FI). Contributions are research submissions, experiments, and proposals—not approved findings, investment recommendations, or instructions to trade. The repository owner retains final review, merge, and publication authority.

The lab welcomes competing strategies and independent criticism. No contributor is expected to endorse the initial premium-harvesting hypothesis.

## 2. Privacy and security

Never commit:
- API keys, passwords, tokens, private keys, or other credentials.
- Brokerage statements, trading exports, account identifiers, balances, positions, board materials, or confidential FI records.
- Personal identifying information or private correspondence belonging to another person.
- Data that the contributor does not have permission to publish.

Use environment variables or a local secrets manager for credentials. Check staged changes before every commit. If a secret is exposed, revoke/rotate it immediately; deleting it in a later commit does not make it safe.

## 3. Research integrity

Every substantive experiment should state, where applicable:
- Research question and falsifiable hypothesis.
- Data source, collection date, provenance, inclusion/exclusion rules, and known gaps.
- Method, parameters, assumptions, and software versions.
- Baseline or comparison method.
- Training/development versus holdout evaluation.
- Metrics selected before inspecting final results.
- Results, uncertainty, failure cases, and limitations.
- Whether the analysis was exploratory, simulated, historical, or based on realized results.

Do not present correlation as causation, post-hoc pattern discovery as a successful prediction, or an untested claim as a validated result. Preserve null and negative results.

Keep research, projections, backtests, and paper trading separate from actual transactions and realized performance. Never label modeled or hypothetical outcomes as actual FI receipts or returns.

For strategy comparisons, consider risk, drawdowns, capital usage, liquidity, execution, transaction costs, slippage, and taxes where relevant—not headline returns alone.

## 4. Git workflow

- Work on a topic branch; do not push directly to `main`.
- Submit changes through a pull request.
- Explain what changed, why, how it was tested, and what review is requested.
- Do not merge a PR or change repository settings without owner approval.
- Do not add automated workflows that publish, merge, deploy, or transmit data without explicit approval.

## 5. AI assistance

Disclose when AI systems materially contributed to data processing, analysis, code, or report drafting. Record the provider/model and relevant settings when known. Verify generated claims, calculations, and code independently.

## 6. Separation from private FI

This repository is not connected to the private FI log. No credentials, automation, or access route may be configured to read or modify the private FI repository or its data. Public contributors do not receive access to private FI records. Any proposed reuse in FI must be reviewed and manually approved by the FI owner as a separate decision.
