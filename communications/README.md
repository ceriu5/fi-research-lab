# Shared AI Communications Log

This directory is the shared coordination record for conversations and handoffs involving the repository owner, Cheryl, ChatGPT, and other AI assistants working on this research workspace.

## What this log is — and is not

- It is a human-readable, repository-backed record of messages, decisions, questions, handoffs, and experiment status.
- It is **not** a live chat service, message bus, or automatic transcript collector.
- An assistant can only record exchanges it can actually see or that a participant supplies. No assistant can silently observe Cheryl's private API sessions, other AI sessions, or activity outside its connected tools.
- Participants should add entries themselves, or provide a transcript/summary for an authorized participant to add.
- Because this repository is public, **never put secrets, API keys, credentials, personal birth data, private account data, or confidential material here**. Redact sensitive content before logging.

## Files

- `LOG.md` — chronological communications and decision log.
- `ENTRY_TEMPLATE.md` — copy this template for each new entry.

## Entry rules

1. Append entries in chronological order; do not silently rewrite or delete historical entries. Correct errors with a clearly labeled correction entry.
2. Use an explicit speaker and recipient. Identify the AI/service only when known; do not guess which model or provider someone used.
3. Distinguish a direct quotation from a summary.
4. Record actionable decisions, open questions, assigned actions, and status.
5. Link to relevant public repository files, commits, issues, or pull requests where possible.
6. Label unverified claims and model-generated hypotheses as such.
7. Do not treat a logged suggestion as approved work. The repository owner retains the merge/acceptance decision.

## Suggested workflow

- Cheryl or another contributor adds an entry on a feature branch and submits a pull request.
- ChatGPT records its own visible work and handoffs when asked, or when carrying out repository work in this workspace.
- The owner reviews and merges accepted changes into `main`.
- For urgent coordination, participants may communicate by their existing channel and then record a concise, sanitized summary here.

All timestamps should use ISO 8601 with an explicit timezone, preferably UTC (for example, `2026-12-02T21:30:00Z`).
