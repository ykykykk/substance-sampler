---
name: manage-substance-sampler
description: Inspect, modify, save, and validate the active Adobe Substance 3D Sampler project through the Substance Sampler MCP. Use for Sampler assets, layers, parameters, random seeds, project saves, or Sampler connection diagnosis; do not use mouse or GUI automation as a fallback.
---

# Manage Substance 3D Sampler

Use the connected Substance Sampler MCP as the application-control boundary.

## MCP-only control

- Use `sampler_*` MCP tools for all reads and changes inside Sampler.
- Do not click the Sampler UI, use screen coordinates, computer-use tools, or other mouse/keyboard automation.
- Terminal and filesystem tools are allowed only for MCP installation, connection diagnosis, or explicitly requested persistent files; they are not substitutes for live Sampler control.
- If `sampler_status` fails or the required operation is absent from `sampler_get_capabilities`, diagnose the MCP/plugin connection or report the missing capability. Do not fall back to the mouse.
- Do not invent an `execute_python` route; this MCP intentionally exposes no such tool.

## Inspect before changing

Call `sampler_status`, then inspect only the state needed for the request with `sampler_get_capabilities`, `sampler_get_selected_asset`, `sampler_list_layers`, and `sampler_get_layer_parameters`. Preserve unrelated assets, layers, parameters, and project settings.

## Revision-safe changes

For layer parameters:

1. Call `sampler_list_layers` and retain its `revision` and target `layer_ref`.
2. Call `sampler_plan_parameter_patch` with that revision.
3. Apply exactly that plan with `sampler_set_layer_parameters`, passing the same revision and the returned `expected_values` unchanged.
4. A successful mutation increments the revision and invalidates old `layer_ref` values. Re-list only when another operation needs a fresh reference or when the user explicitly requested checking; do not add final parameter read-back by default.

For random seeds, use the matching `sampler_plan_seed_randomization` and `sampler_randomize_seeds` pair with the same revision and unchanged `expected_values`. Re-read the affected state only when another operation requires it or checking was explicitly requested.

If a revision or expected-value check fails, inspect fresh state and re-plan. Never force a stale plan.

## Saving and proof

- Save only when the user asks for it or when saving is an explicit part of the requested outcome.
- Use `sampler_save_project_as` only for an allowed absolute `.ssa` path. Overwrite requires the user's explicit target and `confirm_overwrite=true`.
- By default, stop after the requested mutation or save succeeds and leave parameter/visual acceptance to the user. When the user explicitly asks to inspect, check, validate, test, audit, confirm, or recheck, use fresh MCP reads for comprehensive task-appropriate verification and report MCP-observed state separately from visual results.
