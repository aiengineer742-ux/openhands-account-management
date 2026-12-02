# Account operations

## 1. Organizations

- Every user gets a private **personal workspace** (a one-person org) on first sign-in.
- A **team org** is created deliberately; a user can belong to many.
- One **current org** decides where new conversations, secrets, API keys, and automations belong.
- Enterprise adds an instance-level **super admin** and an optional **default org**.

Switching org changes the effective scope of API calls. A key can be org-bound, unbound (resolved from `X-Org-Id` or the user's current org), or default to the request's effective org.

## 2. Roles

| Role | Can do |
|---|---|
| Member | create conversations, manage private settings (MCP, secrets, keys, Git, Slack) |
| Admin | invite users, change roles, add credits, modify org LLM settings, view org conversations/usage |
| Owner | everything Admin can, plus delete the org and claim Git organizations |
| Super admin (Enterprise) | create orgs, provision users, grant super admin, set quotas |

Private settings are per member and are not visible to other members, including Admins and Owners.

## 3. Credits and billing

- Credits are pooled at the org level; Members spend the org pool.
- `GET /api/billing/credits` returns `credits` as a decimal string.
- `GET /api/billing/subscription-access`, `GET /api/billing/has-payment-method`.
- `POST /api/billing/create-checkout-session`, `POST /api/billing/create-customer-setup-session`.
- An OpenHands LLM key requires at least $10 of Cloud credits and draws on them.
- Enterprise budgets (managed gateway) support an org monthly cap, a default per-user limit, per-user overrides/exemptions, reset on the 1st or 15th at 00:00 UTC, and 80/90/100% alerts.

## 4. Secrets

- Personal: `/api/v1/secrets` (`POST` upsert, `GET /search`, `GET/PATCH/DELETE /{id}`, `GET /git-providers`, `GET /oauth-tokens`).
- Org: `/api/organizations/{org_id}/secrets` (create Admin/Owner only; `PATCH/DELETE /{name}`, `GET /{name}/value`, `PUT /{name}/version`).
- Listing returns `name`, `description`, `scope` (`personal|organization`), `system_managed`; never values.
- Values are encrypted at rest and cannot be read back, even by the creator.
- Replacement uses optimistic concurrency: `value`, `expected_version`, `request_id`.
- Secrets become environment variables in the sandbox. Conversation-level secrets merge with stored and Git-provider secrets; API-provided values win and silently override same-name secrets.
- `${VAR}` placeholders in MCP env/headers/URL and plugin `.mcp.json` expand from secrets. Plugin expansion only works for secrets passed at conversation start, not the later `/secrets` endpoint.

## 5. API keys

- Created at Settings > API Keys; shown once.
- Fields: `id`, `name`, `created_at`, `last_used_at`, `not_before`, `expires_at`, `org_id`.
- Format in docs: `sk-oh-...`.
- Header: `X-Access-Token` in the live OpenAPI, `Authorization: Bearer` in guides. Confirm against your deployment.
- Sandbox calls use `X-Session-API-Key`, not the Cloud key.
- `GET /api/keys/current` returns the current key metadata; `POST /api/keys/llm/managed/refresh` refreshes a managed LLM key.

## 6. Integrations

| Provider | Mechanism | Notes |
|---|---|---|
| GitHub | GitHub App installation | short-lived tokens (8 h), scoped permissions |
| GitLab | OAuth | webhooks auto-installed; group webhooks need Premium/Ultimate |
| Bitbucket | OAuth / app password | IP allowlist for restricted instances |
| Azure DevOps | OAuth / PAT | |
| Jira Cloud | OAuth | live flags may differ from docs |
| Slack | OAuth | |

A custom `GITLAB_TOKEN` secret overrides the agent's GitLab token; the app keeps the higher-scope token.

## 7. Agent and LLM profiles

- Agent Profile fields: `id`, `name`, `revision`, `llm_profile_ref`, `mcp_server_refs`, `secret_refs`, `integration_refs`, optional `sandbox`, `agent`, `tools`, `persona`, `system_message_suffix`, `disabled_skills`, `public_skills`, condenser, verification, model-router fields, `tool_concurrency_limit`.
- The profile stores no LLM credential; credentials live on the referenced LLM profile.
- Profiles can be personal or org-shared (`scope: personal|org`). An org profile can be the org default (Admin).
- A conversation records `launched_agent_profile` and enforces the captured secret/integration allowlists on resume.
- `null` refs mean unrestricted; `[]` means none.

## 8. Service accounts (feature-gated)

Service accounts have `id`, `org_id`, `name`, `is_disabled`, `role`, `monthly_limit`, `budget_limit_disabled`, and their own personal secrets. Use them for automations that should not depend on a person's account.

## 9. Troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| 401 on Cloud API | wrong header or expired key | try `X-Access-Token` vs `Bearer`; check `expires_at` |
| 401 on sandbox API | using Cloud key instead of session key | `X-Session-API-Key` from sandbox create |
| Secret missing in sandbox | wrong scope or name | `GET /api/v1/secrets`, check org vs personal |
| Secret value changed unexpectedly | conversation-level override | inspect the start request `secrets` |
| Profile change ignored | live conversation kept its snapshot | start a new conversation or `switch_profile` |
| MCP server absent | filtered by `mcp_server_refs` or failed to start | `POST /api/mcp/test`; check refs |
| Org feature missing | deployment flag off | `/server_info` capabilities and live flags |
| Work URL 502 | nothing listening or bound to loopback | bind `0.0.0.0`; check process |
| VS Code 401 | missing/expired `tkn` | fetch a fresh `/vscode/url` |

## 10. Safety rules

- Never commit a token, key, or secret value to a repository.
- Prefer org secrets for shared credentials; personal secrets for one person.
- Use the narrowest role that works.
- Treat work URLs and VS Code URLs as credentials.
- Rotate a key after it has been pasted into a shared channel.
