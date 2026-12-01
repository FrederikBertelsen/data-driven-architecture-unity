# Kit — Containers & inventory

One abstraction for everything that holds items: unit inventory, equipment, loot piles, stockpiles.

## Why

Grid games have items everywhere — on units, in chests and loot piles on tiles, in stockpiles, in equipment slots. Rather than a bespoke "inventory system," model **one abstraction** and reuse it.

## Architecture

**Layers:** `Game.Core` + `Game.Definitions` (no Runtime bridge — the view reads `Container` events).

### `Game.Core` — the container model

```csharp
public readonly struct ItemId { public readonly string Value; public ItemId(string value) => Value = value; }
public readonly struct StackId { public readonly int Value; public StackId(int value) => Value = value; }   // per-stack identity
public readonly struct ItemStack
{
    public readonly ItemId  Item;
    public readonly StackId Id;
    public readonly int     Quantity;
    public ItemStack(ItemId item, StackId id, int quantity) { Item = item; Id = id; Quantity = quantity; }
}

public sealed class Container
{
    public IReadOnlyList<ItemStack> Stacks { get; }
    public int  Add(ItemId item, int qty);              // returns actually-added (capacity/stack limits)
    public int  Remove(ItemId item, int qty);
    public int  Count(ItemId item);
    public bool Has(ItemId item, int qty);
    public bool TransferTo(Container dst, ItemId item, int qty);   // false if it can't fit
}
```

**Capacity model** is a rule per container: **slots** (bounded count) · **weight/volume** · **unbounded**. **Slot-based** containers (equipment) additionally expose fixed typed slots (`SlotId → ItemStack?`).

### `Game.Definitions`

- `ItemDefinition` (SO): id, name, icon, **stack limit**, tags/category.
- `ContainerDefinition` (SO): capacity model, allowed categories, stacking rule.

### One abstraction, many uses

| Use | Container |
|---|---|
| Unit inventory | slots, category-restricted |
| Equipment | **fixed typed slots** |
| Loot pile / chest | world container, attached to a `Coord` |
| Stockpile (colony) | large/unbounded, category-filtered |
| Deck / hand / discard | named containers |
| Shop stock | container + a price rule |

## Composition

- A **unit** ([units.md](units.md)) holds inventory containers.
- **Effects** ([effects-and-statuses.md](effects-and-statuses.md)) add/remove items: `GiveItemEffect`, `ConsumeItemEffect`.
- **Conditions** query them: `HasItem(id, qty)`.
- **Objectives** ([objectives.md](objectives.md)) track counts; **UI** renders stacks; **save** serializes contents as an `ISaveable` section — one per store you persist (the unit inventory example uses key `"inventory"`).
- **Equipment ties stats + statuses + containers together:** equipping adds a `StatModifier` ([stats-and-modifiers.md](stats-and-modifiers.md)) with `Source = stack.Id` (so two identical items are distinguishable); unequipping removes it by that source.

## Events

`ItemAdded` / `ItemRemoved` / `ContainerChanged` — consumed by UI, objectives, and other listeners.

## Not

- **Not a UI inventory framework** — just the model; the view is separate.
- **Not one class per item** — `ItemDefinition` + tags.
- **Not global/static** — containers belong to units or tiles.
- **Not per-frame** — event-driven.

## Test list

- Add respects stack limit and capacity (returns the actually-added count).
- Remove/Count/Has exactness.
- Transfer moves between containers atomically.
- Category restrictions reject disallowed items.
- Equipment add/remove toggles the linked stat modifier.
