# Independent AI Review: DeepSeek

- Repository: `ceriu5/fi-research-lab`
- Review target: pull request #2, external-contributor intake
- Reviewer: DeepSeek (model/version not supplied with the review)
- Review date: 2026-12-10
- Submission type: user-provided review, preserved as received
- Status: advisory; not an FI governance decision

## Original review

## Independent Review: FI External-Contributor Intake Process (PR #2)

### Overall Assessment

The proposal is a **reasonable first draft** for a low-friction public research lab, but it is **not adequate** for a security-sensitive financial-intelligence context. Its central flaw is that it relies almost entirely on **contributor goodwill and self-attestation**. The PR templates and guidance documents ask contributors to behave securely, but introduce no technical controls to *verify* or *enforce* those behaviours. In practice, the “privacy-aware” label is aspirational rather than operational.

The proposal does correctly state that contributions are untrusted until reviewed and that no automatic synchronization to a private repo exists. Those are sound principles. However, the public/private boundary is purely policy-based, and the process provides no defence against prompt injection, sybil identities, malicious code, or accidental secret leakage. For a lab handling financial intelligence, that gap is material.

### Five Most Important Weaknesses

**1. Security and privacy are entirely self-attested.**  
The PR template asks contributors to tick boxes confirming they have checked for secrets, personal data, and private FI material, but nothing enforces those claims. A malicious or careless contributor can simply tick every box. There is no automated secret scanning, no commit-history inspection, no dependency review, and no static analysis. The proposal therefore inherits the classic weakness of checklist security: it only works on people who already intend to comply. Best-practice guidance for public/private repository separation explicitly recommends push protection, secret scanning, and gitleaks/trufflehog in CI—none of which are present here.

**2. Free-text intake is wide open to prompt injection and hidden Unicode.**  
The issue form and PR template contain multiple free-text areas (research question, hypothesis, sources, method, disclosure, review requests). There is no sanitisation, no hidden-Unicode detection, and no mechanism to flag text aimed at manipulating maintainers or AI agents. Hidden Unicode and social-pressure variants apply to any issue or PR text, and multiple accounts can deliberately inflate the untrusted text a later agent run will consume. The current process would pass such content straight to human reviewers or downstream tooling without warning.

**3. No defence against sybil identities or AI-generated noise.**  
The proposal has no contributor verification, no rate limiting, and no reputation model. Anyone can create multiple GitHub accounts, file multiple research proposals, and create the appearance of independent interest or corroboration. The AI-disclosure section asks contributors not to claim independent corroboration when they share a provider or model family, but this is unenforceable. In the AI era, “AI slop” and unvetted synthetic noise are a recognised contribution crisis; the recommended defence is automated triage and aggressive filtering before human review, which this proposal lacks entirely.

**4. The public/private separation has no technical teeth.**  
`CONTRIBUTING.md` tells contributors never to include links, credentials, identifiers, or breadcrumbs that reveal private FI resources, but there is no automated check that prevents them from doing so. `SECURITY.md` correctly warns that removing a secret from the latest commit does not remove it from Git history, forks, or caches, yet the process does nothing to stop a secret entering history in the first place. The separation is therefore a documentation boundary, not a security boundary. A single careless PR could leak a credential or private identifier into a public, permanently archived repository.

**5. “Multi-provider collaboration” is declared but not operationalised.**  
The process asks contributors to disclose AI provider, model, and version in free text, which is better than nothing. But there is no structured provenance schema, no canonical cross-vendor agent file (e.g. `AGENTS.md`), and no mechanism for heterogeneous review. Multi-provider collaboration works best when provenance is machine-readable and when each vendor’s agent runs in its own harness with file/git-based coordination. The current free-text disclosure is unverifiable, inconsistent across providers, and impossible to audit at scale.

### Specific Recommended Changes

1. **Add automated security gates before human review.**
   - Enable GitHub secret scanning and push protection.
   - Run gitleaks or trufflehog on every PR, including commit history.
   - Add dependency review and a deterministic diff scan for sensitive paths, workflow-file changes, and postinstall hooks.
   - Block merges when these checks fail, with a documented maintainer override path.
2. **Sanitise and flag free-text intake.**
   - Add a lightweight pre-processing step that detects hidden Unicode and known prompt-injection patterns in issue and PR bodies, and flags them for maintainer attention.
   - Keep intake open, but gate any automated dispatch (labels, slash commands, agent runs) behind maintainer approval.
3. **Introduce a minimal trust ladder and rate limiting.**
   - Do not treat every contribution as equally untrusted forever. Define a path for first-time contributors, repeat contributors, and trusted contributors, with different review requirements at each tier.
   - Rate-limit issue and PR creation by new or unverified accounts, and require maintainer approval before a new contributor can trigger CI or automated workflows.
4. **Replace unenforceable checklist items with enforceable controls.**
   - The current privacy checklist is long but unverified. Remove items that cannot be checked, or pair each item with an automated control. For example, “I checked the full diff for secrets” should be replaced by “CI secret scan passed,” not a checkbox.
   - Simplify the AI-disclosure fields to what can be mechanically recorded (provider, model identifier, timestamp, commit hash) rather than free-text prose.
5. **Adopt a structured, cross-provider provenance schema.**
   - Define a minimal machine-readable disclosure format (e.g. a YAML/JSON block in the PR description) for AI involvement, and generate thin vendor-specific files from a canonical `AGENTS.md` if agent collaboration is intended.
   - This makes multi-provider contributions auditable and comparable, rather than relying on inconsistent free-text answers.
6. **Document and automate incident response for accidental leakage.**
   - `SECURITY.md` should specify what happens when a secret is committed: automatic revocation workflow, history-purge procedure, and notification path.

### Disagreements with the Design

- **I disagree that this process is meaningfully “privacy-aware.”** Awareness without enforcement is not a security control. The proposal repeatedly uses the language of privacy and security while relying on contributor self-reporting. That framing may create a false sense of assurance for maintainers and downstream users.
- **I disagree that treating all external contributions as equally untrusted is scalable.** The PR states that “all contributions are untrusted submissions until reviewed”. That is correct as a starting principle, but without a trust ladder it will produce reviewer burnout and inconsistent review depth. A tiered model is necessary for sustainability.
- **I disagree with the implicit assumption that policy documents can substitute for technical controls in a financial-intelligence context.** The PR explicitly says it “does not change repository permissions or enable external integrations”. That is presented as a safety feature, but in practice it means the process cannot enforce any of its own boundaries. A public repo handling FI-adjacent research needs automated leakage prevention at the repository door, not just a `CONTRIBUTING.md` paragraph.
- **I disagree that free-text AI disclosure is sufficient for cross-provider collaboration.** Asking contributors to write “provider/model/version” in prose may produce useful context for human readers, but it is not a collaboration mechanism. If the goal is genuinely to support work across different AI providers, provenance must be structured, auditable, and mechanically comparable.

### Bottom Line

The proposal is a **useful documentation layer**, but it should not be described as a security or privacy control until automated enforcement is added. The highest-priority fixes are secret scanning with push protection, diff-level automated checks, prompt-injection/hidden-Unicode detection, and a minimal trust ladder. Without those, the public/private separation remains a statement of intent rather than a boundary.
