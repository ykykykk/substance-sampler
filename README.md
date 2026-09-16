# Substance Sampler Plugin

Reusable Codex guidance for controlling Adobe Substance 3D Sampler through the local Substance Sampler MCP rather than mouse automation.

The first Skill, `manage-substance-sampler`, covers connection checks, state inspection, revision-safe parameter changes, seed randomization, saving, and verification. It depends on the separate `substance-sampler-mcp` service and Sampler plugin; this repository does not duplicate that implementation.

## Install

```powershell
codex plugin marketplace add 'F:\Resources\Projects\CodexPlugins\substance-sampler'
codex plugin add 'substance-sampler@sampler-agent-local'
```

## Codex plugin source and installation

`AGENTS.md` governs this repository's maintenance. Runtime behavior is loaded from
`plugins/substance-sampler/skills/`, not from the source-root AGENTS.md in other projects.
Each consumer project stays independent.

```powershell
codex plugin marketplace add 'F:\Resources\Projects\CodexPlugins\substance-sampler'
codex plugin add 'substance-sampler@sampler-agent-local'
```

After installation, start a new Codex task to pick up the installed Skill metadata.
Read only the Skill and references relevant to the task. Native applications and
MCP dependencies must be available separately; installing Skills does not prove a
live connection or grant additional permissions.
