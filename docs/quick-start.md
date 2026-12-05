# Quick start (UE 5.8)

## What you need

| Requirement | Notes |
|---|---|
| Unreal Engine 5.8 | The only supported version. On any other version the plugin loads but reports `unavailable` and says why |
| A C++ project | A `Source/` folder with a game module. For a Blueprint-only project: Tools > New C++ Class, then restart |
| An MCP-capable assistant | Claude Code, Cursor or Codex, with its own account |
| Engine plugins | Unreal MCP and Toolset Registry (Experimental in 5.8) |
| Optional | Live Coding Toolset and Live Coding, for compile checks (Windows only) |
| Version control | Strongly advised: generated `Source/` and `Config/` files are not covered by the editor's undo |

## Six steps

1. **Install.** Install ue-cortex from your Fab library to the project (or place it in `<Project>/Plugins/`). Regenerate project files and build the editor target with 0 errors.
2. **Enable plugins.** Edit > Plugins: enable Unreal MCP (this also enables Toolset Registry and Python). Optionally enable the Live Coding Toolset. Restart when asked. The Output Log should show `mode: engine` and `Registered ... cortex toolset`.
3. **Check.** Open Window > ue-cortex and press **Run Checks**. Every warning comes with a fix.
4. **Connect.** Turn on Auto Start Server in Editor Preferences > Model Context Protocol, then run `ModelContextProtocol.GenerateClientConfig ClaudeCode` (or `Cursor`, `Codex`, `All`) in the editor console. Start your assistant from the project folder and ask it to list toolsets: cortex should be there.
5. **Run.** Commit your project, then tell your assistant: "Use ue-cortex to build: *your idea*". It submits a design document (GDD) that is written to `Docs/UECortex/GDD.json` and `GDD.md`. Read it, edit `GDD.json` if you want changes, and approve.
6. **Verify.** After steps that produce code or assets, the assistant runs the checks. `cortex_report` shows what is `reported` and what is `verified`.

## The doctor

| Check | OK means | If not |
|---|---|---|
| Plugin payload | 11 agents and 92 reference files found | Reinstall the whole plugin folder |
| Mode | engine mode is active | Enable Unreal MCP and Toolset Registry, restart |
| Run state folder | the plugin can write its record | Check folder permissions |
| Project | a C++ game module exists | Add a C++ class, restart |
| Rollback point | the project is in version control with a clean tree | Commit your work |
| Epic MCP | Epic's server is running | Start the server |

Results are also saved to `<Project>/Saved/UECortex/doctor.json`.

## How tools appear

With Tool Search on (the default), your assistant sees only `list_toolsets`, `describe_toolset` and `call_tool`. Every other tool, the `cortex_*` tools included, is reached through them. That is normal, not a missing install.

## Common problems

| Symptom | Likely cause | Fix |
|---|---|---|
| Panel says *unavailable* | Wrong engine, or Unreal MCP / Toolset Registry off | Use UE 5.8; enable both; restart |
| Assistant cannot find cortex tools | Server off, or the assistant started before the config existed | Start the server; run `GenerateClientConfig`; restart the assistant |
| Connection refused | Editor closed, server not started, wrong port or host | Open the editor, start the server, check the port in the Output Log |
| `cortex_approve_plan` refused | `confirm` must be true, after you approved | Approve, then call again |
| My edits to `GDD.md` vanished | It is regenerated from `GDD.json` | Edit `GDD.json` |
| Step stays `reported` | Not on Windows, no artifacts recorded, or no verification run | Record artifacts, run the checks, or build yourself |
| `verification: unsupported` | Live Coding off, not Windows, or toolset not enabled | Enable them, or build in your IDE |
| New class added, compile check does nothing | Live Coding cannot add reflected types | Close the editor, rebuild, reopen, continue |
| Cortex tools missing after an update | Registration is read at startup | Restart the editor, reconnect the assistant |

---

> **Honest scope.** ue-cortex covers roughly 50-65% of the engineering scaffolding of a new project. Art, level design, tuning and polish are human work, and the assistant cannot play the game. UE 5.8 only.
