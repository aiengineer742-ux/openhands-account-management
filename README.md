# OpenHands account management

A skill for operating and modifying OpenHands accounts, agents, sandboxes, terminals, MCP servers, hooks, plugins, browser/publish, and sandbox lifetimes.

It focuses on two questions:

1. Where does each setting actually live?
2. How is a change physically applied, and when does it take effect?

It also covers how to apply strong code patches when the runtime has no `apply_patch` tool (using `file_editor` and shell tools).

## Structure

```text
SKILL.md
references/
  architecture.md
  change-surfaces.md
  strong-patches.md
  sandbox-and-lifetime.md
  account-operations.md
```

## Install

Workspace-local:

```bash
mkdir -p .agents/skills
cp -R openhands-account-management .agents/skills/
```

Agent Server install:

```text
POST /api/skills/install
{"source": "github:OWNER/REPO", "ref": "main"}
```

## Notes

- No credentials or account-specific data are included.
- The content is based on OpenHands docs, the software-agent-sdk source, and live probes of a 1.65.0 runtime.
