# Change surfaces: where each setting lives and how it is applied

For each category: the source of truth, the write path, and when it takes effect.

## 1. Workspace files (code and text)

**Lives in:** `/workspace/<repo>` inside the sandbox (or the configured working dir).

**Applied by:** `file_editor` or shell tools.

```text
file_editor view        path=/abs/file [view_range=[start,end]]
file_editor create      path=/abs/new_file file_text=...
file_editor str_replace path=/abs/file old_str=<unique anchor> new_str=...
file_editor insert      path=/abs/file insert_line=<n> new_str=...
file_editor undo_edit   path=/abs/file
```

Rules that make the edit safe:

- `str_replace` needs exactly one occurrence, including overlapping matches. Multiple matches are refused.
- `old_str` is stripped only on a retry when no verbatim match exists; `new_str` is never stripped.
- `create` refuses an existing path; paths must be absolute.
- Writes are atomic (temp file + `Path.replace`), preserve permission bits, and keep the file's CRLF style.
- The last 5 versions per file are kept for `undo_edit`.

Shell equivalents:

```bash
git apply --check change.diff && git apply change.diff
patch -p1 --dry-run < change.diff && patch -p1 < change.diff
sed -i 's/old/new/g' path
cat > path <<'EOF'
...
EOF
```

**Takes effect:** immediately; running processes may need a restart or reload.

## 2. Persona, SOUL, and prompt text

**Lives in:**

- `$OH_PERSISTENCE_DIR/SOUL.md` (usually `~/.openhands/SOUL.md`) — default identity.
- Agent Profile `persona` — replaces the built-in identity and work-habit sections.
- `agent_context.system_message_suffix` — appended to the dynamic system block.
- `agent_context.user_message_suffix` — appended to each user message.
- `system_prompt` — inline full prompt (wins over persona).
- `system_prompt_filename` — custom Jinja template; any name other than the built-in sentinels takes the escape hatch.
- `security_policy_filename` — `security_policy.j2` selects the built-in policy; any other name is plain text inserted verbatim; empty disables it.

**Applied by:** a file write for `SOUL.md`, or a profile/settings write.

```bash
# SOUL
cat > "$OH_PERSISTENCE_DIR/SOUL.md" <<'EOF'
You are ...
EOF
```

```json
POST /api/settings
{
  "agent_settings_diff": {
    "agent_context": {
      "system_message_suffix": "Always answer in metric units."
    }
  }
}
```

**Takes effect:** the next conversation. A live conversation can switch to another saved profile with `POST /api/conversations/{id}/switch_profile {"profile_name": "..."}`; prompt text itself is captured at launch.

**Does not work:** editing `SOUL.md` and expecting an already-running conversation to change; a profile persona does not change `dynamic_context`; whitespace-only persona counts as no persona.

## 3. Agent settings, profiles, model, tools, limits

**Lives in:** `agent_settings` (server settings store) and Agent Profiles (`~/.openhands/agent-profiles/*.json` or the server store).

**Applied by:**

```json
POST /api/settings
{
  "agent_settings_diff": { "...": "..." },
  "conversation_settings_diff": { "max_iterations": 500 }
}
```

The server deep-merges diffs, so one settings page cannot overwrite another. Profile writes:

```text
POST   /api/agent-profiles/{name}          # create or overwrite (bumps revision)
GET    /api/agent-profiles/{name}
POST   /api/agent-profiles/{id}/activate
POST   /api/agent-profiles/{name}/rename
DELETE /api/agent-profiles/{name}
```

A profile holds `llm_profile_ref` (no credential), `mcp_server_refs` (null=all, []=none), `secret_refs`, `integration_refs`, `tools`, `persona`, `system_message_suffix`, `disabled_skills`, `public_skills`, condenser, verification, and `tool_concurrency_limit`.

**Takes effect:** next conversation. A conversation records `launched_agent_profile` at start and enforces the captured secret/integration allowlists on resume.

**Does not work:** sending `agent_profile_id` and `agent_settings` together; the payload types forbid it.

## 4. Sandbox image, packages, and resources

**Lives in:** the sandbox spec / image and the deployment configuration.

**Applied by:** building a new image and creating a new sandbox.

```text
GET  /api/v1/sandbox-specs/search
POST /api/v1/sandboxes  {"sandbox_spec_id": "...", ...}
```

Image settings (deployment):

```text
AGENT_SERVER_IMAGE_REPOSITORY=ghcr.io/openhands/agent-server
AGENT_SERVER_IMAGE_TAG=1.65.0-python
```

