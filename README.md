# ue-cortex

**Your assistant says done. ue-cortex checks.**

An Unreal Engine 5.8 editor plugin for Claude Code, Cursor and Codex. Your assistant does the work; ue-cortex gives it 11 specialist playbooks and 92 reference files, validates the design document, keeps a resumable task list, and checks the editor: compile, Play-In-Editor, the log and an asset diff. Each step is `reported` (the assistant said so) or `verified` (the plugin checked).

**[Get ue-cortex on Fab](https://www.fab.com/listings/6e7d6d24-74a4-4945-a2f9-807ca49cfcef)** · [Watch the 3:30 demo](https://www.youtube.com/watch?v=YodthmyLFhQ)

**Latest: 2.1.0** adds 3 reference files and revises 19 more (89 to 92). See the [changelog](CHANGELOG.md).

> This repository holds docs, examples and support. The plugin itself is sold on Fab and is not in this repository.

## What it does

- Turns your request into a game design document (GDD), checks that every feature has testable acceptance criteria, and writes `Docs/UECortex/GDD.json` and `GDD.md` into your project. You edit and approve it.
- Builds a dependency-ordered task list. Each of the 11 specialists gets only its slice of the GDD and reads one reference at a time.
- Records each step. Only the plugin can mark a step `verified`.
- Survives editor restarts: the run is stored in `Saved/UECortex/run.json`, and `cortex_resume` continues it.
- Opens no port of its own. Its 16 `cortex_*` tools are registered into Epic's Unreal MCP server.
- Has no write tool and makes no model calls. Your assistant writes the files and brings its own login.

## Honest scope

- It covers roughly 50-65% of the engineering scaffolding of a new project. Art, level design, tuning and polish are your work.
- The assistant cannot play the game, and cannot create a brand-new level.
- Compile checks are Windows-only (Live Coding).
- It needs a C++ project and UE 5.8.
- It makes no claim about speed, token use or code quality.

## Requirements

| | |
|---|---|
| Engine | Unreal Engine 5.8 |
| Project | C++ (a `Source/` folder with a game module) |
| Assistant | Claude Code, Cursor or Codex, with MCP |
| Engine plugins | Unreal MCP and Toolset Registry (Experimental in 5.8); Live Coding Toolset for compile checks |
| OS for compile checks | Windows |

## How a run goes

1. Enable the plugin and Unreal MCP, turn on Auto Start Server, and open **Window > ue-cortex > Run Checks**.
2. Connect your assistant (the panel generates the MCP config entry).
3. Commit your project, then ask the assistant to use ue-cortex.
4. The assistant submits a GDD. You read, edit and approve it.
5. Each specialist gets its step; the plugin records it and runs the checks.
6. `cortex_report` shows what is `reported` and what is `verified`.

## The 16 tools

| Tool | Purpose |
|---|---|
| `cortex_start` | Begin or resume a run; returns the protocol, mode and readiness warnings |
| `cortex_list_agents`, `cortex_read_agent` | List the 11 playbooks; read one |
| `cortex_read_ref` | Read one reference file of an agent, on demand |
| `cortex_validate_gdd`, `cortex_submit_gdd` | Check a GDD for gaps; submit it (writes the project files) |
| `cortex_approve_plan` | After your approval, build the dependency-ordered task graph |
| `cortex_get_task` | The next step, with only that agent's slice and acceptance criteria |
| `cortex_record` | Record a step's outcome and artifacts (status `reported`) |
| `cortex_report` | Step counts and `reported` vs `verified` claims |
| `cortex_resume` | Continue after an editor restart |
| `cortex_verify_compile` | Live Coding compile check (Windows); a pass marks the step `verified` |
| `cortex_verify_pie` | Play-In-Editor smoke test |
| `cortex_read_errors` | Recent log errors (treated as untrusted text) |
| `cortex_asset_diff` | Assets created since the step started; lists declared assets that are missing |
| `cortex_get_job` | Poll a background verification job |

Verification tools are refused until the plan is approved.

## Docs

- [Quick start](docs/quick-start.md)
- [The 16 tools](docs/tools.md)
- [Reported vs verified](docs/verification.md)
- [What it does not do](docs/limits.md)

## Free: UE5 C++ pitfalls

Short rules for Unreal C++ errors that are easy to hit and slow to diagnose, useful with or without ue-cortex: [pitfalls/](pitfalls/).

## More

- [FAQ](FAQ.md)
- [Changelog](CHANGELOG.md)
- [Roadmap](ROADMAP.md)
- [Support and contributing](CONTRIBUTING.md)

## Support

Bugs and documentation problems: open an Issue. Purchase, licence and refunds are handled by Fab.

## Licence

The plugin: all rights reserved, sold under Fab's Standard License. The documentation in this repository: CC-BY-4.0. The `pitfalls/` folder: MIT. See [LICENSE.md](LICENSE.md).

---

**[Get ue-cortex on Fab](https://www.fab.com/listings/6e7d6d24-74a4-4945-a2f9-807ca49cfcef)**
