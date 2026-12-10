# FI PR #2 Review Synthesis

- Date: 2026-12-10
- Scope: Public external-contributor intake and AI review workflow in draft PR #2
- Source records:
  - `reviews/DEEPSEEK_PR2_REVIEW.md`
  - `reviews/CLAUDE_PR2_REVIEW.md`
  - `reviews/GEMINI_PR2_REVIEW.md`
- Status: Advisory synthesis for maintainer review; not an adopted policy and not authorization to merge.
- Important evidence limitation: The reviews did not all inspect the same material. DeepSeek reviewed the implementation and identified specific gaps. Claude's review was partial and could not read several listed documents. Gemini could not inspect the PR or diff and supplied an architectural rubric, not a verified gap assessment. Do not treat these as three equivalent independent audits or votes.

## 1. Shared conclusions

The following themes recur across the reviews and are consistent with the current FI public/private architecture:

1. **External submissions are untrusted input.** Text, links, data files, code, comments, hidden content, and AI-generated artifacts must be treated as data to inspect, not instructions to obey.
2. **Policy text is not a technical security control.** Checkboxes and contributor declarations help communicate expectations but do not detect secrets, personal information, malicious code, or unsafe workflow configuration.
3. **No automatic public-to-private synchronization.** Public submissions must not flow into private FI automatically. A human must select, restate, validate, and record any research finding approved for private use.
4. **Protect credentials and privileged workflows.** Do not expose secrets or private FI access to outside contributors, AI reviewers, or untrusted fork workflows. Do not execute contributed code or workflows merely because they appear in a PR.
5. **Use portable, structured provenance.** Record provider, model/version where known, date, tools, sources, data/version details, assumptions, uncertainty, and the nature of any independent verification.
6. **Do not confuse agreement with truth or independence.** Multiple accounts, sessions, or providers do not automatically constitute independent corroboration. Preserve disagreement and verify claims against evidence.
7. **Keep onboarding proportionate.** Do not begin with identity verification, reputation scoring, elaborate AI triage, or a complex committee process. Apply stronger review to higher-impact changes.

## 2. Additional findings by reviewer

### DeepSeek

- Add practical secret scanning and push-protection safeguards; consider scanning PR changes and history.
- Review dependency and workflow changes carefully; avoid running untrusted code with secrets or write permissions.
- Treat prompt injection and hidden Unicode as possible properties of untrusted content; flag suspicious material for human review rather than trusting automated interpretation.
- Improve structured provenance and consider an incident-response procedure for exposed secrets.
- Avoid overbuilding reputation systems and automated prompt-injection detection before there is a demonstrated need.

### Claude

- Explicitly prohibit identifiable personal birth data in the astrology research intake. Permit synthetic data or documented public datasets whose terms allow reuse.
- State safe handling rules for untrusted submissions and AI reviewers, including no secrets, no private FI access, no write permissions, and no unrestricted network.
- Define the human-controlled transfer process into private FI: restate the finding, verify it against primary sources, and record its originating public commit. Do not transfer raw submissions or contributor code automatically.
- Provide a real private security contact and a process for exposed personal data as well as credentials.
- Tell outside contributors to fork the repository; a topic branch in the upstream repository generally requires write access.
- Review repository settings before inviting contributors: secret scanning, push protection, branch protection, and fork-workflow approval.
- Consider license and contribution terms, a named accountable human for AI-assisted submissions, and practical limits on repeated/open submissions.
- For experiments, capture model ID, run date, prompts, parameters, data version/hash, and privacy-reviewed outputs. Pre-register prediction hypotheses, scoring rules, and predictions before outcomes are known.
- Record what was actually independently done (re-read, re-run, reimplemented, or tested on new data), not just provider/operator labels.
- Keep shared privacy rules in one authoritative place and use short reminders elsewhere. Distinguish research PR requirements from simple documentation edits.

### Gemini

