# Changelog

Releases of ue-cortex V2 as shipped on Fab. UE 5.8 only.

## 2.1.0

Content update. The reference library grows from 89 to 92 files. No change to the tool set, the GDD format or the run state.

### Added

- Three reference files: `mcp-editor-quirks` (Blueprint specialist), `fab-delivery` (DevOps and build) and `editor-tooling` (systems engineer).

### Changed

- 19 reference files revised:
  - Systems engineer (11): `architecture-patterns`, `asset-management`, `blueprint-cpp-boundary`, `build-system`, `crash-prevention`, `engine-version-macros`, `logging-assertions`, `memory-gc`, `object-lifecycle`, `save-system`, `threading-async`
  - UI engineer (4): `hud-architecture`, `umg-architecture`, `umg-data-binding`, `umg-performance`
  - DevOps and build engineer (2): `automation-framework`, `ci-pipeline`
  - Blueprint specialist (1): `cpp-handoff`
  - Multiplayer architect (1): `replication-efficiency`
- 4 agent definitions revised: AI engineer, DevOps and build engineer, multiplayer architect and systems engineer.

## 2.0.0

First V2 release. Validated on UE 5.8: the plugin builds, loads and works with Epic's Unreal MCP server, and a project was created with it end to end.

### Added

- The 16 `cortex_*` tools, registered into Epic's Unreal MCP server: `start`, `list_agents`, `read_agent`, `read_ref`, `validate_gdd`, `submit_gdd`, `approve_plan`, `get_task`, `record`, `report`, `resume`, `verify_compile`, `verify_pie`, `read_errors`, `asset_diff`, `get_job`. Every result carries a `next_step`.
- GDD validation and slicing; each agent gets only its own slice.
- The GDD is written to `Docs/UECortex/GDD.json` (editable) and `GDD.md` (readable).
- A dependency-ordered task graph, one step per agent the GDD uses.
- A resumable run state in `Saved/UECortex/run.json`; `cortex_resume` after a restart.
- Verification: Live Coding compile (Windows), Play-In-Editor smoke test, log errors routed to the responsible agent, and an asset diff, all as non-blocking background jobs.
- Safety: tool policy, approval before verification, readiness checks, untrusted-output sanitising and size caps.
- The doctor and the panel (Window > ue-cortex) with a fix line for each problem, and an MCP config generator.
- Benchmark tooling.

### Design

- Host-driven: the plugin makes no model calls. Your assistant (Claude Code, Cursor or Codex) does the work.
- No port of its own; it requires Epic's Unreal MCP plugin.
- No write tool: your assistant writes files, and Epic's toolsets do engine operations.
- The shipped Python is standard-library only.
