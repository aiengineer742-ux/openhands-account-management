---
name: openhands-account-management
description: Operate and modify OpenHands accounts, agents, sandboxes, terminals, MCP servers, hooks, plugins, browser/publish, and sandbox lifetimes. Use when changing agent behavior or configuration, applying code changes when no apply_patch tool exists, managing sandboxes or account resources, or debugging why a change did not take effect.
triggers:
- openhands
- agent profile
- persona
- sandbox
- mcp
- hooks
- plugins
- sandbox lifetime
---

# OpenHands account management

This skill answers two questions for every OpenHands change:

1. **Where does the setting actually live?**
2. **How is the change physically applied, and when does it take effect?**

Most "the change did nothing" bugs are a layer mismatch: the setting was written in a place the runtime does not read, or it was written for new conversations while a live conversation kept its launch snapshot.

## 1. Find the layer first

| Layer | Owns | Persists in |
|---|---|---|
| Account / org | members, roles, credits, org settings, shared secrets, integrations | control-plane database |
| Control plane | conversations, sandboxes, sandbox specs, agent profiles, LLM profiles, automations | Postgres / object store |
| Sandbox | agent-server process, terminal, workspace, browser, editor | sandbox volume / PVC |
| Conversation | event history, agent snapshot, tool state | `base_state.json` + `events/` |
| Workspace | the files the agent edits | workspace volume / bind mount |

A conversation is history plus an agent snapshot. A sandbox is the machine. Several conversations can share one sandbox and therefore share filesystem, credentials, compute, and failure domain.

## 2. The change-application rule

Pick the **lowest layer that outlives the change**:

- One file, one repo: edit the workspace.
- One agent's behavior: Agent Profile or `agent_settings`.
- Everything on a machine: sandbox image.
- Every machine: deployment configuration.
- One account: org settings, secrets, roles.

Then check the **launch snapshot**. Agent config, profile refs, tool list, MCP config, and persona are captured when a conversation starts. Editing the source of truth affects the **next** conversation. A live conversation needs an explicit runtime path (`switch_profile`, `POST /api/conversations/{id}/mcp`, `load_plugin`) or a restart.

## 3. Category map

| You want to change | Where it lives | How it is applied | Takes effect |
|---|---|---|---|
| Code or text file | workspace | `file_editor` (`create`, `str_replace`, `insert`, `undo_edit`) or terminal (`sed`, `git apply`, `patch`, heredoc) | immediately |
| Agent persona / voice | `SOUL.md` in the persistence dir, profile `persona`, `system_message_suffix` | file write, profile save, settings diff | next conversation (or `switch_profile`) |
| Model, tools, condenser, limits | `agent_settings` / Agent Profile | `POST /api/settings` (deep-merged diff) or profile save | next conversation |
| MCP servers | `agent_settings.mcp_config`, profile `mcp_server_refs` | settings diff, `POST /api/settings/mcp/{name}`, `POST /api/conversations/{id}/mcp` | next conversation / live |
| Hooks | `.openhands/hooks.json` + scripts | write files, `chmod +x`, `POST /api/hooks` | next conversation |
| Plugins | installed store, `.agents/plugins` | `POST /api/plugins/install`, `POST /api/conversations/{id}/load_plugin` | next conversation / live |
| Skills | `.agents/skills/`, `~/.openhands/skills/installed/` | write `SKILL.md`, `POST /api/skills/install` | next conversation |
| Sandbox image / packages | sandbox spec / image | rebuild image, create new sandbox | new sandboxes |
| CPU, memory, disk | sandbox spec / deployment | new sandbox or deployment change | new sandboxes |
| Terminal size, shell, tmux | agent-server image | rebuild image | new sandboxes |
| Published site | listening port 12000/12001 | bind `0.0.0.0` | immediately |
| Lifetime and quotas | deployment env vars | deploy config + restart | after restart |
| Roles, credits, secrets, keys | control plane | UI / REST API | immediately |

Detailed mechanics: `references/change-surfaces.md`.

## 4. Strong patches without an apply_patch tool

The default OpenHands tool set is `terminal`, `file_editor`, `task_tracker` (plus `switch_llm` at the SDK layer). `apply_patch` exists in the SDK but is not enabled in the default runtime, so changes are applied through `file_editor` or shell tools.

