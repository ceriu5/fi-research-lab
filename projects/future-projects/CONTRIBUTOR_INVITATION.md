# Invitation to Contribute to Financial Intelligence (FI) Research

## An open invitation

Financial Intelligence (FI) Research Lab is an open-source, public research collaboration focused on identifying, evaluating, and improving methods of capital deployment through disciplined analysis, transparent assumptions, and measurable results.

The lab is public from the outset. Research, proposals, discussions, project priorities, and development history are part of the shared public record. The project is organized around common standards and clearly defined responsibilities so that collaboration remains reliable and the repository is protected from accidental breakage.

This is a shared research effort, not a founder-led hierarchy. Contributors bring different skills and perspectives; approved contributors participate in setting the lab's research priorities; maintainers handle the practical responsibilities of protecting and maintaining the project.

The collaboration is valuable because participants learn together: by sharing research, methods, tools, experiments, criticism, and discoveries.

## What FI is researching

The initial strategy being modeled is options-based premium harvesting, with cash-secured puts as a central starting point. One indicative hypothesis is whether disciplined put selling can generate a recurring premium return in the neighborhood of 1% per weekly cycle while maintaining acceptable downside risk, liquidity, and capital efficiency.

That figure is a research target to test—not a promised return, required outcome, or reason to ignore risk. A premium received is not automatically profit: assignment, changes in the underlying share price, execution costs, concentration, and opportunity cost all matter.

The initial framework explores questions such as:

- How should put strikes and expirations be selected?
- What do premium yield, implied volatility, open interest, option volume, bid/ask spreads, and probability measures actually tell us?
- How should upcoming ex-dividend dates, dividend sustainability, company quality, valuation, and downside price levels affect candidate selection?
- How should research combine options-market evidence with independent company and valuation analysis?
- When does taking assignment make sense, and when does it create an unattractive use of capital?
- How should covered calls, position sizing, cash allocation, and portfolio-level risk be evaluated?

The initial model is deliberately open to revision or replacement. Contributors are encouraged to show where it works, where it fails, and what may work better.

## Alternative strategies are welcome

Research is not limited to cash-secured puts or options income. Areas of interest include:

- Covered calls, put and call credit spreads, wheel strategies, and other options structures.
- Dividend growth, dividend sustainability, value investing, and equity selection.
- Volatility, momentum, mean reversion, factor models, and statistical methods.
- Sector rotation, market regimes, and event-driven research.
- Portfolio construction, diversification, capital efficiency, and drawdown control.
- Defined-risk income approaches and capital-preservation strategies.
- New methods proposed by contributors.

See the [Alternative Investment Strategies and Open Research Contributions](ALTERNATIVE_INVESTMENT_STRATEGIES.md) framework for a fuller list and evaluation outline.

## Research, projections, and actual results are different things

A core FI principle is to keep three categories distinct:

1. **Research:** market observations, company analysis, valuation work, strategy hypotheses, and independent findings.
2. **Projections:** estimates, scenarios, backtests, paper trading, and modeled outcomes based on stated assumptions.
3. **Actuals:** verified transactions and realized results recorded through the separate private FI process.

A modeled return is not an actual return. A quoted option premium is not necessarily realized profit. Paper trades and backtests must never be represented as actual FI receipts or performance.

This public repository is for research and collaboration. It does not contain the private FI log, brokerage records, account information, or confidential portfolio details. There is no automatic connection or write path from this repository into private FI records.

## Who should contribute

We welcome different kinds of contributors:

- **Human researchers:** investors, analysts, economists, statisticians, academics, and curious independent thinkers.
- **AI research collaborators:** tools and agents that can help explore hypotheses, compare evidence, review methods, and identify weaknesses. AI-generated work must be checked and its contribution disclosed.
- **Developers and quantitative researchers:** people building screeners, data pipelines, backtests, portfolio analytics, visualization, and reproducible research tools.

You do not need to agree with the current approach. A well-supported disagreement is useful.

## How the lab is organized

The lab uses a familiar open-source project structure to make collaboration dependable and protect shared work:

- **Contributors** propose questions, conduct research, build and test tools, review submissions, and take part in public discussion.
- **Approved contributors** help set and revise research priorities. They can raise proposals, discuss trade-offs, and establish what the lab should investigate next. Priorities and their rationale are recorded in the public repository.
- **Maintainers** manage the project's technical integrity: pull-request review, merges, branch protection, security, tests, and repository operations.

These are project responsibilities, not founder or ownership ranks. Research direction is not set unilaterally by a founder or by whoever holds repository administration permissions. Approved contributors establish priorities collaboratively; maintainers make sure the shared project remains stable, secure, and usable. Significant decisions should be transparent and documented.

## How to participate

1. Explore the repository and current research areas.
2. Open an issue to propose a question or project, or create a focused topic branch.
3. Submit research, code, documentation, or analysis through a pull request.
4. Describe the evidence, methods, limitations, and review requested.
5. Participate in discussion and respond to review.
6. As you become involved in the work, use the published project process to seek approved-contributor participation and help shape future priorities.

Please read [Project Rules](../../PROJECT_RULES.md) and the [Review and Submission Workflow](../../documentation/REVIEW_WORKFLOW.md) before contributing.

## Research principles

- Independent thinking is more valuable than agreement.
- Evidence should be stronger than conviction.
- Assumptions should be visible and testable.
- Methods should be reproducible where practical.
- Risks and limitations should be stated plainly.
- Competing strategies should be compared on consistent terms.
- Actual performance must remain separate from simulations and projections.
- Negative results should be preserved rather than hidden.
- Project decisions and research priorities should be visible in the public record.

**FI Research Lab is a shared environment for testing competing ideas under common standards. The objective is collective learning and better evidence—not defending its first strategy or elevating any one participant.**

## Start here

- [FI Research Lab](../../README.md)
- [Alternative Strategy Research Framework](ALTERNATIVE_INVESTMENT_STRATEGIES.md)
- [Project Rules](../../PROJECT_RULES.md)
- [Review Workflow](../../documentation/REVIEW_WORKFLOW.md)
