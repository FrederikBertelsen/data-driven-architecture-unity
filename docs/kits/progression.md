# Kit — Progression & unlocks

Tech trees, skill trees, unit unlocks, meta-progression — "make something available when requirements are met."

## Why

Roguelike/RPG/sim grid games gate content. It all reduces to the same model.

## Two scopes (same model, different save)

- **In-run** — resets each run (this run's upgrades, drafted cards, tech).
- **Meta** — persists across runs (unlocked units, permanent perks).

Same node model; only the **save scope** differs.

## Architecture

**Layers:** `Game.Core` + `Game.Definitions` (no Runtime bridge — selection UI queries `ProgressionState`).

### `Game.Core`

```csharp
public readonly struct NodeId
{
    public readonly string Value;
    public NodeId(string value) => Value = value;
}

public interface IProgressionContext   // what requirements read, and what TryUnlock mutates
{
    bool GetFlag(string key);          // shared FlagStore (core-types.md)
    bool HasItem(ItemId item, int qty);// containers.md
    int  Resource(ResourceId r);       // resources.md
    bool IsUnlocked(NodeId id);        // prerequisites
    bool TrySpend(IReadOnlyList<Cost> costs);   // atomic (resources.md)
    bool TryConsume(ItemId item, int qty);      // atomic (containers.md)
}

public interface IRequirement { bool IsMet(IProgressionContext ctx); }   // shared by nodes

public sealed class ProgressionState
{
    public bool IsUnlocked(NodeId id);
    public bool CanUnlock(NodeId id, IProgressionContext ctx);   // requirements met?
    public bool TryUnlock(NodeId id, IProgressionContext ctx);   // spends cost atomically + grants
}
```

### `Game.Definitions`

- `ProgressionNodeDefinition` (SO): id, **requirements**, **cost** ([resources.md](resources.md)), **grants**.
- **Requirements** are [`IRequirement`](#gamecore) (above) — a prerequisite-node check, a resource cost, a flag, or an `ICondition` adapted over `IProgressionContext`. See [content-model.md](../architecture/content-model.md), [objectives.md](objectives.md), [resources.md](resources.md).
- **Grants**: unlock a definition for use, add a stat modifier ([stats-and-modifiers.md](stats-and-modifiers.md)), set a flag, grant resources/items.

### Gating

A definition can declare `RequiresNode`; the selection/catalog queries `ProgressionState.IsUnlocked` before offering it.

## Composition

- **Requirements** = conditions + resources + flags (nothing new).
- **Grants** touch the catalog (make a unit/ability/item available), stats, flags, resources.
- **Meta save** stores unlocked nodes as an `ISaveable` section (key `"progression"`), separate from the run save; in-run unlocks save with the run (key `"progression-run"`); flags live in the shared `"flags"` section.
- **Objectives** ([objectives.md](objectives.md)) can be a requirement ("complete mission 3 → unlock").

## Not

- **Not a UI tree** — the view is separate (see [editor-tooling.md](../tooling/editor-tooling.md); a flat list with prerequisite dropdowns, not a graph editor).
- **Not a full XP/leveling system** — a level-up is just a node with a counter requirement.
- **Not global/static** — state belongs to the run or the profile.

## Test list

- `CanUnlock` true only when all requirements are met.
- `TryUnlock` spends cost atomically and applies grants.
- Prerequisite chains gate correctly (can't unlock a node whose parent is locked).
- Meta unlocks persist across a new run; in-run unlocks reset.
- `RequiresNode` hides gated definitions from selection.
