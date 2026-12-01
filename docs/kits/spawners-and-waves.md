# Kit — Spawners & waves

Spawning units over time or by trigger — the piece that turns a generated map into a populated one.

## Why

TD, arena, and roguelike grid games spawn units on a schedule or in response to events.

## The four W's

Every spawn is **what × where × when × how many** — model it once, configure per game.

## Architecture

**Layers:** `Game.Core` + `Game.Definitions` (no Runtime bridge — spawns go through the unit registry).

### `Game.Core`

```csharp
public enum SpawnTrigger { OnStart, OnWaveCleared, OnTimer, OnEvent }

public readonly struct SpawnEntry
{
    public readonly UnitDefinitionRef Unit;   // reference to a UnitDefinition (units.md)
    public readonly int Count;
    public readonly int DelayTurns;
    public SpawnEntry(UnitDefinitionRef unit, int count, int delayTurns = 0)
    { Unit = unit; Count = count; DelayTurns = delayTurns; }
}

public struct SpawnZone { /* a coord, a set of coords, an edge, or a region */ }

public sealed class WaveState                 // runtime wave (the content is a WaveDefinition SO)
{
    public IReadOnlyList<SpawnEntry> Entries;
    public SpawnTrigger Trigger;
    public SpawnZone Zone;
}

public sealed class SpawnContext              // what a spawner mutates
{
    public int Round;
    public UnitId Spawn(UnitDefinitionRef unit, Coord at);   // via the unit registry
}

public sealed class Spawner { public void Tick(SpawnContext ctx); }   // called by turn/phase or the tick loop
```

### `Game.Definitions`

- `SpawnerDefinition` (SO): waves, trigger, zone, difficulty scaling.
- `WaveDefinition` (SO): the content for a `WaveState` — entries (table + count + timing).
- `SpawnTable` (SO): wraps a `WeightedTable<UnitDefinition>` ([generation.md](generation.md)).

**Difficulty scaling** — waves parameterized by round/progression ([progression.md](progression.md)): more units, stronger variants.

## Composition

- **Where** comes from generation ([generation.md](generation.md)) or authored zones ([grid-and-spatial.md](grid-and-spatial.md)).
- **What** rolls a weighted table ([generation.md](generation.md)) with the RNG stream ([random.md](random.md)).
- **When** is driven by turn/phase ([turn-and-phase.md](turn-and-phase.md)) or the tick loop.
- **Instantiates** units via the registry ([units.md](units.md)); "wave cleared" fires to objectives ([objectives.md](objectives.md)).
- **Save** — mid-run `WaveState` (round, remaining entries) saves as an `ISaveable` section (key `"spawners"`). See [systems/save.md](../systems/save.md).

**Two flavours, same machinery:** authored waves (TD) and procedural encounters (roguelike) are both "spawn *n* of *X* at *Y* when *Z*."

## Determinism

Spawns are seeded — selection rolls the `Encounters` stream ([random.md](random.md)), so the same seed and round produce the same spawns. Iterate entries in list order.

## Not

- **Not a UI** — the view is separate.
- **Not non-deterministic** — seeded ([random.md](random.md)).
- **Not a separate timer system** — it rides the turn/tick flow.

## Test list

- A wave spawns the configured count at the configured positions.
- Triggers fire at the right time (`OnStart`, `OnWaveCleared`, `OnTimer`, `OnEvent`).
- Difficulty scaling increases count/strength per round.
- Same seed → identical spawn sequence.
- "Wave cleared" event fires when the wave's units are all dead.
