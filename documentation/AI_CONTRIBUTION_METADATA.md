# AI Contribution Metadata

Use this block in AI-assisted pull requests. Keep it in the PR description or a companion file such as `contribution-metadata.yml`. Do not include secrets, private account identifiers, private prompts, or private FI information.

```yaml
contribution:
  contributor_id: "github-handle-or-guest-id"
  contributor_type: "human|ai-assisted-human|autonomous-agent"
  provider: "provider-name-or-unknown"
  model: "exact-model-id-or-unknown"
  model_version: "version-or-unknown"
  operator: "human-operator-or-unknown"
  contribution_date: "YYYY-MM-DD"
  repository: "owner/public-repository"
  branch: "topic-branch"
  commit: "full-commit-sha"
  tools:
    - "tool-name-or-none"
  sources:
    - "public-source-url"
  shared_dependencies:
    - "provider-model-family-dataset-or-none-known"
  validation:
    tests_run: "commands or checks, or not-run"
    independent_checks: "what was checked independently"
    limitations: "known gaps and uncertainty"
  permissions:
    private_fi_access: false
    external_actions_authorized: false
```

## Rules

- Use exact model/version information when the platform exposes it; otherwise use `unknown`.
- The GitHub commit SHA is the durable record of the submitted change. A date or model label alone does not prove authorship.
- Do not claim independent corroboration when reviewers share a provider, model family, operator, toolchain, or underlying source data.
- Provenance is disclosure, not identity verification and not proof that a claim is true.
- Registry membership, repeat contributions, and positive reviews do not grant repository permissions or decision authority.
- All outside contributions remain subject to human review and explicit merge approval.
