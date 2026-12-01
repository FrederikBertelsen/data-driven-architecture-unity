# Kit — Stats & modifiers

Numbers that get buffed: HP, attack, armor, move range. The most reused kit in the architecture.

## Why

The core content model has no stat math. Nearly every grid game needs it — stats that equipment, statuses, level-ups, and AI all feed into. The canonical model is in [appendix/core-types.md](../appendix/core-types.md).

## Architecture

**Layers:** `Game.Core` + `Game.Data` (no Runtime bridge — UI reads stat values).

### `Game.Core` — pure math, deterministic

```csharp
public readonly struct StatId
{
    public readonly string Value;
    public StatId(string value) => Value = value;
}

public enum StatOp { Flat, PercentAdd, PercentMul }

public readonly struct StatModifier
{
    public readonly StatId Stat;
    public readonly StatOp Op;
    public readonly int Value;      // Flat = absolute; Percent* = per-mille (1000 = +100%)
    public readonly object Source;  // the item/status that added it — so it can be removed

    public StatModifier(StatId stat, StatOp op, int value, object source)
    { Stat = stat; Op = op; Value = value; Source = source; }
}

public sealed class StatBlock
{
    public int  Get(StatId id);                  // recomputes only when dirty
    public void SetBase(StatId id, int value);
    public void AddModifier(in StatModifier m);
    public void RemoveBySource(object source);   // when a buff/item/status goes away
}
```

**The formula** (order-stable):
```
current = (base + Σ flat) × (1 + Σ percentAdd/1000) × Π (1 + percentMul/1000)
```

**Two deliberate choices:**
- **Integer / per-mille, not float** — determinism for replays and reproducible tests.
- **Dirty-flag caching** — `Get` is O(1) between mutations; modifiers are rare, reads constant.

### `Game.Data` — the content

- `StatDefinition` (SO): id, display name, default, min/max, icon.
- `StatSetDefinition` (SO): which stats an entity type has, with defaults.

### Derived stats (optional)

A stat computed from others (max HP from constitution). Model as a small dependency list evaluated in topological order with cycle detection — or skip it and set base values directly. **Optional**, not core.

## Composition

- `StatModifier`/`StatBlock` are the canonical stat model (in [appendix/core-types.md](../appendix/core-types.md)); the content model's earlier `IModifier`/`IStatBlock` placeholder is replaced by it.
- **Effects** ([effects-and-statuses.md](effects-and-statuses.md)) apply modifiers.
- **Statuses** add a modifier whose `Source` is the status instance → expiring the status removes it.
- **Equipment** ([containers.md](containers.md)) adds a modifier with `Source = the item`; unequipping removes it.
- **Units** ([units.md](units.md)) own a `StatBlock`.
- **Save** — a unit's `StatBlock` (base values + modifiers) is part of the unit and saves with it (key `"units"`).

One removal path for everything: `RemoveBySource`.

## Determinism

Integer/per-mille arithmetic only; recompute is a pure function of base + modifiers.

## Not

- **Not float-based** — breaks determinism (document the tradeoff if you want floats).
- **Not recomputed per query** — dirty-flag cache.
- **Not a `MonoBehaviour`, not static/global.**
- **Not GAS** — no gameplay-tag hierarchy, no attribute aggregator framework.

## Test list

- Flat/percentAdd/percentMul combine per the formula.
- Order independence of modifiers.
- `RemoveBySource` removes exactly the matching modifiers.
- Value recomputes on `AddModifier`/`RemoveBySource`; bounds, when present, come from `StatDefinition`.
- Dirty-flag: `Get` reflects the latest mutation, and is stable when nothing changes.
