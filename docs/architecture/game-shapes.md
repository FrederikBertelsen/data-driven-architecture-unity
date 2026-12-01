# Game Shapes

The core architecture is **genre-agnostic**. What varies between games is not the content model — it's the *shape of the simulation*. This page maps genres onto the architecture and shows which [kits](../kits/README.md) close the gaps.

## Which layers are genre-dependent

| Layer | Genre-dependent? | Where |
|---|---|---|
| **Content** — definitions, catalog, IDs, validation | No | [content-model.md](content-model.md) |
| **Composition** — effects, conditions, targeting, triggers | No | [content-model.md](content-model.md) |
| **Presentation** — scopes, UI, views | No | [runtime-composition.md](runtime-composition.md) |
| **Services** — save, input, audio, dialog | No | [systems/](../systems/) |
| **Space** — grid, coords, pathfinding, LOS | **Yes** | [grid kit](../kits/grid-and-spatial.md) |
| **State** — stats, units, containers, resources, objectives, progression | **Yes** | kits |
| **Time** — turns, phases, RNG | **Yes** | kits |

So generalization is **not** a rewrite of the core. It's adding **kits** for the state, time, and space layers — which is what makes a deckbuilder feel different from a colony sim.

## The five shape axes

Describe any game by these, then pick the kits it needs:

1. **Time** — real-time · fixed-tick · turn-based · idle/offline
2. **Space** — abstract · grid · continuous · graph (map nodes)
3. **Actors** — one avatar · few bespoke · many homogeneous
4. **Persistence** — per-level · per-run · persistent world
5. **Sim/present split** — does the sim live in `Game.Core` (sims, tactics) or mostly in Unity (action)?

This architecture targets **2D grid-based games**: `Space = grid`, `Time = turn or tick`, `Sim = Core`. The six [foundation kits](../kits/README.md#catalog) define that target. Non-grid games can still use the **content model + core** on their own — *content-model only*.

## Genre-fit matrix

The foundation is assumed for the grid rows. The two marked **content-model only** use the core without the grid foundation. Dependencies resolve per [rule 2](../kits/README.md#the-rules): selecting an optional kit brings its noted dependencies (e.g. progression → resources/containers; spawners → generation; world-interaction → units/grid/turn/objectives).

| Genre | Foundation + these kits | Fit today |
|---|---|---|
| **Tactics / SRPG** | foundation only | ✅ best-supported |
| **Roguelike / roguelite** | + generation, progression | ✅ |
| **RPG / ARPG** | + containers, objectives, progression, world-interaction | ✅ |
| **Sim / colony / management** | + resources, generation | ✅ |
| **Tower defense** | + spawners, resources, progression | ✅ |
| **Survival / crafting** | + containers, resources, generation | ✅ |
| **Deckbuilder / auto-battler** | + containers, progression | ✅ |
| **Puzzle** | foundation only (levels-as-data) | ✅ |
| **Visual novel / narrative** *(content-model only)* | dialog ([system](../systems/dialog.md)) + localization (package) | ✅ core only |
| **Platformer / action** *(content-model only)* | sim is Unity-side | ✅ core only |

> **Generation + spawners:** [generation](../kits/generation.md) can output spawn placements *for* [spawners](../kits/spawners-and-waves.md), but that handoff is optional — a game can generate terrain and place units itself.

## Shapes this architecture does not take

Documented so an agent can flag them early, rather than forcing a bad fit:

- **Thousands of simultaneously simulated entities / bullet-hell** (e.g. Vampire Survivors). The plain-C# `Game.Core` sim won't hit the performance of **DOTS / ECS**. The content model still applies, but the *runtime* should be DOTS. **Recommend DOTS.**
- **Authoritative multiplayer / netcode.** Not covered. It changes the runtime and time model materially (authority, replication, prediction, rollback, fully deterministic floats). A dedicated layer, not a kit. **Out of scope.**
- **Physics-heavy games.** This is for grid math, not continuous physics/colliders. **Out of scope.**

## How to use this page

1. Place your game on the five axes.
2. Read the matching row in the genre matrix.
3. Adopt the [kits](../kits/README.md) listed — the foundation, plus any optional kits the genre needs.
