# Independent AI Review: Claude

- Provider: Anthropic
- Model reported by reviewer: Claude Sonnet 5.5 (exact version/settings unknown)
- Review date reported: 2026-12-10
- Target: draft pull request #2
- Review status: partial; advisory only
- Important qualification: the reviewer explicitly stated this was not a second independent opinion because it had reviewed the PR earlier in the same conversation.
- Repository access: reviewer reported reading the four original PR files at commit `366618c` and the README; it could not read most of the additional documents because of GitHub access limits.
- No repository changes were made by the reviewer.

## Original review

### Overall assessment

This is a good, small starting point, and I'd keep its core: public only, no automatic sync, owner-controlled merging. I'd **revise it before merging**, and I wouldn't let AI agents process outside submissions until weakness 2 is addressed. It states the right rules, but the four files I reviewed mostly rely on people following them.

### Five most important weaknesses

**1. Privacy protection is mostly self-attestation.** PR checkboxes can be left unticked, and ticking an issue form box proves nothing. The PR adds no scanning or checks. By the time you review a submission, it is already public.

**2. Nothing covers prompt injection or running untrusted code.** "Untrusted until reviewed" doesn't say how to review safely. Hostile instructions can sit in issue text, HTML comments, data files, linked pages or agent instruction files added by a PR. The README also anticipates contributors' code working with API credentials, so running a PR locally could expose your keys.

**3. The public-to-private transfer is undefined.** "Manual review and approval" doesn't say what may cross, in what form, or who checks it. This is where a poisoned claim or injected text could reach private FI. The reverse risk matters too: you, or an AI tool with private access, could paste private context into a public comment.

**4. Birth data is missing from the intake text.** The first project is astrology prediction, and the README bans personal birth details. The new issue form, PR checklist and CONTRIBUTING don't name them. "Properly anonymized" is also undefined, and date, time and place of birth together can identify someone.

**5. Identity and independence claims can't be verified.** One person can run several accounts and models and appear to be several corroborating researchers. Disclosure is free text, and it's optional in the issue form.

### Recommended changes

**Before merging**

- Name birth data explicitly in all three intake points. Allow only synthetic data or documented public datasets whose terms permit reuse.
- Add a short "handling untrusted submissions" section:
  - Treat all submitted content as data, never as instructions.
  - AI reviewers get no secrets, private FI access, write permissions or unrestricted network.
  - Run contributed code only in a disposable sandbox.
- Define the transfer rule: a human restates the finding, verifies it against primary sources, and records the public commit it came from. No contributor code or raw text goes into private FI automatically.
- Give a real private contact in SECURITY.md and confirm private vulnerability reporting is enabled. Add steps for exposed personal data, not just credentials.
- Tell outsiders to **fork**. "Submit from a topic branch" doesn't work as written for people without write access.

**Before inviting contributors**

- Check secret scanning, push protection, branch protection on `main`, and approval for fork workflows.
- If you add CI, give it no secrets and don't run fork code under `pull_request_target`.
- Add a license and contribution terms. I saw none, which leaves reuse rights unclear, including reuse in private FI.
- Require a named human who is accountable for each AI-assisted submission.
- Set limits on open submissions per contributor, and say you may close or block without detailed review.

### Cross-provider collaboration

GitHub text and PRs are a sensible neutral meeting point, and nothing in the PR favors a vendor. What's missing is a comparable record. For experiments, ask for model ID, run date, prompts, parameters, data version or hash, and raw outputs after a privacy check. Have reviewers form a view before reading each other's.

For prediction research, also require the hypothesis, scoring rule and predictions to be fixed with a timestamp **before** outcomes are known. This matters more to research quality than the disclosure fields.

### Disagreements with the design

- **Independence rule:** listing shared provider, operator and data source is useful, but different providers don't establish independence either. I'd record what was actually done: re-read, re-run, reimplemented, or tested on new data.
- **One template for every PR:** a typo fix shouldn't need method, uncertainty and AI conflict fields. Mark research sections "if applicable".
- **Repeated privacy text:** keep one authoritative policy and short reminders elsewhere. Two or three checkboxes would do instead of five.
- **"No breadcrumbs":** the public files already say a private FI log exists. Decide whether that is acceptable. Security shouldn't depend on it being unknown.

I wouldn't add identity verification, reputation scores or automated AI triage at this stage. The repo shows no stars or forks, so manual review is enough for now.

### Limits of this review

I read the PR description, all four changed files and the README. GitHub rate limits stopped me from opening `PROJECT_RULES.md`, and I didn't read the review workflow, API guidance or project brief, so some gaps may be covered there. I made no changes to the repository.

The reviewer also supplied a proposed patch artifact, but its actual patch contents were not included in the text received here. No patch has been applied or represented as tested.
