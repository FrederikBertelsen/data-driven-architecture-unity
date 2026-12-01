# Game Design Doc

The GDD is the **context** an agent needs to build the right game. Without it, the agent guesses — and picks the wrong kits. Write it **before** the [agent setup](agent-setup.md); that guide reads it.

Keep it short and concrete. It is not a pitch deck; it is the minimum an agent needs to place the game on the architecture and pick its kits.

## What it must capture

1. **Pitch** — one paragraph: what the game is.
2. **Genre & shape** — the [five axes](../architecture/game-shapes.md#the-five-shape-axes): time, space, actors, persistence, sim/present split. (This architecture targets **2D grid** games.)
3. **Kits in play** — from the [catalog](../kits/README.md): which kits this game adopts.
4. **Core loop** — what the player does, repeatedly.
5. **Content types** — the definitions this game will author (units, abilities, items, maps, statuses…).
6. **Scope & non-goals** — what is explicitly *not* being built (and any "wrong tool" flags: DOTS, multiplayer, physics).
7. **Conventions** — project name, namespace prefix, anything game-specific.

## Template

```markdown
# <Game> — Design Doc

## Pitch
<one paragraph>

## Shape
- Time:   turn-based | tick
- Space:  grid (this architecture's target)
- Actors: one avatar | few bespoke | many homogeneous
- Persistence: per-level | per-run | persistent world
- Sim/present split: sim in Game.Core | mostly Unity

## Kits
foundation (assumed): grid, stats, effects, random, turn, units
additional (this game): <containers, resources, objectives, progression, generation, spawners, world-interaction — the ones you need>

## Core loop
<the repeated player loop>

## Content types
<units, abilities, items, maps, statuses, ...>

## Scope / non-goals
<what is not built; any DOTS/multiplayer/physics flags>

## Conventions
<namespace, naming, anything specific>
```

## How it's used

- **Places the game** on the architecture (see [game-shapes.md](../architecture/game-shapes.md)).
- **Selects the kits** — only the ones listed are set up.
- **Feeds the [agent setup](agent-setup.md)**, which turns it into a project-tailored `AGENTS.md` and agents.

## Not

- **Not a full design bible** — enough to pick kits and guide an agent, no more.
- **Not static** — update it as the game changes; the agent setup re-derives from it.
