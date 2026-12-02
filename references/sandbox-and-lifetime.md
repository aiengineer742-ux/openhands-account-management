# Sandbox, terminal, resources, browser, publish, VS Code, lifetime

## 1. Sandbox fingerprint (observed)

| Property | Value |
|---|---|
| Agent Server | 1.65.0 (PyInstaller one-file, ~186 MB) |
| Bundled Python | 3.13.18 |
| OS | Debian 13 trixie |
| Kernel | 6.8 x86_64 (GKE host) |
| User | `openhands`, uid/gid 10001, passwordless sudo |
| Home | `/home/openhands` |
| Workspace | `/workspace` |
| Persistence | `/var/openhands` |
| CPU (dev pod) | 4 vCPU |
| Memory (dev pod) | 15 GiB |
| Disk | 72 G overlay; 25 G volume for `/workspace` and `/var/openhands` |

Planning unit for Enterprise sizing: 0.5 vCPU / 4 GiB / 10 GiB per sandbox. The dev pod is larger.

## 2. Terminal

- Persistent tmux session per conversation, 256x200, 10k scrollback.
- Commands are wrapped with PS1 JSON metadata markers so the tool can split output, exit code, and cwd.
- 30 s with no output triggers a soft prompt; long commands should run in the background.
- Output is capped at 30k chars per call.
- Foreground timeout is capped at 1080 s (90% of the 1200 s idle timeout). Longer work must be backgrounded.
- `BashCommand` fields: `command`, `cwd`, `timeout` (default 300).
- Separate REST bash endpoints exist (`/api/bash/start_bash_command`, `/api/bash/execute_bash_command`) but the agent normally uses the terminal tool.

## 3. Linux image and packages

The image provides the terminal, tmux, git, Python, Node, Chromium, and code-server. To change it:

1. Build a custom image from `ghcr.io/openhands/agent-server:<tag>-python`.
2. Push it to a registry the deployment can reach.
3. Point the sandbox spec or `AGENT_SERVER_IMAGE_REPOSITORY`/`TAG` at it.
4. Create new sandboxes.

Installing packages inside a running sandbox affects only that sandbox and is lost on recreation. Put durable setup in `.openhands/setup.sh` or the image.

## 4. Resources

- Cloud/Enterprise: sandbox spec or deployment values (CPU, memory, disk).
- Docker Compose: container limits.
- Kubernetes: pod requests/limits, PVC size.
- Agent Server concurrency: `max_concurrent_runs` (default 10); extra runs get 429.

Changing resources requires a new sandbox or a deployment change; there is no in-place resize API.

## 5. Browser

- Chromium + browser-use inside the sandbox, headless.
- `browser_tool_set` tools: navigate, get_state, click, type, get_content, scroll, go_back, tabs, storage, recording.
- Action timeout 300 s; init 30 s; session 30 min; 3 consecutive timeouts reset the session.
- `browser_get_content` truncates at 30,000 chars; resume with `start_from_char`.
- No default domain allowlist; `openWorldHint=True`. Treat as unrestricted egress.
- Screenshots under `conversations/<id>/observations/`; recordings under `.agent_tmp/browser_observations/`.
- `container_browser` defaults true; `-minimal` images omit the browser.
- If browser setup fails, the tool set is empty and the conversation continues without it.

## 6. Publish a site

There is no publish API. Publishing is a listening port.

| Port | URL |
|---|---|
| 12000 | `https://work-1-<runtime-id>.prod-runtime.all-hands.dev/` |
| 12001 | `https://work-2-<runtime-id>.prod-runtime.all-hands.dev/` |

Rules:

- Bind `0.0.0.0`, not `127.0.0.1`.
- Add the work host to the framework's allowed hosts (Vite `server.allowedHosts`, Django `ALLOWED_HOSTS`, Rails `config.hosts`).
- The ingress has no auth; add app-level auth for sensitive content.
- The ingress returns 502 when nothing listens and 404 for a work port that does not exist.
- The URL lives and dies with the sandbox.
- Static artifacts can also be served from `GET /api/conversations/{id}/workspace/` (session key or workspace cookie; serves `index.html`; rejects traversal). This is not a general dev-server proxy.

## 7. VS Code

- code-server 4.145.0 with Code 1.145.0.
- `GET /api/conversations/{id}/vscode/status` -> `{"running":true,"enabled":true}`.
- `GET /api/conversations/{id}/vscode/url` -> `?tkn=<session key>&folder=...`.
- Public host: `https://vscode-<runtime-id>.prod-runtime.all-hands.dev/`.
- code-server listens on a Unix socket; a Node proxy binds 60001, sets an HttpOnly cookie, and strips credentials upstream.
- The `tkn` is the session API key. Treat the URL as a credential.

## 8. Lifetime

| Knob | Default | Effect |
|---|---|---|
| Idle time | 1200 s | pause sandbox; activity resets the timer |
| Max session | 43200 s (12 h) | force-pause even if active; resume starts a new window |
| Delete after | 864000 s (10 days) | delete conversation + storage (3 days on some Replicated installs) |
| Conversation memory TTL | 1200 s | evict from memory; rehydrate from disk on access |
| Foreground terminal | 1080 s | 0.9 x idle timeout |
| Sandbox startup | 120 s | provisioning wait |
| Max conversations per sandbox | 20 | placement cap |
| Max sandboxes per user | 10 | capacity cap |
| Concurrent runs | 10 | per Agent Server; 429 when full |

## 9. Pause, stop, delete, resume

- **Pause**: stops the sandbox process/container; keeps conversation history, agent config, secrets, and the workspace volume. Loses processes, tmux sessions, and browser memory.
- **Resume**: automatic on next access; state is rehydrated from `base_state.json` + `events/`.
- **Delete**: removes conversation and storage. Not reversible.
- **Reprovision**: `POST /api/conversations/{id}/runtime/reprovision` re-attaches the runtime; in local mode it is a no-op.
- `runtime_status`: `available|starting|missing|ownership_lost|error`; `can_resume` says whether resume is possible.

## 10. Persistence matrix

| Artifact | Survives pause | Survives delete |
|---|---|---|
| Conversation transcript/events | yes | yes in Cloud/Enterprise (Postgres/object store); no for a bare local server |
| Workspace files | yes (PVC) | no |
| Running processes / tmux | no | no |
| Browser memory | no | no |
| Secrets | yes, encrypted at rest | no if the key is lost |
| Uncommitted git changes | yes while the volume exists | no |

## 11. Reconnect checklist

1. `GET /api/conversations/{id}/runtime` — check `runtime_status` and `can_resume`.
2. If `available`, send the next message; resume is automatic.
3. If `missing`, the sandbox is gone; start a new conversation and re-clone the repo.
4. If `ownership_lost`, the sandbox belongs to another worker; do not fight it.
5. After resume, verify the workspace still has the expected files and branch.
