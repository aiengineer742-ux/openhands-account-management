# OpenHands account management

A skill for operating and modifying OpenHands accounts, agents, sandboxes, terminals, MCP servers, hooks, plugins, browser/publish, and sandbox lifetimes.

It focuses on two questions:

1. Where does each setting actually live?
2. How is a change physically applied, and when does it take effect?

It also covers how to apply strong code patches when the runtime has no `apply_patch` tool (using `file_editor` and shell tools).

## Structure

```text
.plugin/marketplace.json
skills/openhands-account-management/
  SKILL.md
  references/
    architecture.md
    change-surfaces.md
    strong-patches.md
    sandbox-and-lifetime.md
    account-operations.md
```

## Install

Marketplace discovery:

```text
github:aiengineer742-ux/openhands-account-management
```

Direct skill path:

```text
github:aiengineer742-ux/openhands-account-management/skills/openhands-account-management
```

Workspace-local:

```bash
mkdir -p .agents/skills
cp -R skills/openhands-account-management .agents/skills/
```

## Notes

- No credentials or account-specific data are included.
- The content is based on OpenHands docs, the software-agent-sdk source, and live probes of a 1.65.0 runtime.
