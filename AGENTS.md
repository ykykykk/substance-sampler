# Sampler Agent

## Runtime behavior

- Control the connected Adobe Substance 3D Sampler instance through the Substance Sampler MCP tools, never by mouse clicks, screen coordinates, or GUI automation.
- If the MCP connection or required operation is unavailable, diagnose or report the gap; do not silently fall back to mouse control.
- Inspect current Sampler state before changes, preserve unrelated asset data, and verify mutations by reading the resulting MCP state.

## Source behavior

- This repository is the authoritative editable Agent source. Installed plugin caches are derived state and must not be edited directly.
- Keep Sampler procedures in focused Skills. The MCP implementation remains in its separate engineering repository.