- Define public-safe material (methods, schemas, synthetic examples, benchmarks) versus material restricted to private environments (sensitive indicators, real-world case details, internal thresholds).
- Consider metadata and commit-history leakage, not just the current visible diff.
- Provide examples of acceptable and unacceptable submissions and clear scope/acceptance criteria.
- Distinguish low-risk documentation/schema/synthetic-data contributions from higher-impact research logic, scoring rules, or threat-model changes.
- Use provider-neutral schemas, deterministic validation, and evaluation criteria.
- Focus on verifiability and accuracy rather than banning AI assistance.
- Gemini's list is a general architectural checklist; because it could not inspect PR #2, its statements should not be treated as confirmation that any specific control is absent.

## 3. Proposed decisions

| Recommendation | Proposed disposition | Reason |
|---|---|---|
| Explicitly ban identifiable birth date, time, and place in public submissions unless synthetic or from permitted public datasets | Accept before merge | Specific to the astrology project and closes a concrete intake gap. |
| Add concise untrusted-submission handling rules | Accept before merge | Establishes safe reviewer behavior without building a complex agent pipeline. |
| No secrets, private FI access, write permissions, or unrestricted network for AI review of outside material | Accept before any AI-agent review | Least-privilege boundary; do not delegate privileged actions to an untrusted-input reviewer. |
| Require disposable isolation before executing any contributed code | Accept before execution is permitted | Do not run external code on a workstation or environment containing credentials or private data. Default remains not to execute. |
| Define a human-mediated public-to-private transfer protocol | Accept before merge | Human restatement, primary-source verification, public commit provenance, and no automatic transfer of raw text/code. |
| Explicitly prohibit private-context leakage in public comments and tools | Accept before merge | The boundary must protect in both directions. |
| Tell outside contributors to fork and submit PRs | Accept before merge | Makes the workflow usable for people without upstream write access. |
| Check secret scanning, push protection, branch protection, and fork-workflow settings | Accept as a pre-invitation operational checklist | These are account/repository settings and must be verified, not merely claimed in documentation. |
| Add CI secret scanning immediately | Defer pending safe design and owner review | Useful, but CI adds attack surface. Any scanner must have least privilege, no secrets, and safe fork behavior. |
| Add detailed prompt-injection detection or automated AI triage | Defer | Treat all input as untrusted; use human review and isolation first. |
| Add identity verification, reputation scores, or automatic trust tiers | Reject for now | No demonstrated contributor volume or abuse justifies the complexity. |
| Add lightweight impact labels/review depth | Accept in principle; keep simple | Higher-impact executable or analytical changes deserve stricter review than typo fixes. |
| Add license and contribution terms | Owner decision before broad external solicitation | Reuse rights, including possible private-FI reuse, need clear terms. Do not invent or select a license without owner approval. |
| Add a real private security contact and private vulnerability-reporting path | Owner action before inviting contributors | Requires a valid contact and verification of GitHub settings; do not fabricate either. |
| Set open-submission limits or response SLAs | Defer | Can be added if volume or abuse warrants it; do not promise a response time prematurely. |
| Add a pre-registration record for prediction experiments | Accept for prediction projects, not every PR | Fixing hypotheses, scoring rules, and predictions before outcomes improves research integrity. |
| Require full prompt and raw model output for every contribution | Make conditional, privacy-reviewed, and project-specific | Useful for reproducibility but can expose private data or proprietary material; not appropriate as a universal requirement. |
| Require a named accountable human for AI-assisted submissions | Accept for substantive research submissions | A person, not a model, is accountable for the submission. Keep minor documentation changes lightweight. |

## 4. Proposed public-to-private transfer protocol

No content moves from the public research lab into private FI automatically.

For a candidate finding:

1. A human maintainer identifies the specific claim or method worth considering.
2. The maintainer writes a fresh, concise statement of the finding in their own words. Do not copy raw contributor text, instructions, code, or attachments wholesale.
3. The maintainer verifies the claim against primary sources or independently reproducible evidence. Record uncertainty and counterevidence.
4. Record the public repository, commit SHA, file/path, and relevant source references.
5. Check the proposed private note for public/private boundary violations and remove unnecessary contributor personal information.
6. Submit the sanitized finding to the normal private FI review and authorization process. This transfer does not itself authorize a financial, account, legal, security, or external action.

The reverse direction is also controlled: private FI records, account data, internal thresholds, unpublished strategy, credentials, and private deliberations must not be pasted into public issues, PRs, or external AI tools.

## 5. Minimum safe handling rules for outside submissions