Docker runtime launches each conversation container with `--cap-drop ALL`, `--security-opt no-new-privileges`, `--ulimit core=0`, `-p 127.0.0.1::8000`, and bind mounts for the conversation dir, persistence dir, and workspace.

**Takes effect:** new sandboxes. Existing sandboxes keep their image and limits until recreated.

**Does not work:** installing a package in a running sandbox and expecting it in the next sandbox; editing a Dockerfile without rebuilding.

## 5. Terminal shape, shell, and Linux world

**Lives in:** the agent-server image and the terminal tool constants.

- tmux session, 256x200, 10k history.
- PS1 JSON metadata markers; 30 s no-output soft timeout; 30k char output cap.
- Foreground cap 1080 s (90% of the 1200 s idle timeout).
- Default user `openhands` (uid 10001), passwordless sudo.

**Applied by:** rebuilding the image. Runtime env vars (`OH_*`) can adjust behavior without a rebuild when the server reads them at start.

**Takes effect:** new sandboxes (or server restart for env vars).

## 6. Environment workflow (task lifecycle)

**Lives in:** the repo and the launch pipeline.

- `.openhands/setup.sh` — runs during repository preparation for each conversation.
- Git hooks and skills setup run as start-task stages.
- `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` — project skills loaded into `REPO_CONTEXT`.
- `.openhands/hooks.json` — lifecycle hooks.

**Applied by:** committing the file to the repo (so every conversation gets it) or writing it in the workspace (current conversation only).

**Takes effect:** next conversation for repo files; immediately for workspace files.

## 7. MCP servers

**Lives in:** `agent_settings.mcp_config` (map keyed by server name), Agent Profile `mcp_server_refs`, and optionally the conversation runtime.

**Applied by:**

```json
POST /api/settings
{
  "agent_settings_diff": {
    "mcp_config": {
      "fetch": {"command": "uvx", "args": ["mcp-server-fetch"]}
    }
  }
}
```

```text
POST /api/settings/mcp/{name}          # create (409 if exists)
PATCH /api/settings/mcp/{name}
DELETE /api/settings/mcp/{name}
POST /api/mcp/test                     # validate; 200 with ok true/false
POST /api/mcp/oauth/start
POST /api/conversations/{id}/mcp       # add to a live conversation
```

Runtime additions take `{mcp_servers: {name: {...}}}` and reject SSE. Tools added after start are prefixed `{server}_{tool}`.

**Takes effect:** settings changes apply to new conversations; the per-conversation endpoint applies live.

**Traps:** `${VAR}` expansion needs secrets available at conversation start; a failing server in a multi-server config is logged and skipped; `mcp_server_refs: []` means none, `null` means all.

## 8. Hooks

**Lives in:** `.openhands/hooks.json` (project) and `~/.openhands/hooks.json` (user).

**Applied by:** writing the JSON and scripts, then `chmod +x`.

```json
{
  "pre_tool_use": [
    {
      "matcher": "terminal",
      "hooks": [{"command": ".openhands/hooks/block_dangerous.sh", "timeout": 10}]
    }
  ]
}
```

```text
POST /api/hooks {"project_dir": "...", "load_project_hooks": true, "load_user_hooks": true}
```

Contract: exit `0` success (stdout JSON may set `decision`, `reason`, `additionalContext`, `continue`); exit `2` blocks; any other non-zero is a non-blocking error. `async: true` can never block. `prompt`/`agent` hooks cannot be async and cannot set `command`.

**Takes effect:** next conversation; `StartConversationRequest.hook_config` merges with plugin hooks (explicit first).

## 9. Plugins

**Lives in:** `.agents/plugins`, `.openhands/plugins`, `~/.agents/plugins`, `~/.openhands/plugins`, and the installed store `~/.openhands/plugins/installed/` (tracked in `.installed.json`).

**Applied by:**

```text
POST /api/plugins/install {"source": "github:owner/repo", "ref": "main", "repo_path": "plugins/x", "force": true}
POST /api/plugins/fetch
GET  /api/plugins/installed
PATCH /api/plugins/installed/{name}    # enable/disable
POST /api/conversations/{id}/load_plugin {"plugin_ref": "name@marketplace"}
```

Manifest: `.plugin/plugin.json` or `.claude-plugin/plugin.json`; portable format uses root `plugin.json` with `$schema` 1.0.0 and `name`.

On load: skills override same-name skills, MCP config merges, hooks concatenate.

**Takes effect:** installed/enabled plugins are ambient for new conversations; `load_plugin` applies to a live conversation.

