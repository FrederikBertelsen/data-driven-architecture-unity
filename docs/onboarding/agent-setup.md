# Agent Setup

A procedure that turns a [game design doc](game-design-doc.md) + this architecture into a **project-tailored agent setup**, generated **in the game project**.

Do this once when starting a game, and re-run it when the game's shape changes.

## Why generate, not ship a fixed `AGENTS.md`

Agent config must be **project-specific**: which kits are in play, the project's conventions, where the docs live. A fixed file would be weak and drift. So this is a **procedure** that generates a tailored one.

## Inputs
- The **GDD** ([game-design-doc.md](game-design-doc.md)) — genre, shape, kits, conventions.
- This architecture's docs — the source of truth the generated files *point to*.

## Outputs (written into the game project)

1. **`AGENTS.md`** — a thin **router**.
2. **`builder`** and **`reviewer`** agent configs.
3. A **skill** only if a procedure repeats (e.g. "scaffold from new-game-setup", "add a kit").

## The procedure

1. **Read the GDD.** Extract the shape, the kits, the conventions.
2. **Write `AGENTS.md`** from the template below — fill the kit list and conventions, and link the architecture docs. **Point, never copy.**
3. **Write the agents** (adapt to your tool; OpenCode example below).
4. **Optionally, write a skill** for any repeated multi-step task.
5. **Validate:** the `reviewer` agent should be able to name the boundaries and anti-patterns from `AGENTS.md` alone.

## `AGENTS.md` template

```markdown
# AGENTS.md

This project follows the **data-driven Unity architecture**.
Docs: <path or URL to the architecture docs>.

## Read first
- principles.md, then the page for the task.
- Recipes: guides/recipes.md · Anti-patterns: guides/anti-patterns.md.
- Unity C# level & BCL limits: tooling/unity-and-dotnet.md.

## Rules
The rules in **principles.md** are non-negotiable — read it and treat it as the source of truth (not repeated here, to avoid drift). In one line: asmdef boundaries (Game.Core has no UnityEngine; Editor is a leaf); definitions immutable, state on plain-C# instances; determinism (integer math, seeded RNG, stable ordering); no DI container, no reflection wiring, no graph editors.

## This game
- Shape: <time/space/actors/persistence/sim-split>
- Kits in play: <list from the GDD>
- Conventions: <namespace, naming>

## Workflow
- Implement per the kit spec; write the kit's test list.
- Run `dotnet test Tests/Core.Tests` before committing.
- Unity is the compile gate — run `unity recompile` (see unity-and-dotnet.md).
- Review against anti-patterns + the kit "Not" sections.
```

## The agents

**`reviewer`** — the one that earns its keep. It checks a diff against the architecture:

```jsonc
// opencode.jsonc  (adapt to your tool's schema)
{
  "agents": {
    "reviewer": {
      "description": "Review changes against the architecture",
      "mode": "subagent",
      "system": "Check the diff against AGENTS.md and the architecture docs: asmdef boundaries (Game.Core has no UnityEngine; Editor is a leaf), the anti-patterns list, each adopted kit's 'Not' section, determinism, and the Unity C# level. Report only real breaches."
    }
  }
}
```

**`builder`** — implements per the docs:

```jsonc
{
  "agents": {
    "builder": {
      "description": "Implement a feature per the architecture",
      "mode": "subagent",
      "system": "Read AGENTS.md and the relevant doc page first. Follow the recipes. Keep to the adopted kits; don't build frameworks."
    }
  }
}
```

## Guardrails

- **`AGENTS.md` stays thin** — it points at the docs; the docs hold the detail. Duplicating them drifts.
- **The generator stays simple** — LLM-written tooling is the bug-prone kind (see [editor-tooling.md](../tooling/editor-tooling.md)).
- **Re-derive when the shape changes** — a new kit means a new line in `AGENTS.md`.

## Packaging as a skill

This guide is written to be run by an agent. Package it as a skill (e.g. `create-game-agent-setup`) that reads the GDD and writes the outputs above, so a new project is one command.
