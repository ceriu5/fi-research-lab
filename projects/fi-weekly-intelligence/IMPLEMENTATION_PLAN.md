# Implementation Plan

## Phase 1 — Research contract (this change)

- Establish the report sections, source standards, and archive fields.
- Establish the privacy boundary: public research only; no private FI data or repository access.
- Define the owner review gate.
- Make the TipRanks-to-Smry URL-submission workflow an explicit research step, with retrieval-status and attribution fields.

## Phase 2 — Public-data and article research pipeline

- Add source adapters for public macro/economic releases, commodity and market quotes, company news/filings, and dividend calendars.
- Add optional TipRanks/Morningstar fields only where the data is available and can be attributed with observation dates.
- Prototype the ordinary Smry workflow: submit a TipRanks article URL, capture the readable output it returns, and record success, partial output, or failure.
- Confirm Smry's supported integration options before implementation. Do not assume an API, undocumented endpoint, or permission for automated submission; start with a human-assisted URL workflow if that is the supported route.
- Parse Smry-returned article output into structured analyst actions, targets, consensus/Smart Score references, catalysts, risks, dates, and source URLs.
- Verify material numbers and claims independently; keep article-reported claims separate from FI interpretation.
- Normalize records into a dated, deduplicated weekly research archive.
- Add tests for missing values, stale timestamps, duplicate stories, partial retrieval, retrieval errors, and source attribution.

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
- Smry-assisted articles retain the original TipRanks URL, Smry retrieval status/timestamp, and a coverage assessment.
- Material analyst claims and figures are independently checked where possible; unavailable verification is disclosed.
- News summaries link to the publisher and do not reproduce full protected article text.
- A generated report is a draft, not an approved FI recommendation.
