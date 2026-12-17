# Independent AI Review: Gemini

- Provider: Google
- Model/version: Not specified in the supplied review
- Review date: Not specified in the supplied review
- Target: draft pull request #2, `ceriu5/fi-research-lab`
- Review status: architectural rubric and critique; not a direct line-by-line review
- Repository access: reviewer stated it could not access or inspect PR #2 or its exact diff.
- Changes made: none reported.

## Original review

### Overall Assessment

External-contributor intake for Financial Intelligence (FI) carries higher stakes than standard open-source contribution workflows. Even when research is conceptual, analytical, or tooling-focused, FI workflows risk leaking sensitive typologies, real or semi-real financial indicators, operational blind spots, or proprietary detection logic if public and private boundaries are porous.

An effective intake design should treat external submissions as untrusted input, enforce hard air-gapping between public intake and sensitive/private artifacts, keep contributor onboarding lightweight enough for legitimate researchers without sacrificing accountability, and remain model-agnostic so contributors and maintainers are not locked into a single AI vendor or prompt format.

### Evaluation Across the Six Focus Areas

#### 1. Security and Privacy Risks

- Data leakage and PII/SAR exposure: external contributors may inadvertently paste client data, account identifiers, transaction patterns tied to real entities, or material that tips off or mirrors suspicious activity reporting.
- Secrets and credentials in diffs: API keys, sandbox tokens, webhooks, or internal endpoints committed in PRs, issues, or AI-generated test fixtures.
- Supply-chain and CI/CD risk: pull requests from forks or external contributors running automated workflows (linters, tests, LLM evaluators) can exfiltrate secrets or execute untrusted code if permissions (`GITHUB_TOKEN` scopes, secrets on `pull_request_target`) are overbroad.

#### 2. Strength of Public / Private Separation

- One-way vs. two-way leakage: public repos and issue trackers often act as an accidental bridge into private notes, internal threat intelligence, or private evaluation datasets if maintainers copy-paste context without sanitizing it.
- Metadata and commit history leaks: force-pushes, draft PRs, issue comments, or forked branches can expose internal names, draft filenames, or sensitive context before a maintainer catches it.
- Sanitization standards: a strong process defines explicit rules for what stays public (methods, schemas, synthetic examples, benchmarks) versus what belongs only in an isolated/private environment (sensitive indicators, real-world case details, internal thresholds).

#### 3. Practicality of Contributor Onboarding

- Friction vs. signal: heavy legal/compliance hurdles up front deter genuine researchers, while zero friction floods maintainers with low-effort or off-target submissions.
- Clear scope and templates: contributors need concrete examples of good vs. bad submissions, synthetic data guidelines, and clear acceptance criteria before spending time drafting a PR.
- Fast triage loop: a slow or opaque review queue stalls external momentum; clear labels, SLA expectations, and small "good first contribution" tasks make onboarding practical.

#### 4. Abuse, Prompt Injection, Sybil Identities, and Malicious Submissions

- Prompt injection in intake and review: malicious text hidden inside PR descriptions, code comments, docstrings, or test data can attempt to hijack LLM-assisted triage, summarization, or code review bots (e.g., instructing an assistant to approve a change, exfiltrate context, or downplay a vulnerability).
- Sybil and sockpuppet contributions: multiple accounts coordinating to push subtle biases, fake consensus on a methodology, or spammy AI-generated submissions to game review attention.
- Subtle malicious submissions: poisoned heuristics, flawed financial risk assumptions, backdoored parsers/rules, or plausible-sounding but fabricated intelligence claims designed to degrade detection quality.

#### 5. Collaboration Across Different AI Providers

- Vendor and model lock-in: requiring a specific proprietary LLM, vendor-specific prompt syntax, or proprietary agent format excludes contributors using other frontier, open-weights, or local models.
- Reproducibility across models: different models vary in reasoning style, refusal behavior, and formatting. Relying on a single model's output as ground truth creates blind spots and brittle automation.
- Portable artifacts: model-agnostic schemas (e.g., structured JSON/YAML, deterministic tests, clear rubrics, and provider-neutral prompts) let contributors work with their preferred AI tools while keeping evaluation consistent.

#### 6. What Is Commonly Missing, Unnecessary, or Overengineered

- Often missing: explicit synthetic-data rules, prompt-injection defenses for automated/LLM reviewers, clear separation between research ideas and executable/rule changes, and a safe private escalation path for sensitive findings.
- Often unnecessary: heavy identity verification or complex governance committees for low-risk documentation, schemas, or synthetic test cases.
- Often overengineered: multi-stage custom bot pipelines, elaborate reputation scoring systems, or rigid workflow gates on day one before real contributor volume exists.

### Five Most Important Weaknesses to Check in PR #2

1. Unverified public/private boundary: ambiguity about whether sensitive FI context, internal references, or non-public data can enter public PRs, comments, or automated checks.
2. LLM/automation exposure to prompt injection: running AI assistants or agents over untrusted contributor text/diffs without treating those inputs as adversarial data.
3. Lack of anti-Sybil and quality gating: no clear way to distinguish coordinated low-signal/AI-slop submissions or subtle manipulation from independent, verifiable contributions.
4. Over-coupling to one AI ecosystem: tying contributor workflows or review checks to a single AI provider, model family, or closed prompt format.
5. Misaligned friction: either burying contributors in bureaucracy or accepting broad, unvetted submissions that overwhelm human reviewers.

### Specific Recommended Changes

- Enforce a synthetic-only public rule: require all public PRs, examples, and fixtures to use clearly marked synthetic or anonymized data, and route sensitive/real-world intelligence through a separate, restricted channel rather than public GitHub PRs.
- Isolate untrusted inputs from privileged workflows: run PR checks with least-privilege permissions, avoid passing secrets to fork PRs, and wrap untrusted PR text/code in strict data delimiters when passed to LLM reviewers—never letting model output trigger privileged actions automatically.
- Add a lightweight contribution tiering model: separate low-risk contributions (docs, schemas, synthetic test cases) from higher-impact changes (detection logic, scoring rules, threat models), applying stricter human review only where impact warrants it.
- Standardize on provider-neutral artifacts: define contribution formats using open schemas, deterministic unit/validation tests, and model-agnostic evaluation criteria so contributors using Anthropic, OpenAI, Google, local, or open-weight models can participate equally.
- Include a structured intake checklist in the PR template: ask contributors explicitly for scope, synthetic-data confirmation, potential false-positive/abuse risks, and AI-assistance disclosure (without banning AI help).

### Design Trade-Offs and Potential Disagreements

- Strict gatekeeping vs. open experimentation: tighter security and anti-Sybil rules improve safety, but over-locking the door early can kill organic research contributions. Start with lightweight guardrails on high-risk paths and tighten based on real abuse.
- Automating triage with LLMs: using AI to summarize or pre-screen PRs saves time, but an LLM can be tricked by prompt injection or miss subtle financial logic flaws. Keep final approval strictly human.
- Requiring disclosure of AI-generated contributions: asking whether AI tools were used can help reviewers check for hallucinated citations or generic filler, but blanket bans or punitive rules are hard to enforce and penalize legitimate productivity. Focus on verifiability and accuracy, not whether an AI assisted.

### Limits of this review

The reviewer stated it could not access or inspect the PR page or exact diff. It therefore provided an architectural rubric rather than a verified assessment of which controls are present or absent in PR #2. The reviewer invited the maintainer to provide the PR description, diff, or process specification for a direct review.
