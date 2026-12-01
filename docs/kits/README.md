# Kits

**Kits** are composable **building blocks** for the state, time, and space layers that [game-shapes.md](../architecture/game-shapes.md) identifies as genre-specific. For a grid game the six **foundation** kits are the baseline; **optional** kits are added per genre. The core architecture ([content model](../architecture/content-model.md), [composition primitives](../architecture/content-model.md#composition-variety-without-new-classes), [scopes](../architecture/runtime-composition.md), [services](../systems/)) is the same for every game.

## The rules

1. **The grid target has a foundation.** The **content model + core** ([content-model](../architecture/content-model.md), [runtime-composition](../architecture/runtime-composition.md), [systems](../systems/)) are reusable for any game. A **2D grid game** adds the six **foundation** kits below. A game that uses only the core is *content-model only* — see [game-shapes.md](../architecture/game-shapes.md).
2. **Kits compose; adopt what you use.** Foundation kits reference each other and are adopted together. **Optional** kits may build on the foundation and on each other (e.g. progression references resources/containers; spawners use generation tables; world-interaction references units/grid/turn) — each kit page notes its dependencies. Where a kit references another's type, it's a plain type (`Coord`, `ItemId`, `ResourceId`) you can reuse.
3. **Thin.** A kit is a handful of `Game.Core` interfaces plus whatever `Game.Definitions`/`Game.Runtime` it needs — **never a framework**.
4. **Layered.** Every kit splits the same way as the rest of the architecture:
   - **`Game.Core`** — pure C#, no Unity, deterministic, testable headless.
   - **`Game.Definitions`** — ScriptableObject definitions (the content).
   - **`Game.Runtime`** — the Unity bridge (views, adapters).
5. **Deterministic** where order or randomness matters — state it.
6. **Documented by what it is *not*.** Every kit page has a **"Not"** section, so it doesn't grow into a framework.

## Catalog

| Kit | Adds | Tier |
|---|---|---|
| [grid-and-spatial.md](grid-and-spatial.md) | coords, terrain, occupancy, pathfinding, LOS, shapes, AoE | **foundation** |
| [stats-and-modifiers.md](stats-and-modifiers.md) | stat blocks, modifier stack | **foundation** |
| [effects-and-statuses.md](effects-and-statuses.md) | durations, ticks, stacking, magnitudes | **foundation** |
| [random.md](random.md) | seeded, stream-separated RNG | **foundation** |
| [turn-and-phase.md](turn-and-phase.md) | turn order, phases, event log | **foundation** |
| [units.md](units.md) | runtime units + registry | **foundation** |
| [containers.md](containers.md) | item containers, inventory, equipment | optional |
| [resources.md](resources.md) | resource pools, costs, flows | optional |
| [objectives.md](objectives.md) | goals, quests, win/lose, flags | optional |
| [progression.md](progression.md) | unlocks, tech/skill gates | optional |
| [generation.md](generation.md) | weighted tables, generator pipelines | optional |
| [spawners-and-waves.md](spawners-and-waves.md) | spawning over time/triggers | optional |
| [world-interaction.md](world-interaction.md) | interaction triggers, map/NPC events, pages | optional |

**Foundation** kits are the baseline that defines the 2D-grid target; **optional** kits are added as a genre needs them. The genre rows in [game-shapes.md](../architecture/game-shapes.md) list the kits *on top of the foundation* — the single source for the genre mapping.

## Page template

Every kit page **covers** this shape, with a section where the kit has one:

1. **Why** — the gap it fills, for grid games.
2. **Architecture** — the layers the kit has: `Game.Core` types · `Game.Definitions` content · `Game.Runtime` bridge (some kits have no `Definitions` or no `Runtime` and say so).
3. **Composition** — how it plugs into the other kits.
4. **Determinism** — the ordering/seed rules (where relevant).
5. **Not** — what it deliberately doesn't do.
6. **Test list** — the cases to write.

Shared types are collected in [appendix/core-types.md](../appendix/core-types.md).

## Adopting a kit

1. Read the kit page and its **"Not"** section.
2. Add the `Game.Core` interfaces (no Unity).
3. Add the `Game.Definitions` definitions and author content.
4. Add the `Game.Runtime` bridge if it needs a view.
5. Write the tests from the test list — most run headless.
6. See [guides/recipes.md](../guides/recipes.md) for the "add a system" steps.

## Editor tooling & preview

Kits need authoring UX and a way to *see* the outcome. Both are deliberately lean — see [editor-tooling.md](../tooling/editor-tooling.md) and [designer-preview.md](../tooling/designer-preview.md).
