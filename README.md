# Sampler Agent

Reusable Codex guidance for controlling Adobe Substance 3D Sampler through the local Substance Sampler MCP rather than mouse automation.

The first Skill, `manage-substance-sampler`, covers connection checks, state inspection, revision-safe parameter changes, seed randomization, saving, and verification. It depends on the separate `substance-sampler-mcp` service and Sampler plugin; this repository does not duplicate that implementation.

## Install

```powershell
codex plugin marketplace add 'F:\Resources\Projects\Agents\sampler-agent'
codex plugin add 'sampler-agent@sampler-agent-local'
```
