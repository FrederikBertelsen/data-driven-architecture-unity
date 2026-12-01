# Documentation Index

This is the reference guide for the data-driven Unity architecture. Each page defines the types it uses and links to the pages it depends on; the shared building-block types are collected in [appendix/core-types.md](appendix/core-types.md) so any page can be read with that one reference open.

## What this architecture is

A way to structure a Unity game so that:

- **Adding content is authoring an asset**, never writing code.
- **Adding a new mechanic is one small class**, never re-authoring existing content.
- **The compiler enforces the *layer* boundaries** (the asmdef reference direction); other rules are backed by validation and tooling.
- **The content model, authoring tools, and kits are the custom-built parts.** Everything commodity (input, serialization, testing, localization) uses Unity or a well-established package. Dependency wiring is done by hand by default — no DI container.
- **Game shape is chosen, not baked in.** A 2D grid game adds the [foundation kits](kits/README.md#catalog); other games use the content model + core alone (*content-model only*) — see [game-shapes.md](architecture/game-shapes.md).

## Reading order

1. **[principles.md](principles.md)** — the mental model everything else derives from. Read first.
2. **[new-game-setup.md](new-game-setup.md)** — step-by-step setup for a fresh project.
3. **Architecture** — the structural decisions:
   - [game-shapes.md](architecture/game-shapes.md) — how genres map onto the architecture (axes, matrix, limits)
   - [assemblies-and-folders.md](architecture/assemblies-and-folders.md)
   - [content-model.md](architecture/content-model.md)
   - [runtime-composition.md](architecture/runtime-composition.md)
   - [events.md](architecture/events.md)
   - [content-loading.md](architecture/content-loading.md)
4. **Kits** — building blocks for the state, time, and space layers (the foundation defines the grid target):
   - [kits/README.md](kits/README.md) — catalog, rules, and the page template
   - **foundation:** [grid-and-spatial](kits/grid-and-spatial.md) · [stats-and-modifiers](kits/stats-and-modifiers.md) · [effects-and-statuses](kits/effects-and-statuses.md) · [random](kits/random.md) · [turn-and-phase](kits/turn-and-phase.md) · [units](kits/units.md)
   - **optional:** [containers](kits/containers.md) · [resources](kits/resources.md) · [objectives](kits/objectives.md) · [progression](kits/progression.md) · [generation](kits/generation.md) · [spawners-and-waves](kits/spawners-and-waves.md) · [world-interaction](kits/world-interaction.md)
5. **Systems** — how each gameplay-facing system is built:
   - [dialog.md](systems/dialog.md)
   - [input.md](systems/input.md)
   - [save.md](systems/save.md)
   - [ui.md](systems/ui.md)
   - [audio.md](systems/audio.md)
   - [time-and-scenes.md](systems/time-and-scenes.md)
   - [logging.md](systems/logging.md)
6. **Tooling** — how to build and maintain the project:
   - [editor-tooling.md](tooling/editor-tooling.md)
   - [designer-preview.md](tooling/designer-preview.md) — see generated maps, rolled tables, and simulated runs
   - [testing.md](tooling/testing.md)
   - [serialization.md](tooling/serialization.md)
   - [validation.md](tooling/validation.md)
   - [repo-hygiene.md](tooling/repo-hygiene.md)
   - [agent-integration.md](tooling/agent-integration.md) — connect a coding agent to Unity (CLI / MCP)
   - [unity-and-dotnet.md](tooling/unity-and-dotnet.md) — pin the Editor, C# level & BCL limits, coexisting .NET projects
7. **Guides** — task-oriented walkthroughs:
   - [recipes.md](guides/recipes.md) — add content, add a mechanic, add a system, add a scope.
   - [anti-patterns.md](guides/anti-patterns.md) — what not to build.
8. **Onboarding** — start a game with an agent:
   - [game-design-doc.md](onboarding/game-design-doc.md) — write the GDD (the context)
   - [agent-setup.md](onboarding/agent-setup.md) — generate a project-tailored agent setup
9. **[glossary.md](glossary.md)** — shared vocabulary.
10. **Appendices:**
    - [appendix/core-types.md](appendix/core-types.md) — the canonical signatures of every shared type. Other pages restate types inline for readability; where they disagree, this file wins.
    - [appendix/tooling-research.md](appendix/tooling-research.md) — a background survey of the Unity content-tooling ecosystem, with sources. Throughout, it states the *survey's* opinions and recommendations (naming, folder layout, tooling, source-of-truth, and more); these are not this architecture's rules. Where the survey and the main docs differ, the main docs win.

## The six principles (short form)

1. **Content is an asset; a mechanic is a class.** The two growth paths are separate.
2. **Definitions are immutable data; state lives on plain-C# instances.**
3. **Compose small pieces; don't inherit a hierarchy.**
4. **Use commodity tools for commodity problems.** Build only the content model, the authoring tools, and a few small bounded pieces (event bus, save layer, input claim stack, logging wrapper) — never a framework.
5. **Seams over frameworks; the compiler enforces layers.**
6. **Explicit over magic.** No reflection-based DI, no hidden lookups.

## How to use this with an LLM

- Point the agent at **principles.md** and the relevant topic page before asking for code.
- The **recipes.md** page defines the exact steps for the common tasks; ask the agent to follow them.
- The **anti-patterns.md** page lists the specific things to refuse to build.
- When in doubt about placement, **assemblies-and-folders.md** answers "where does this file go."
- To give the agent a live feedback loop with the Editor, see **agent-integration.md**.
- Before writing code that Unity must compile, read **unity-and-dotnet.md** (Editor version, C# 9 limits, BCL gaps).
- To place a game on the architecture and pick its kits, read **game-shapes.md**; to start a game with an agent, see **onboarding/**.
