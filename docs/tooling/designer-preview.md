# Designer preview & simulation

Content is data, and data is invisible. Preview tooling is the content author's feedback loop: see what a generator produces, whether a table is balanced, how a status reads — **without running the game**.

## The enabler

`Game.Core` is **Unity-free and deterministic** (see [kits/random.md](../kits/random.md) and [principles.md](../principles.md)), so you can run the **real sim, headless, inside the editor**. A preview is just: take the definitions → run the actual Core code → render the result. No game build, no drift from runtime.

## Three kinds of preview

1. **Single outcome** — one result: one map for a seed, one stat block, one effect summary.
2. **Statistical** — roll **N** times and show the distribution (tables, generators). *Where bad balance is caught.*
3. **Simulated runs** — run the sim many times (AI-vs-AI) and report metrics.

## Per kit

| Kit | Preview |
|---|---|
| [grid-and-spatial](../kits/grid-and-spatial.md) | the Tilemap *is* the view; add a **walkability / LOS overlay** toggle |
| [generation](../kits/generation.md) | **"Generate preview"** (render a map) + validation result; **roll N** for a distribution |
| [containers](../kits/containers.md) | stack contents + capacity/slot usage (loot-table distributions live with [generation](../kits/generation.md)) |
| [effects-and-statuses](../kits/effects-and-statuses.md) | **plain-English summary** ("on actor start: 2×stacks damage; 3 turns; stacks to 5") + apply-to-dummy |
| [stats-and-modifiers](../kits/stats-and-modifiers.md) | computed value **+ modifier breakdown** (`base 10 +5 (item) ×1.2 (buff) = 18`) |
| [spawners-and-waves](../kits/spawners-and-waves.md) | text timeline ("round 1: 5 goblins; round 2: 8…") |
| [objectives](../kits/objectives.md) | objective list + current progress / flag state |
| [resources](../kits/resources.md) | pool values and per-turn `Flow` deltas |
| [progression](../kits/progression.md) | **read-only** outline/list (not an editor) + reachability check |
| [world-interaction](../kits/world-interaction.md) | a **trigger overlay** (cells → trigger kind) + "simulate one step from (cell, facing)" → which page fires and the queued intents |
| [turn-and-phase](../kits/turn-and-phase.md) | simulate a round, print the **event log** |
| whole sim | **headless AI-vs-AI run** → win rates, average length, resource curves |

## Principles (same as [editor-tooling.md](editor-tooling.md) — stay lean)

- **Read-only, non-destructive** — no asset writes (no Play-mode baking, no churn).
- **Cheap** — a button + a text/log render, or a simple Tilemap paint. Not an interactive tool.
- **Reuse Core** — call the real sim code, never a re-implementation (or it drifts).
- **Editor-only** for the heavy ones; a light version can live in a runtime debug overlay.

## Shape

Most previews are **menu commands or a button on the content studio** that run Core and print a report:

```csharp
[MenuItem("Game/Preview/Generate Map (seed 12345)")]
private static void PreviewMap()
{
    var ctx = new GenerationPipeline(def.Steps).Run(seed: 12345);
    Debug.Log(MapReport.Render(ctx));          // text grid + validation result
}
```

The **statistical** ones roll N and print a histogram; the **simulated** ones run the Core sim in a loop and print metrics — exactly the headless harness shape ([testing.md](testing.md)).

## Not

- **Not a full simulator UI** — metrics and previews, not a game.
- **Not asset-mutating** — preview never writes.
- **Not bespoke rendering** where text or a Tilemap will do.
