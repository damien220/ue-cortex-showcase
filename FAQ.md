# ue-cortex FAQ

ue-cortex is an Unreal Engine 5.8 editor plugin. Your own AI assistant (Claude Code, Cursor or Codex) does the work. The plugin gives it 11 specialist playbooks and 92 reference files, validates the game design document (GDD), keeps the task list, and checks in the editor what actually happened: compile, Play-In-Editor, log and assets.

**Your assistant says done. ue-cortex checks.**

Get it on Fab: https://www.fab.com/listings/6e7d6d24-74a4-4945-a2f9-807ca49cfcef

This page answers the questions people ask most. It describes ue-cortex V2.

---

## Is it for me?

### Who is it for?

Unreal developers who already use an AI assistant on a C++ project and want its "done" to mean something: indie developers, small teams, tech leads, and anyone who wants to read and approve a plan before code is written.

### Who is it not for?

- People on UE 5.7 or older. Version 2 supports **UE 5.8 only**. On any other engine the plugin loads, reports `unavailable` and says why.
- Blueprint-only projects that do not want a C++ module. (A Blueprint-only project can add one with _Tools > New C++ Class_, then restart.)
- Anyone who wants a finished game from one prompt. See "What does it not do?".
- Mac and Linux users who need compile verification. Compile checks are Windows-only.

### What do I need?

| Requirement                                            | Notes                                                                        |
| ------------------------------------------------------ | ---------------------------------------------------------------------------- |
| Unreal Engine 5.8                                      | The only supported version                                                   |
| A C++ project                                          | A `Source/` folder with a game module                                        |
| An MCP-capable assistant                               | Claude Code, Cursor or Codex, with its own account                           |
| Engine plugins **Unreal MCP** and **Toolset Registry** | Both are Experimental in 5.8                                                 |
| Optional: **Live Coding Toolset**                      | For compile checks, Windows only                                             |
| Version control (strongly advised)                     | Generated `Source/` and `Config/` files are not covered by the editor's undo |

---

## What it does

### What does it actually do?

1. Your assistant drafts a GDD from your prompt. The plugin checks it for gaps and writes it into your project as `Docs/UECortex/GDD.json` (editable) and `GDD.md` (readable).
2. You read, edit and approve it.
3. The plugin builds a dependency-ordered task list. Each of the 11 specialists (systems, multiplayer, world, Blueprint, DevOps, UI, audio, cinematics, performance, technical art, AI) gets only its slice of the GDD and reads one reference at a time.
4. After each step the plugin can check the editor: a Live Coding compile (Windows), a Play-In-Editor smoke test, the log, and an asset diff.
5. Each step is marked **reported** (the assistant says so) or **verified** (the plugin checked). Only the plugin can set `verified`.

### What does "verified" mean?

The plugin ran a check in your editor and it passed. No tool accepts `verified` as input, so the assistant cannot mark its own work verified.

### Can I stop and continue later?

Yes. The run is stored in `Saved/UECortex/run.json`. After an editor restart or a C++ rebuild, `cortex_resume` continues from the next unfinished step.

### What are the 16 tools?

They are registered into Epic's own Unreal MCP server. See the tool table in the [README](README.md).

---

## What it does not do

### What does it not do?

- It does not make a finished game. It automates roughly 50-65% of the engineering scaffolding (C++ classes, Blueprint stubs, GAS, input, build files, wiring). Art, level design, tuning and polish stay yours.
- The assistant **cannot play your game**. It cannot send keyboard or mouse input to Play-In-Editor. You test controls and feel.
- It **cannot create or save a brand-new level**. Make an empty level once and tell the assistant where it is.
- Level and Blueprint assets are built through Epic's Experimental tools, which can change between engine builds.
- It has **no write tool**. Your assistant writes files with its own tools.

### Does it make my project faster, or the code better?

No claim is made. ue-cortex does not promise a speed, token or code-quality gain. What it adds is structure and checks: a validated design document, one step per specialist, and a record of what was `reported` and what was `verified`.

---

## Privacy, data and safety

### Which model does it use?

None. The plugin makes no model calls and ships no model access. It uses whatever your assistant uses.

### Does it send my project anywhere?

The plugin opens no port of its own and sends nothing. Your assistant sends what it reads to its provider, under that provider's terms.

### Is it safe to run on my project?

It checks readiness first (a C++ module, a version-control rollback point, a clean tree), applies a tool policy on every call, and treats log and tool output as untrusted text. Commit your project before approving a plan.

### Does it end up in my packaged game?

No. It is editor-only and adds nothing to your build.

---

## Buying, updates and support

### Where do I buy it?

Only on Fab (link above). This repository does not contain the plugin.

### How do I get updates?

Through Fab. New versions are delivered to buyers through Fab's versioning, as for any Fab product. See `CHANGELOG.md` for what changed.

### What about refunds and licenses?

Fab's Standard License and Epic's refund policy govern the purchase. Read them on Fab.

### Where do I ask a question or report a problem?

Open an Issue in this repository, or use the Q&A on the Fab listing.

### Can I use my own agents or rules?

The playbooks and reference files ship inside the plugin folder as Markdown. Edit them in a copy of the plugin; an update overwrites them.

### Can I use it on an existing project?

Yes, if it is a C++ project on UE 5.8. Commit first.
