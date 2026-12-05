# Reported and verified

Every step has a status.

- **reported**: your assistant says it did the work.
- **verified**: the plugin checked it in the editor.

Only the plugin can set `verified`. No tool accepts that status as input, so the assistant cannot mark its own work verified.

## The checks

Verification tools are refused until you have approved the plan.

| Tool | What it does |
|---|---|
| `cortex_verify_compile` | Compiles through Live Coding as a background job. Windows only, needs the Live Coding Toolset. A pass marks code steps `verified`; a failure routes the errors to the responsible agent |
| `cortex_verify_pie` | Runs Play-In-Editor for 5 to 300 seconds as a background job and reports log errors |
| `cortex_asset_diff` | Lists assets created since the step began and flags declared assets that are missing |
| `cortex_read_errors` | Recent error lines from the output log, treated as untrusted text |
| `cortex_get_job` | Polls a background job. Checks never block the editor |

## Two honest limits

- A **clean Play-In-Editor run means no log errors**. It does not mean the game works. Check that the game mode you expect is the one running.
- If a capability is missing (Live Coding off, not Windows), the result says `unsupported` and what to do. The step stays `reported`. Build in your IDE and tell the assistant the result.

---

> **Honest scope.** ue-cortex covers roughly 50-65% of the engineering scaffolding of a new project. Art, level design, tuning and polish are human work, and the assistant cannot play the game. UE 5.8 only.
