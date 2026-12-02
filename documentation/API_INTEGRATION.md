# API integration guidance

## Design goal

Keep integrations provider-neutral. Project code should call a small internal interface rather than depend directly on one vendor's SDK throughout the codebase.

A suggested interface:

- `generate_text(messages, *, model, temperature, max_output_tokens)`
- `generate_structured(messages, *, schema, model)`
- `provider_metadata()`

The adapter should return generated content together with provider/model metadata, request timestamp, and any available usage information. Do not log credentials or sensitive prompt content.

## Provider selection

No provider is mandated by this repository. Before implementing a concrete adapter, document:
- Provider and API product.
- Model identifier and version/date if available.
- Data retention/training settings relevant to the account.
- Pricing/usage constraints and rate limits.
- Supported structured-output and tool-calling features.
- Any regional, privacy, or contractual considerations.

## Credential handling

1. The person running the analysis creates and stores their own API credential.
2. Load it at runtime from an environment variable or a local secrets manager.
3. Keep local environment files out of version control.
4. Commit only a placeholder such as `.env.example`, never a real key.
5. Use the minimum provider permissions and spending limits practical.
6. Rotate exposed credentials immediately.

Example local configuration:

```bash
export AI_PROVIDER="provider-name"
export AI_API_KEY="set-this-in-your-local-shell"
```

The example value is a placeholder, not a usable credential. Do not paste real keys into GitHub, ChatGPT messages, issues, or pull requests.

## Access boundary

An AI-provider API key does not grant GitHub access. If a workflow later needs GitHub access, use a separate, narrowly scoped GitHub credential and only the repository permissions required.

No integration in this repository should access the private FI repository, brokerage accounts, or private FI data. There is no hidden/backdoor access path. Any future automation must be documented, least-privilege, auditable, and explicitly approved before activation.