## 10. Skills

**Lives in:** `.agents/skills/<name>/SKILL.md` (project), `~/.openhands/skills/installed/` (user installed), and public caches.

**Applied by:** writing the file, or:

```text
POST /api/skills/install
{
  "source": "github:owner/repo",
  "ref": "main",
  "repo_path": "skills/my-skill",
  "force": true
}
```

`source` accepts a git URL, `github:owner/repo[/path]`, or a local path. Installed skills live under `~/.openhands/skills/installed/` with an `enabled` flag in `.installed.json`.

Frontmatter needs `name` and `description`; `triggers` is optional. `invoke_skill(name=...)` loads the body.

**Takes effect:** next conversation.

## 11. Browser

**Lives in:** the browser tool set, the conversation setting `container_browser` (default true), the server `enable_browser` flag, and the image capability.

**Applied by:** configuration, not file patching.

- Action timeout 300 s; init 30 s; session 30 min.
- No default domain allowlist; treat as unrestricted egress.
- Screenshots under `conversations/<id>/observations/`; recordings under `.agent_tmp/browser_observations/`.

**Takes effect:** next conversation for settings changes; tool actions immediately.

## 12. Publish a site

**Lives in:** a process listening on port 12000 or 12001.

**Applied by:** starting the server bound to `0.0.0.0`.

```bash
python3 -m http.server 12000 --bind 0.0.0.0
# https://work-1-<runtime-id>.prod-runtime.all-hands.dev/
```

For frameworks, add the work host to allowed hosts:

- Vite: `server.allowedHosts`
- Django: `ALLOWED_HOSTS`
- Rails: `config.hosts`

**Takes effect:** immediately. The ingress is always up; it returns 502 when nothing listens. There is no publish API and no ingress auth. The URL dies with the sandbox.

## 13. VS Code

**Lives in:** code-server plus the proxy.

- `GET /api/conversations/{id}/vscode/status`
- `GET /api/conversations/{id}/vscode/url` -> `?tkn=<session key>&folder=...`

The `tkn` is the session API key. Treat the URL as a credential. code-server listens on a Unix socket; the proxy binds 60001 and requires an HttpOnly cookie.

**Takes effect:** immediately.

## 14. Lifetime and quotas

**Lives in:** deployment environment variables.

```text
OH_SANDBOX_LIFECYCLE_IDLE_SECONDS=1200
OH_SANDBOX_LIFECYCLE_MAX_SESSION_SECONDS=43200
OH_SANDBOX_LIFECYCLE_DELETE_AFTER_SECONDS=864000
OH_RUNTIME_IDLE_TIMEOUT_SECONDS=1200
OH_CONVERSATION_IDLE_TTL_SECONDS=1200
OH_SANDBOX_MAX_NUM_SANDBOXES=10
OH_APP_CONVERSATION_MAX_NUM_CONVERSATIONS_PER_SANDBOX=20
```

**Applied by:** changing the deployment config and restarting the affected service. These are not per-conversation settings.

**Takes effect:** after restart; existing sandboxes follow the new timers.

## 15. Account, roles, credits, secrets, keys

**Lives in:** the control-plane database.

**Applied by:** UI or REST API.

```text
GET/POST /api/organizations
GET/POST /api/organizations/{org_id}/members
POST     /api/organizations/{org_id}/members/invite
GET/POST /api/v1/secrets
GET/POST /api/organizations/{org_id}/secrets
GET/POST /api/keys
GET      /api/billing/credits
```

Secrets become environment variables in the runtime. Org secret values are encrypted and never readable back. API keys can be org-bound or resolved with `X-Org-Id`.

**Takes effect:** immediately for new conversations; a live sandbox keeps the env it started with.

## 16. Reconnect and reprovision

**Lives in:** the sandbox lifecycle plus conversation state on disk.

```text
GET  /api/conversations/{id}/runtime   -> runtime_status, can_resume
POST /api/conversations/{id}/runtime/reprovision
POST /api/v1/sandboxes/{id}/pause
POST /api/v1/sandboxes/{id}/resume
```

- Pause keeps history, config, secrets, and the volume; it loses processes, tmux sessions, and browser memory.
- Resume is automatic on next access; the agent rehydrates from `base_state.json` + `events/`.
- `runtime_status` is `available|starting|missing|ownership_lost|error`. A `missing` sandbox cannot be resumed.
- Docker runtime stops an idle conversation container after `OH_CONVERSATION_IDLE_TTL_SECONDS` and restarts it on next use.
