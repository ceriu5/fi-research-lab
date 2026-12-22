# Project and contribution rules

## 1. Scope and collaborative governance

This is a public research workspace supporting Financial Intelligence (FI). The lab is public from its inception: research, discussions, proposals, project decisions, and development history belong in the public repository.

The lab has no founder-based governance hierarchy. Its governance is based on transparent project responsibilities:

- **Contributors** may propose research, submit experiments, build tools, review work, and participate in discussion.
- **Approved contributors** participate in establishing and revising research priorities. Priority proposals and decisions should be discussed and recorded publicly.
- **Maintainers** administer the repository and protect project integrity through review, merge controls, security practices, CI, and maintenance of project infrastructure.

Research priorities are set collaboratively by approved contributors. Maintainer permissions are operational safeguards; they do not confer unilateral authority over research direction. Material governance decisions should be explained in the public record. Use documented, consistent procedures rather than informal founder discretion.

Contributions are research submissions, experiments, and proposals—not automatically approved findings, investment recommendations, or instructions to trade. The lab welcomes competing strategies and independent criticism. No contributor is expected to endorse the initial premium-harvesting hypothesis.

The collaboration's value is collective learning: shared research, methods, tools, experimentation, constructive criticism, and knowledge.

## 2. Privacy and security

Never commit:
- API keys, passwords, tokens, private keys, or other credentials.
- Account identifiers, financial statements, trading exports, balances, positions, board materials, or other confidential information that is not authorized for public release.
- Personal identifying information or private correspondence belonging to another person.
- Data that the contributor does not have permission to publish.

Use environment variables or a local secrets manager for credentials. Check staged changes before every commit. If a secret is exposed, revoke/rotate it immediately; deleting it in a later commit does not make it safe.

### Private AI conversations are not project contributions

A contributor's conversations with an AI assistant are separate from participation in this public repository.

- Repository access, a GitHub invitation, an approved contributor role, or connecting an AI assistant to GitHub does **not** authorize access to the contributor's past or ongoing AI conversations, chat history, saved memories, personal files, or unrelated account content.
- An AI assistant or connector must not search, retrieve, summarize, quote, export, upload, or disclose any such private material for this project unless the user explicitly selects the specific material and authorizes that specific disclosure.
- Do not infer consent from a general request to join, contribute, connect an account, use an AI assistant, or help with the project.
- Only the exact content deliberately selected and submitted by the contributor may cross into the public project record. Do not include surrounding conversation, hidden context, memory, or additional excerpts unless separately selected and authorized.
- Before publishing selected conversation excerpts or derived material, make sure the contributor understands that material committed to this public repository can be read, copied, indexed, and retained by others.
- If authorization is ambiguous, do not publish or transmit the material. Ask the contributor to identify and approve the exact content first.

This rule applies to human contributors, AI assistants, AI agents, bots, and integrations. A connector's technical permissions do not expand the user's consent.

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

Keep research, projections, backtests, and paper trading distinct from verified transactions and realized performance. Never label modeled or hypothetical outcomes as actual receipts or returns.

For strategy comparisons, consider risk, drawdowns, capital usage, liquidity, execution, transaction costs, slippage, and taxes where relevant—not headline returns alone.

## 4. Git workflow and project integrity

- Work on a topic branch; do not push directly to `main`.
- Submit changes through a pull request.
- Explain what changed, why, how it was tested, and what review is requested.
- Use required reviews, status checks, and branch protection to prevent accidental breakage.
- Maintainers review and merge changes under the published workflow. No one should approve their own work as the sole reviewer.
- Do not merge a PR or change repository settings outside the permissions and review procedures established for maintainers.
- Do not add automated workflows that publish, merge, deploy, or transmit data without explicit approval through the project's documented governance.

These controls are standard safeguards for a shared open-source project. They are not a founder-based chain of command and do not replace contributor-led research prioritization.

## 5. AI assistance

Disclose when AI systems materially contributed to data processing, analysis, code, or report drafting. Record the provider/model and relevant settings when known. Verify generated claims, calculations, and code independently.

All AI assistants and agents working with this repository must follow the privacy boundary in Section 2 and the detailed connector requirements in [API integration guidance](documentation/API_INTEGRATION.md). If a requested action would require private conversation content that has not been explicitly selected and authorized for submission, stop and ask; do not access or publish it.
