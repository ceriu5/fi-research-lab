# Implementation Plan

## Phase 1 — Research contract (this change)

- Establish the report sections, source standards, and archive fields.
- Establish the privacy boundary: public research only; no private FI data or repository access.
- Define the owner review gate.

## Phase 2 — Public-data research pipeline

- Add source adapters for public macro/economic releases, commodity and market quotes, company news/filings, and dividend calendars.
- Add optional TipRanks/Morningstar fields only where the data is legitimately accessible and can be attributed with observation dates.
- Treat Smry.ai as a reading/summarization aid for legitimately retrievable or user-provided content; preserve publisher links and avoid copying protected text.
- Normalize records into a dated, deduplicated weekly research archive.
- Add tests for missing values, stale timestamps, duplicate stories, and source attribution.

## Phase 3 — GitHub Actions research draft

- Run a scheduled weekly research build and allow a manual workflow dispatch.
- Use only public market/research inputs and narrowly scoped secrets for any optional provider integrations.
- Generate a draft Markdown/PDF research packet and upload it as a workflow artifact.
- Do not automatically publish, merge, or transfer anything into the private FI repository.
- Require owner review before a research finding is treated as approved.

## Phase 4 — Manual FI integration

- The owner may manually transfer approved aggregate research conclusions into the private FI process.
- Actual transactions, receipts, holdings, equity, and account projections remain sourced from the private books and are never copied into this public repository.
- Any future change to this separation requires a separately documented decision and review.

## Acceptance checks

- No secrets, brokerage data, GnuCash files, account identifiers, balances, or private reports in this project.
- Every sourced figure has a source URL and observation/retrieval date.
- Analyst targets, fair value, market prices, and option quotes remain distinct metrics.
- Projected premiums and dividends are labeled hypothetical and are not represented as actual receipts.
- Macro commentary tests correlations and divergences without asserting unsupported causation.
- News summaries link to the publisher and do not reproduce protected article text.
- A generated report is a draft, not an approved FI recommendation.