A **strong patch** is minimal, uniquely anchored, verified, reversible, and idempotent.

### 4.1 Use `file_editor` for source edits

- `str_replace` requires **exactly one** occurrence of `old_str` in the whole file, including overlapping matches. Ambiguity is refused; this is the safety property that makes the patch strong.
- `old_str` is stripped on a retry when no verbatim match is found. `new_str` is never stripped.
- `create` refuses an existing path. Use `str_replace` or `insert` instead.
- Paths must be absolute.
- Writes are atomic: temp file in the same directory, permission bits preserved, then `Path.replace`. A failed write cannot truncate the original.
- Each edit pushes the previous content into per-file history (last 5 edits), so `undo_edit` restores the previous version.
- The result includes old and new content plus a snippet. Read it before the next edit.

Pattern:

1. `view` the file and copy an anchor that includes 3-5 lines of context.
2. `str_replace` with the smallest unique anchor.
3. `view` the edited range.
4. Run the narrowest test or syntax check.

### 4.2 Use the terminal for bulk or generated changes

- `sed -i` for mechanical rewrites; verify with `git diff --check` and `git diff`.
- `git apply --check patch.diff` before `git apply patch.diff`.
- `patch -p1 --dry-run < patch.diff` before applying.
- Heredoc (`cat > file <<'EOF'`) for whole-file generation, then read it back.
- Prefer `python3 - <<'PY'` for structured edits that need parsing.

### 4.3 Verify and roll back

- Verify with `git diff`, `git diff --check`, a type check, or the narrowest test.
- Roll back with `file_editor undo_edit` (one edit), `git checkout -- <file>`, `git stash`, or `git apply -R`.
- Never leave a file half-written: use one atomic operation per file.

Full procedure, conflict handling, and multi-file patterns: `references/strong-patches.md`.

## 5. Persona and agent identity

Three layers, in order:

1. **Agent kind**: `openhands` (CodeAct-style) or an ACP agent (Claude Code, Codex, Gemini CLI). ACP agents do not accept `persona`.
2. **Agent Profile**: model ref, tools, skills, MCP refs, secret refs, condenser, verification, persona, prompt mode.
3. **Persona string**: replaces the built-in identity and work-habit sections.

A persona replaces `SOUL`, `ROLE`, `EFFICIENCY`, `FILE_SYSTEM_GUIDELINES`, `CODE_QUALITY`, `VERSION_CONTROL`, `PULL_REQUESTS`, `PROBLEM_SOLVING_WORKFLOW`, `SELF_DOCUMENTATION`, `ENVIRONMENT_SETUP`, `TROUBLESHOOTING`. It keeps `MEMORY`, `SECURITY`, `SECURITY_RISK_ASSESSMENT`, `EXTERNAL_SERVICES`, `PROCESS_MANAGEMENT`, tool guidance, and the dynamic block.

`SOUL.md` lives in the user persistence dir (`$OH_PERSISTENCE_DIR/SOUL.md`, usually `~/.openhands/SOUL.md`). Writing it changes the default identity for future conversations. A profile persona overrides it.

`system_prompt="..."` wins over `persona`. `system_prompt_filename` takes the Jinja escape hatch. In 1.65.0, `system_prompt.j2` and `security_policy.j2` are preset sentinels, not files read from disk.

Details: `references/change-surfaces.md` and `references/architecture.md`.

## 6. Sandbox, terminal, and resources

- Linux base: Debian 13 trixie, user `openhands` (uid 10001) with passwordless sudo, workspace at `/workspace`, persistence at `/var/openhands`.
- Terminal: persistent tmux session, 256x200, 10k history, 30 s no-output soft timeout, 30k char output cap, 1080 s foreground cap (90% of the 1200 s idle timeout).
- Default planning unit: 0.5 vCPU / 4 GiB / 10 GiB. The hosted dev runtime is larger (4 vCPU / 15 GiB in the observed pod).
- The terminal shape and preinstalled packages are baked into the image. Changing them means rebuilding the image and creating new sandboxes.
- `setup.sh` (`.openhands/setup.sh` in the repo) runs during repository preparation for each conversation.

Details: `references/sandbox-and-lifetime.md`.

## 7. MCP, hooks, plugins, skills

