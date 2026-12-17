# FI Weekly Intelligence

A public, research-only project for preparing a weekly market-intelligence packet that can be reviewed manually before any findings are considered for the private Financial Intelligence (FI) process.

## Boundary

This project is separate from the private ceriu5/financial-intelligence-log repository.

- Do not place brokerage exports, GnuCash books, account balances, holdings, transaction records, private board reports, credentials, or other confidential FI material here.
- Do not create credentials, automation, or access paths to the private FI repository or brokerage accounts.
- Research outputs are proposals, not official FI findings.
- Any transfer of approved conclusions into the private FI environment is a separate, manual action by the owner.

## Weekly output

The intended weekly research packet covers:

1. Macro and cross-asset regime: Federal Reserve, oil, natural gas, gold, silver, platinum, palladium, US dollar, Treasury yields and real yields, inflation, and economic activity.
2. Market and sector context: broad indices, volatility, sector leadership/rotation, and relevant catalysts.
3. Company and watchlist news: material developments, earnings, filings, analyst actions, and changes to the investment thesis.
4. Research snapshots: market price, TipRanks analyst consensus/targets/Smart Score when available, Morningstar fair value when available, dividends, and options liquidity where reliable data is available.
5. Forward scenarios: clearly labeled hypothetical 30-day scenarios with assumptions; never mix projected premiums with actual receipts.
6. Source register and change log: publication date, retrieval timestamp, source URL, affected tickers/indicators, and what changed versus the prior week.

## TipRanks + Smry article workflow

Smry is an intentional article-reading and summarization stage in the FI research workflow, not merely an incidental optional tool.

1. Collect relevant TipRanks article URLs for approved holdings/watchlist research and material market themes.
2. Submit each article URL to Smry using its supported URL-input workflow.
3. Capture the readable output Smry returns when available. Treat this as a retrieval aid; do not assume every URL will resolve or that every returned page contains the complete article.
4. Extract concise structured research: company/ticker, analyst or firm, rating/action, price target and direction, Smart Score or consensus data if explicitly present, thesis/catalysts, risks, publication date, and source links.
5. Compare repeated or conflicting analyst views across articles and weeks. Separate what the article reports from FI's interpretation.
6. Verify decision-relevant numbers and claims against original publisher pages, TipRanks pages where available, company filings/releases, and other independent sources.
7. Record the original TipRanks URL, Smry retrieval status, retrieval timestamp, article publication date, and any verification links. If Smry returns an error, partial output, or no content, record that limitation rather than inventing missing details.

The pipeline should test Smry's practical URL-in/output workflow before designing a deeper integration. Do not assume a public API, stable endpoint, or automation permission without confirming it from Smry's current documentation and actual behavior. Do not automate login, defeat authentication, or circumvent technical access controls. The aim is to use the ordinary Smry link-submission workflow and accurately report what it returns.

## Source discipline

- Prefer primary sources for company filings, earnings releases, Fed communications, economic releases, and dividend declarations.
- TipRanks and Morningstar values must include the exact source, observation/retrieval date, and the metric's definition where available.
- Preserve the original publisher link when Smry is used. Smry output is a research aid, not an independent source or substitute for verification.
- Do not republish full protected article text. Store concise original summaries, structured facts, and attributed analysis.
- If a metric cannot be verified, mark it Unavailable; do not estimate it or silently substitute another metric.
- Distinguish facts, source-reported opinions, FI interpretations, and scenario assumptions.

## Status

Blueprint and report contract. Data connectors and GitHub Actions are separate implementation stages and must preserve the privacy boundary and owner review gate.
