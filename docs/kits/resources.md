# Kit — Resources & economy

Fungible pools (gold, mana, energy) with costs and per-turn income.

## Why

TD, colony, sim, and strategy grid games run on **fungible pools** — a different shape from item containers.

## Resources vs items — keep them separate

| | **Resources** (this kit) | **Containers** ([containers.md](containers.md)) |
|---|---|---|
| Nature | fungible **numbers** | discrete **stacks** |
| Example | `gold: 340`, `mana: 12` | `[Potion ×3, Key ×1]` |
| Capacity | optional max | slots / weight |
| Operations | add / spend / afford | add / remove / transfer / category |

They look similar but fungible-vs-discrete drives different operations. Keep them distinct.

## Architecture

**Layers:** `Game.Core` + `Game.Definitions` (no Runtime bridge — UI reads pool events).

### `Game.Core`

```csharp
public readonly struct ResourceId { public readonly string Value; public ResourceId(string value) => Value = value; }
public readonly struct Cost
{
    public readonly ResourceId Resource;
    public readonly int Amount;
    public Cost(ResourceId resource, int amount) { Resource = resource; Amount = amount; }
}

public sealed class ResourcePool
{
    public int  Get(ResourceId r);
    public void Add(ResourceId r, int amount);           // clamps at the definition's max, if any
    public void Apply(Flow flow);                        // apply per-turn income/cost
    public bool CanAfford(IReadOnlyList<Cost> costs);
    public bool TrySpend(IReadOnlyList<Cost> costs);     // atomic: all-or-nothing
}

public readonly struct Flow
{
    public readonly ResourceId Resource;
    public readonly int PerTurn;
    public Flow(ResourceId resource, int perTurn) { Resource = resource; PerTurn = perTurn; }
}
```

### `Game.Definitions`

- `ResourceDefinition` (SO): id, name, icon, start amount, optional max.
- `Cost` lists on ability / building / upgrade definitions.

### Ownership

A `ResourcePool` is owned by *whatever*: a unit (mana), a faction (gold), or the player (meta currency). Same type, different owner.

## Composition

- **Abilities** carry a `Cost` → checked before cast (`CanAfford`), spent on cast.
- **Turn phases** ([turn-and-phase.md](turn-and-phase.md)) apply `Flow`s: `+2 gold/turn`, `−1 food/turn`.
- **Effects** grant/spend resources.
- **Objectives** ([objectives.md](objectives.md)) track thresholds ("bank 500 gold").
- **Save** serializes pools as an `ISaveable` section (key `"resources"`). Events: `ResourceChanged`.

## Not

- **Not an economy simulation** (no supply/demand, no markets) — just pools, costs, and flows.
- **Not a UI** — the view is separate.
- **Not global/static** — pools belong to an owner.

## Test list

- `CanAfford` true/false at the boundary.
- `TrySpend` is atomic (all-or-nothing; no partial spend on failure).
- `Add` clamps at max where a max exists.
- `Flow` applied on the phase produces the expected delta.
- Ability cast spends the cost exactly once.
