# What it does not do

- **It does not make a finished game.** It automates roughly 50-65% of the engineering scaffolding: C++ classes, Blueprint stubs, GAS, input, build configuration, game framework classes, basic AI, save classes and HUD wiring. Art, level design, tuning and polish are yours.
- **The assistant cannot play your game.** It cannot send keyboard or mouse input to Play-In-Editor. You test controls, feel and difficulty.
- **It cannot create or save a brand-new level.** It can open levels, place actors and edit them. Make an empty level once, save it, and tell the assistant where it is.
- **Level and Blueprint assets are built through Epic's tools**, which are Experimental in 5.8 and can change between engine builds.
- **Compile checks are Windows-only** and need Epic's Live Coding Toolset.
- **It has no write tool.** Your assistant writes files with its own tools.
- **It makes no model calls.** Your assistant brings its own login and is billed by its own provider.
- **It is single-user and single-editor.** No real-time collaboration.
- **It requires UE 5.8** and a C++ project.
- **No speed or quality gain has been measured yet.** See [benchmark/](../benchmark/).
