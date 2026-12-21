# FI Research Lab

A public, collaborative research workspace supporting **Financial Intelligence (FI)**: the disciplined study of investment strategies, markets, companies, valuation, options, portfolio construction, and capital allocation.

The lab is open from its inception. Its research, discussions, proposals, decisions, and development history are maintained in the public repository. It welcomes human researchers, developers, quantitative analysts, and AI research collaborators. It welcomes competing hypotheses and independent challenges. Its purpose is to test ideas—not to defend a predetermined strategy.

## Start here

- [Prospect Welcome Pack](documentation/PROSPECT_WELCOME_PACK.md) — what you can do, what you can learn, first projects, and how to participate.
- [Invitation to Contribute](projects/future-projects/CONTRIBUTOR_INVITATION.md) — what FI is researching, who can participate, and how to contribute.
- [Alternative Investment Strategies and Open Research Contributions](projects/future-projects/ALTERNATIVE_INVESTMENT_STRATEGIES.md) — initial research framework and areas open to investigation.
- [Project Rules](PROJECT_RULES.md) — privacy, security, research integrity, and repository governance.
- [Review and Submission Workflow](documentation/REVIEW_WORKFLOW.md) — how to submit and how review works.

## FI research framework

The initial strategy under investigation is options-based premium harvesting, with cash-secured puts as a starting point. An indicative research hypothesis is whether recurring put-premium returns in the neighborhood of 1% per weekly cycle can be pursued with acceptable risk, liquidity, and capital efficiency.

This is a hypothesis, not a promised return or fixed investment philosophy. Research should test strike and expiration selection, option liquidity, volatility, valuation, company quality, dividend considerations, assignment risk, covered-call opportunities, and portfolio-level exposure. Alternative strategies are explicitly welcome and may improve, replace, or disprove the initial approach.

## Keep the evidence categories separate

FI research uses three distinct categories:

- **Research:** market data, company analysis, valuation, strategy hypotheses, and independent findings.
- **Projections:** scenarios, estimates, backtests, paper trading, and modeled outcomes.
- **Actuals:** verified transactions and realized results maintained separately through the private FI process.

Do not present hypothetical premiums, modeled income, backtests, or paper trades as actual receipts or realized performance.

## Working principles

- **Research first:** state the question, hypothesis, data, methods, baseline, results, and limitations.
- **Evidence over assertion:** distinguish observations, interpretations, projections, and conclusions.
- **Reproducibility:** record data provenance, timestamps, software versions, parameters, and random seeds where applicable.
- **Fair comparison:** account for risk, drawdowns, costs, slippage, liquidity, capital usage, and taxes where relevant—not headline return alone.
- **Collaborative governance:** approved contributors establish research priorities through public discussion and recorded decisions.
- **Maintained project integrity:** maintainers administer review, merge, security, and repository-protection processes to prevent accidental breakage and preserve quality.
- **Privacy by default:** never commit private FI records, brokerage/account exports, balances, positions, credentials, API keys, or confidential material.

## Repository layout

- `projects/` — research projects, strategy frameworks, and contributor resources.
- `shared/` — reusable analysis utilities, data processing, and report templates.
- `documentation/` — integration and review procedures.
- `tests/` — automated checks.

## Contribution workflow

1. Create a topic branch for a focused contribution.
2. Explain the research question, data, methods, assumptions, and limitations.
3. Run relevant checks and inspect the complete diff.
4. Open a pull request against `main`.
5. Participate in review; changes are merged through the repository's documented review and protection rules.

Do not push directly to `main`. Maintainers review and merge contributions under the published project rules. This is a standard safeguard for a shared code and research repository, not a founder-based governance model.

## Public governance

The lab has no founder-based hierarchy. Project governance is organized around responsibilities:

- **Contributors** propose, research, build, test, review, and discuss work.
- **Approved contributors** participate in setting and revising research priorities. Priority proposals, discussion, and decisions are recorded publicly.
- **Maintainers** protect the quality and continuity of the project: reviewing changes, managing merges, maintaining repository settings and workflows, and addressing security or operational issues.

These responsibilities are distinct. Repository permissions exist to protect the shared project and do not create ownership of its research direction. Maintainers should make governance and technical decisions transparently and explain material decisions in the public record. The lab's research priorities are set collaboratively by approved contributors, not unilaterally by a founder or repository administrator.

The collaboration is grounded in collective learning: sharing methods, evidence, tools, criticism, and discoveries so that everyone can improve their understanding and work.

## AI and external tools

The lab is provider-neutral. AI systems may assist with research, coding, review, and report drafting. Material AI contributions should be disclosed, generated claims and code independently checked, and provider/model details recorded when known. Use documented adapters and credentials supplied locally by the person running the analysis. Never place secrets in source files, commits, issues, or PRs.

## Relationship to private FI

This public research workspace is separate from the private FI log and actual account records. Public contributors do not receive access to private records. Nothing here is automatically written into private FI. Any proposed adoption into private FI processes is a separate decision requiring explicit manual approval. This separation does not limit or gate the public status of the Research Lab: the lab itself remains public from the outset.
