# Kit — Units & registry

"Things on tiles": a runtime unit with stats, statuses, and a position — and a registry that answers "who exists, where, and on which side."

## Why

The architecture has definitions→instances, but no concrete runtime *unit*, and nothing that tracks who exists. This generalizes the game-specific unit of a tactics game and removes its baked-in assumptions.

## The split that matters

| | **`Unit`** (sim) | **`UnitView`** (presentation) |
|---|---|---|
| Where | `Game.Core` — plain C# | `Game.Runtime` — `MonoBehaviour` |
| Owns | id, stats, statuses, position, facing, faction | sprite, animation, prefab |
| Truth | **the sim is the source of truth** | renders what the sim says |

Units are **never MonoBehaviours**; the scene is a *view* of the registry, not the registry itself.

## Architecture

**Layers:** `Game.Core` + `Game.Definitions` + `Game.Runtime`.

### `Game.Core`

```csharp
public readonly struct UnitId { public readonly int Value; public UnitId(int value) => Value = value; }     // stable identity
public readonly struct FactionId { public readonly string Value; public FactionId(string value) => Value = value; }
public readonly struct UnitDefinitionRef { public readonly string Value; public UnitDefinitionRef(string value) => Value = value; }

public sealed class Unit
{
    public UnitId Id;
    public UnitDefinitionRef Definition;   // reference to a UnitDefinition asset (Game.Definitions)
    public FactionId Faction;
    public Coord Position { get; private set; }    // only MoveTo changes it
    public Direction Facing { get; private set; }  // only MoveTo/Face change it
    public StatBlock Stats;           // stats-and-modifiers
    public StatusContainer Statuses;  // effects-and-statuses
    public bool IsAlive;
    public List<UnitId> Attachments;  // parts/modules/equipment (optional)

    internal void MoveTo(Coord to, Direction facing) { Position = to; Facing = facing; }
    internal void Face(Direction facing) => Facing = facing;
}

public sealed class UnitRegistry
{
    public Unit Spawn(UnitDefinitionRef def, FactionId faction, Coord at);   // create + place
    public void Despawn(UnitId id);                                          // remove + clear occupancy
    public bool TryMove(UnitId id, Coord to);                                // move + update occupancy + face the move direction
    public void Face(UnitId id, Direction dir);                              // turn in place
    public Unit Get(UnitId id);
    public Unit At(Coord c);                       // via the occupancy index
    public IEnumerable<Unit> AliveOf(FactionId faction);
    public IEnumerable<Unit> All();
}
```

**The registry is the single authority for position and facing.** The Runtime `TilemapReader` builds the Core `GridMap` + `OccupancyGrid` ([grid-and-spatial.md](grid-and-spatial.md)) at load and hands them to `UnitRegistry`, which owns both. `Unit.Position`/`Unit.Facing` are private-set and change only through `Unit.MoveTo`/`Unit.Face` — internal to Core, called by the registry (and by spatial/world effects through their context extensions, never directly). Definitions and Runtime never touch them. Facing is what [world-interaction](world-interaction.md) uses for `OnInteract`.

### `Game.Definitions`

- `UnitDefinition` (SO): name, base stats, abilities, sprite, tags, default faction.
- `FactionDefinition` (SO, optional): player/enemy/neutral or arbitrary sides.
- `PartDefinition` / `ModuleDefinition` (SO, optional): attachable pieces.

### `Game.Runtime`

- `UnitView` — subscribes to `UnitSpawned` / `UnitMoved` / `UnitFaced` / `UnitDamaged` / `UnitDied` and updates a sprite/prefab. **One-way.**

## Composition

- `StatBlock` ([stats-and-modifiers.md](stats-and-modifiers.md)), `StatusContainer` ([effects-and-statuses.md](effects-and-statuses.md)), and `Position`/`Facing` ([grid-and-spatial.md](grid-and-spatial.md)) all live on the unit.
- **Abilities** are the composition primitives from the [content model](../architecture/content-model.md), attached via the definition.
- **Containers** ([containers.md](containers.md)) and **resource pools** ([resources.md](resources.md)) attach to a unit (keyed by `UnitId`) when those kits are adopted — they are not fields on `Unit` itself.
- **Turn manager** ([turn-and-phase.md](turn-and-phase.md)) iterates the registry; **targeting** resolves to units; **effects** act via `IEffectContext`.
- **Save** — the map/encounter scope's `MapState` service implements `ISaveable` (key `"units"`): each unit's id, definition ref, faction, position, facing, stats, statuses, alive, attachments. Its sibling `"occupancy"` section (see [grid-and-spatial.md](grid-and-spatial.md)) stores only cell→`UnitId`; unit contents live here. See [systems/save.md](../systems/save.md).

## Lifecycle & identity

- **Stable `UnitId`** — used by RNG streams, events, turn order, and save. Assigned by `UnitRegistry.Spawn`, never reused.
- Spawn (`UnitRegistry.Spawn`) → `UnitSpawned`; move → `UnitMoved`; turn in place (`UnitRegistry.Face`) → `UnitFaced`; death → `UnitDied`; despawn (`UnitRegistry.Despawn`) — these are **bus events** ([events.md](../architecture/events.md)); the sim event log is separate ([turn-and-phase.md](turn-and-phase.md)).
- **Registry iteration order is stable** (insertion/id order) — determinism.
- **Factions are data** — not baked into grid cells.

## Determinism

`UnitId` is stable and never reused. The registry iterates in insertion/id order, so any system that walks units (turn order, targeting, spawning) is reproducible.

## Not

- **Not an ECS.** Fine for tens to low hundreds of units; thousands → **DOTS** (see [game-shapes.md](../architecture/game-shapes.md#shapes-this-architecture-does-not-take)).
- **Not MonoBehaviours for sim units** — the view is separate.
- **Not one class per unit type** — `UnitDefinition` + composition.
- **Not the scene as the source of truth** — the registry is.

## Test list

- Spawn/despawn updates the registry; `At(coord)` reflects occupancy.
- `TryMove` updates the unit's position, facing, and the occupancy index, and rejects blocked or occupied targets; `Face` turns in place.
- `AliveOf(faction)` filters correctly.
- Death removes from `AliveOf` and fires `UnitDied`.
- Stable iteration order across calls.
- Attachments (parts) contribute their stats/abilities.