- **MCP**: config is `agent_settings.mcp_config` (map keyed by server name). Transports: stdio, http, streamable-http, SSE (runtime additions reject SSE). Auth strategies: none, api_key, bearer, basic, header, oauth2. `${VAR}` expands from saved secrets before connecting.
- **Hooks**: `.openhands/hooks.json` plus scripts. Events: `pre_tool_use`, `post_tool_use`, `user_prompt_submit`, `session_start`, `session_end`, `stop`. Only exit code **2** blocks. `async` hooks never block.
- **Plugins**: `.plugin/plugin.json` or `.claude-plugin/plugin.json`; portable format uses root `plugin.json`. Install from git, GitHub shorthand, or local path. Marketplace refs are `<plugin>@<marketplace>`.
- **Skills**: `SKILL.md` with `name` and `description`. Install from git, `github:owner/repo/path`, or local path. `invoke_skill(name=...)` loads the body.

Details: `references/change-surfaces.md`.

## 8. Browser, publish, VS Code

- Browser: Chromium + browser-use inside the sandbox. Action timeout 300 s, session timeout 30 min, no default domain allowlist. `container_browser` defaults true.
- Publish: there is no publish API. Bind the app to `0.0.0.0:12000` or `:12001`; the platform maps it to `work-1`/`work-2` URLs. The ingress has no auth. The URL dies with the sandbox.
- VS Code: code-server 4.145.0. Its `tkn` is the session API key, so treat the URL as a credential.

## 9. Lifetime and reconnect

- Idle pause: 1200 s. Max session: 12 h. Delete after: 10 days (3 days on some Replicated installs).
- Conversation memory eviction: 1200 s. Concurrent runs per server: 10.
- Pause keeps conversation history, agent config, secrets, and the workspace volume. It loses processes, tmux sessions, and in-memory browser state.
- Resume is automatic on next access. A missing sandbox cannot be resumed; start a new conversation.
- `GET /api/conversations/{id}/runtime` returns `runtime_status` (`available|starting|missing|ownership_lost|error`) and `can_resume`.

## 10. Account operations

- Personal workspace vs team org. One current org decides where conversations, secrets, keys, and automations belong.
- Roles: Member (create conversations, private settings), Admin (invite, roles, credits, org LLM, org conversations), Owner (delete org, claim Git orgs). Enterprise adds super admin.
- Secrets: personal and org-scoped. Org secret values are encrypted, never readable back, and replaced with optimistic concurrency.
- API keys: org-bound or unbound (`X-Org-Id`). Header is `X-Access-Token` in the live OpenAPI and `Authorization: Bearer` in guides.
- Sandbox calls use `X-Session-API-Key`, not the Cloud key.

Details: `references/account-operations.md`.

## 11. Verification checklist

1. Did you change the layer the runtime reads?
2. Does the change need a new conversation or a live runtime call?
3. Is the anchor unique and the edit minimal?
4. Did you read the file back and run a check?
5. Can you roll back in one step?
6. If it is a sandbox change, did you create a new sandbox?
7. If it is a publish change, is the process bound to `0.0.0.0` and still alive?

## 12. Common traps

- Writing `SOUL.md` in the workspace instead of the persistence dir.
- Editing `agent_settings` and expecting a running conversation to change.
- Creating a file with `create` when it already exists.
- Using a non-unique `old_str`; the tool refuses instead of guessing.
- Binding a dev server to `127.0.0.1` and expecting a work URL.
- Forgetting `allowedHosts` in Vite, `ALLOWED_HOSTS` in Django, or `hosts` in Rails.
- Treating the VS Code URL as safe to paste; it contains the session key.
- Assuming a paused sandbox lost its files; the volume survives pause.
- Assuming a deleted sandbox can be resumed; it cannot.

## References

- `references/architecture.md` — account, server, sandbox, conversation, and the numbers.
- `references/change-surfaces.md` — where each setting lives and the exact API or file that applies it.
- `references/strong-patches.md` — patch patterns, verification, rollback, and conflicts.
- `references/sandbox-and-lifetime.md` — terminal, Linux image, resources, browser, publish, VS Code, lifetimes.
- `references/account-operations.md` — orgs, roles, credits, secrets, keys, profiles, troubleshooting.
