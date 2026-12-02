# Architecture

## 1. Layers

```text
Browser (Agent Canvas / Cloud UI)
        |
        v
Control plane (Cloud app / Enterprise server / local Agent Server)
  - conversations, sandboxes, sandbox specs
  - agent profiles, LLM profiles, secrets, MCP config
  - automations, billing, orgs, RBAC
        |
        v
Sandbox (one container or pod per sandbox)
  - Agent Server on :60000 (HTTP + WebSocket)
  - terminal (tmux), file editor, browser (Chromium), code-server
  - /workspace and /var/openhands volumes
        |
        v
Conversation (history + agent snapshot)
  - base_state.json, events/, observations/
```

A **conversation** is history plus an agent snapshot. A **sandbox** is the machine. A **workspace** is the files. Multiple conversations can share one sandbox, so they share filesystem, credentials, compute, and failure domain.

## 2. Message path

1. Client sends a message (REST or WebSocket).
2. Agent Server loads or rehydrates the conversation from disk.
3. Agent builds the LLM request: static system prompt + dynamic context + event history.
4. LLM returns tool calls.
5. Tools execute in the sandbox (terminal, file editor, browser, MCP, task).
6. Observations become events and stream back to the client.
7. State is written to `base_state.json` and per-event files.

## 3. Deployment models

| Model | Control plane | Execution | Persistence |
|---|---|---|---|
| OpenHands Cloud | app server + Runtime API | one K8s pod per sandbox | Postgres/object store + PVC |
| Enterprise Docker Compose | `app` + `worker` + `automation-server` + `canvas-server` | `oh-agent-server-<id>` containers | Postgres + `app-filestore` volume |
| Enterprise Kubernetes / Replicated | enterprise server + Keycloak + LiteLLM + Runtime API | sandbox pods | Postgres + Redis + object store + PVC |
| Agent Canvas (local) | launcher: UI + Agent Server + Automation Server | host process or Docker | `~/.openhands` + `~/workspace` |
| Agent Server standalone | the server itself | local process | conversation dirs + secrets key |
| SDK-managed | Python client | Docker/API/cloud workspace | client-owned |

## 4. API surfaces

### Sandbox control (Cloud / Enterprise V1)

```text
POST   /api/v1/sandboxes
GET    /api/v1/sandboxes/search
GET    /api/v1/sandboxes?id=<id>          # batch lookup; no single GET
POST   /api/v1/sandboxes/{id}/pause
POST   /api/v1/sandboxes/{id}/resume
DELETE /api/v1/sandboxes/{id}
GET    /api/v1/sandbox-specs/search
```

A sandbox create returns `status`, `session_api_key`, `exposed_urls`. The last two are null until `RUNNING`.

### Conversation control (Cloud V1)

```text
POST /api/v1/app-conversations
GET  /api/v1/app-conversations/search
GET  /api/v1/app-conversations/{id}
POST /api/v1/app-conversations/{id}/send-message
POST /api/v1/app-conversations/{id}/switch_profile
GET  /api/v1/conversation/{id}/events
GET  /api/v1/conversation/{id}/events/search
```

Start is asynchronous and returns a start task:
`WORKING -> WAITING_FOR_SANDBOX -> PREPARING_REPOSITORY -> RUNNING_SETUP_SCRIPT -> SETTING_UP_GIT_HOOKS -> SETTING_UP_SKILLS -> STARTING_CONVERSATION -> READY` (or `ERROR`).

### Agent Server (inside every sandbox)

```text
GET  /server_info
GET  /api/conversations/{id}/runtime
POST /api/conversations/{id}/runtime/reprovision
POST /api/conversations/{id}/pause
POST /api/conversations/{id}/interrupt
POST /api/conversations/{id}/switch_profile
POST /api/conversations/{id}/mcp
POST /api/conversations/{id}/load_plugin
GET  /api/conversations/{id}/vscode/status
GET  /api/conversations/{id}/vscode/url
GET  /api/conversations/{id}/workspace/
GET  /api/conversations/{id}/git/diff
POST /api/bash/start_bash_command
POST /api/settings
GET  /api/agent-profiles
POST /api/skills/install
POST /api/plugins/install
POST /api/hooks
```

Auth: `X-Session-API-Key`. Settings expose `X-Expose-Secrets: encrypted|plaintext`; all authenticated clients are equally trusted.

## 5. Key numbers

| Item | Value |
|---|---|
| Agent Server port | 60000 |
| VS Code port | 60001 (local override) |
| Work ports | 12000, 12001 |
| Idle pause | 1200 s |
| Max session | 43200 s (12 h) |
| Delete after | 864000 s (10 days) |
| Conversation memory TTL | 1200 s |
| Foreground terminal cap | 1080 s |
| Sandbox startup wait | 120 s |
| Max conversations per sandbox | 20 |
| Max sandboxes per user | 10 |
| Concurrent runs per server | 10 |
| Browser action timeout | 300 s |
| Browser session timeout | 30 min |
| Terminal size | 256x200, 10k history |
| Max iterations (default) | 500 |
| Condenser | llm_summarizing, max_size 240, keep_first 2 |

## 6. Version fingerprint (observed)

- Agent Server 1.65.0, SDK/tools/workspace 1.65.0.
- Cloud app 1.101.1, SDK 1.65.0.
- Python 3.13.18 bundled in the PyInstaller server; system Python 3.13.15.
- Debian 13 trixie, kernel 6.8 (GKE), uid 10001.

## 7. Identity and config layers

| Layer | Field | Effect |
|---|---|---|
| Agent kind | `agent_kind` / `agent.kind` | `openhands` vs ACP; ACP has no persona |
| Agent Profile | `llm_profile_ref`, `tools`, `mcp_server_refs`, `secret_refs`, `integration_refs`, `persona`, `system_message_suffix`, `disabled_skills`, `public_skills`, condenser, verification | reusable named config; no credentials stored |
| LLM Profile | provider, model, base URL, key ref | credentials live here |
| `agent_settings` | full agent config | deep-merged by settings API |
| Conversation | `launched_agent_profile` snapshot | provenance; secret/integration allowlists enforced on resume |

Profile save is server-managed: overwrite keeps the id and bumps `revision`; create mints a new id. A conversation captures the launched profile at start.

## 8. Static vs dynamic prompt

- Static `system_prompt` (identity, role, security, tool guidance, model rules) is cached by the provider.
- Dynamic `dynamic_context` (repo context, memory index, skills catalog, suffix, secrets, datetime) is not cached.
- Dynamic order: `REPO_CONTEXT -> MEMORY_CONTEXT -> PROJECT_CONTEXT -> SKILLS -> system_message_suffix -> CUSTOM_SECRETS -> CURRENT_DATETIME`.

In 1.65.0, `system_prompt.j2` and `security_policy.j2` are sentinel filenames that select built-in presets, not files on disk.

## 9. Client

Agent Canvas is React 19 + React Router 8 + Vite 8 + Tailwind 4 + TanStack Query 5 + Zustand 5, with Monaco and xterm. It stores only backend connection info. In Cloud mode, history comes from the Cloud API and live runtime calls go directly to the sandbox host with `X-Session-API-Key`. Live stream: `ws(s)://<runtime-host>/sockets/session/{conversationId}`.
