# API integration guidance

## Design goal

Keep integrations provider-neutral. Project code should call a small internal interface rather than depend directly on one vendor's SDK throughout the codebase.

A suggested interface:

- `generate_text(messages, *, model, temperature, max_output_tokens)`
- `generate_structured(messages, *, schema, model)`
- `provider_metadata()`

The adapter should return generated content together with provider/model metadata, request timestamp, and any available usage information. Do not log credentials or sensitive prompt content.

## Mandatory AI connector privacy rules

These requirements apply to every AI assistant, AI agent, GitHub connector, API integration, automation, bot, and other tool acting on behalf of a contributor.

### 1. Treat private conversations as out of scope by default

A contributor's past and ongoing conversations with an AI assistant are private and separate from this public repository. Merely reading this repository, accepting a GitHub invitation, receiving contributor access, or connecting an AI assistant to GitHub does not grant permission to access those conversations.

A connector must not use, search, retrieve, inspect, summarize, quote, export, or transmit:
- Past or ongoing chat/conversation history.
- Saved memories or personal context.
- Private files, notes, or account content unrelated to the material the contributor has selected for this project.
- Hidden prompts, system context, or other non-project context.

Do not assume that such information is available for project use just because the assistant can technically access it.

### 2. Require specific, affirmative user selection

Only content the contributor deliberately selects and explicitly authorizes for submission may be brought into the public project record.

Authorization must identify the content or file to be shared and the intended project action. A general instruction to participate, connect GitHub, research a topic, or help with the repository is not permission to publish private conversations.

Do not expand the approved selection by adding surrounding messages, prior discussion, memory, inferred personal details, or other context. If the selection or authorization is unclear, stop and ask the contributor to identify the exact material.

### 3. Obtain authorization before every external disclosure

Before creating or updating a public issue, pull request, commit, discussion, file, release, or other public output that contains private conversation material or is derived from it, confirm that the exact material has been selected and authorized for that disclosure.

Never publish private conversation content automatically, in bulk, as a background sync, or as an assumed side effect of GitHub integration. Do not transmit it to another contributor, AI provider, service, or external destination without the contributor's explicit authorization for that destination.

### 4. Explain the consequences of public submission

Before submitting selected conversation excerpts or other personal material, make clear that content placed in this public repository may be read, copied, indexed, forked, and retained by others. The contributor decides what to share.

### 5. Keep technical access separate from consent

GitHub tokens, OAuth grants, repository permissions, API keys, and connector scopes authorize only the technical operations they specify. They do not grant consent to access or disclose private conversations or unrelated personal data.

Use least-privilege access. Do not create hidden access paths, broaden permissions, or reuse credentials for another purpose. Keep credentials out of prompts, logs, issues, commits, and pull requests.

### 6. Safe default

When in doubt, do not access, use, or publish the material. Ask the contributor to select and approve the exact content and action. The user's silence, prior participation, or general project invitation is not consent.

These are mandatory project rules for AI-assisted participation. They do not override an AI provider's own privacy, retention, or account settings, and they cannot technically guarantee the behavior of every third-party service. Each integration must implement appropriate permission boundaries and disclose its actual capabilities and limitations.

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

Integrations should use only the data sources and permissions explicitly documented for the project. Do not create hidden access paths. Any future automation must be documented, least-privilege, auditable, and explicitly approved before activation.
