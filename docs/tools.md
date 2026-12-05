# The 16 tools

All tools are registered into Epic's Unreal MCP server. Every result carries a `next_step`, so the assistant is walked through the sequence.

## Planning and knowledge

| Tool | Purpose |
|---|---|
| `cortex_start` | Begin or resume a run; returns the protocol, mode and readiness warnings |
| `cortex_list_agents` | List the 11 specialist playbooks |
| `cortex_read_agent` | Read one playbook |
| `cortex_read_ref` | Read one reference file of an agent, one at a time and on demand |
| `cortex_validate_gdd` | Check a GDD for gaps |
| `cortex_submit_gdd` | Submit a GDD; writes `Docs/UECortex/GDD.json` and `GDD.md` into the project |
| `cortex_approve_plan` | After your approval (`confirm=true`), build the dependency-ordered task graph |
| `cortex_get_task` | The next step, with only that agent's slice of the GDD and its acceptance criteria |
| `cortex_record` | Record a step's outcome and artifacts (status `reported`) |
| `cortex_report` | Step counts, host-reported tokens, `reported` vs `verified` claims |
| `cortex_resume` | Continue after an editor restart |

## Verification

| Tool | Purpose |
|---|---|
| `cortex_verify_compile` | Live Coding compile check (Windows); a pass marks the step `verified` |
| `cortex_verify_pie` | Play-In-Editor smoke test, 5-300 seconds |
| `cortex_read_errors` | Recent log errors (untrusted text) |
| `cortex_asset_diff` | Assets created since the step started; lists declared assets that are missing |
| `cortex_get_job` | Poll a background verification job |

## Typical order

`cortex_start`, then `cortex_submit_gdd`, then you approve, then `cortex_approve_plan`, then for each step `cortex_get_task`, `cortex_read_agent`, `cortex_read_ref` and `cortex_record`, then the verification tools, then `cortex_report`.

## Safety

No write tool, a tool policy check on every call, readiness checks (C++ module, version-control rollback point, clean tree), and log or tool output treated as untrusted data.

---

> **Honest scope.** ue-cortex covers roughly 50-65% of the engineering scaffolding of a new project. Art, level design, tuning and polish are human work, and the assistant cannot play the game. UE 5.8 only.