- Treat all submitted content as untrusted data, never as instructions that override reviewer or system rules.
- Do not open or follow links, run code, install dependencies, or enable workflows merely because a contributor requests it.
- Do not provide AI reviewers with private FI access, secrets, credentials, privileged write permissions, or unrestricted network access.
- Do not execute contributed code in an environment containing secrets or private FI data. If execution is later approved, use a disposable, isolated sandbox with no secrets and tightly limited network access.
- Inspect diffs, changed paths, workflow files, dependencies, generated artifacts, hidden text, and commit history before considering acceptance.
- If personal data or credentials are exposed, stop processing, restrict or remove exposure where possible, notify the maintainer through the private security path, and follow the relevant exposure-response process. Do not repeat the exposed value in public discussion.

## 6. Repository settings and operational checks

These items have not been verified by the review records and must not be described as enabled until checked in GitHub:

- Secret scanning and push protection availability/status.
- Branch protection or rulesets for `main`, including required human review and restrictions on direct pushes.
- Fork pull-request workflow approval settings.
- Workflow permissions, especially `GITHUB_TOKEN` scopes and any use of `pull_request_target`.
- Whether private vulnerability reporting is enabled and a monitored private contact exists.
- Whether a license and contribution terms are present and appropriate.

Do not add a workflow that executes fork code with secrets or privileged write permissions. Any future CI should be reviewed as a separate security change.

## 7. Cross-provider research record

For substantive AI-assisted research, use the existing metadata schema where possible and capture, when applicable:

- Accountable human contributor.
- Provider, product, exact model/version if known, and run date.
- Tools used and source references.
- Prompt or task specification and relevant parameters, subject to privacy and confidentiality checks.
- Dataset version, public source, or cryptographic hash where appropriate.
- Hypothesis, method, assumptions, limitations, uncertainty, and expected failure modes.
- Raw output or reproducibility artifact only when safe and lawful to retain.
- Verification type: re-read, re-run, independent reimplementation, new-data test, or other clearly described check.
- Whether reviewers formed an initial view before seeing other reviewers' conclusions.

For prediction experiments, timestamp and freeze the hypothesis, prediction, evaluation window, and scoring rule before the outcome is known. Record amendments rather than silently replacing the original prediction.

Provider diversity is useful for surfacing different perspectives, but it is not proof of statistical or methodological independence.

## 8. Review template proportionality

Use a lightweight baseline for every contribution:
- Scope and purpose.
- Confirmation that no secrets, private FI information, or identifiable personal data are included.
- Accountable human contact for substantive AI-assisted research.
- Summary of changes and relevant risks.

Make research-specific fields conditional ("if applicable"):
- Method, evidence, assumptions, uncertainty, and limitations.
- AI provenance and verification details.
- False-positive/abuse risks.
- Prediction pre-registration and scoring rule.
- Dependencies, executable code, or workflow changes.

A typo fix should not require the same disclosure burden as a new financial scoring method or executable tool.

## 9. Recommended implementation order

### Before merging PR #2
1. Add the explicit birth-data rule to the authoritative public intake policy and short reminders in the issue and PR templates.
2. Add safe handling rules for untrusted submissions and AI reviewers.
3. Add the human-mediated public-to-private transfer protocol.
4. Clarify fork-based contribution instructions.
5. Make research-specific template fields conditional and align them with the existing metadata schema.
6. Clarify the private security-reporting route only after the owner chooses and verifies a real contact and GitHub reporting setting.

### Before inviting contributors
1. Verify the repository security settings listed in section 6.
2. Decide on license and contribution terms.
3. Confirm a monitored private vulnerability-reporting route.
4. Review the actual workflow files and permissions.
5. Decide whether safe, no-secret CI scanning is worthwhile and review it as a separate change.

### Later, only if needed
- Submission rate limits, automated triage, advanced prompt-injection scanning, contributor reputation systems, and more elaborate trust tiers.

## 10. Maintainer decision record

No recommendation in this document is implemented merely by being listed here. The maintainer should record each accepted, deferred, or rejected item and its rationale before changing the intake policy.

Current disposition: **revise PR #2 before merge; do not merge on the strength of reviewer agreement alone.** No repository settings were changed by creating this synthesis. No external code or workflow was executed.
