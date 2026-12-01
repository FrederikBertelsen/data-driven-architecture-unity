# Kit — Turn & phase flow

Who acts, when, in what order — and how the sim advances in discrete steps.

## Why

The core architecture ticks every frame (`ScopeStack` + `ITickable`), which is the wrong shape for "one actor acts at a time." Turn-based grid games need an explicit turn/phase model.

## Two shapes, one model

- **Turn-based** (most grid games): ordered actors, one acts at a time.
- **Round/tick-based** (auto-battler, sim, TD): every actor acts each round, in a deterministic order.

Same primitives; a different `ITurnOrder`.

## The key pattern: the sim emits an event log

> **The sim advances in discrete steps and returns a list of events; the view plays them back.**

```
TurnManager.Step(command) → [ Moved(unit, from, to), Damaged(unit, 7), Died(unit), StatusApplied(unit, Poison) ]
```

The view animates those events, then tells the sim "continue." The sim never waits on Unity, never uses coroutines for logic, and the event log *is* the replay (with [random.md](random.md)'s seed).

## Architecture

**Layers:** `Game.Core` only (no `Game.Definitions` or Runtime — order models are code; the view plays the event log).

### `Game.Core`

```csharp
public enum TurnPhase { RoundStart, ActorStart, ActorAct, ActorEnd, RoundEnd }

public interface ICommand { }                     // a battle intent: Attack, UseItem, EndTurn, …

public enum SimEventKind { Spawned, Moved, Damaged, Died, StatusApplied }

public readonly struct SimEvent                   // one entry in the event log
{
    public readonly SimEventKind Kind;
    public readonly UnitId Actor;
    public readonly UnitId Target;                // 0 when N/A
    public readonly Coord  From, To;              // Spawned / Moved
    public readonly int    Amount;                // Damaged
    public readonly StatusId Status;              // StatusApplied
    public readonly int    Stacks, Duration;      // StatusApplied
    public readonly UnitDefinitionRef Spawned;    // Spawned

    public SimEvent(SimEventKind kind, UnitId actor, UnitId target, Coord from, Coord to, int amount,
                    StatusId status, int stacks, int duration, UnitDefinitionRef spawned)
    {
        Kind = kind; Actor = actor; Target = target; From = from; To = to;
        Amount = amount; Status = status; Stacks = stacks; Duration = duration; Spawned = spawned;
    }

    // Per-kind helpers keep call sites readable, e.g.:
    public static SimEvent Moved(UnitId actor, Coord from, Coord to) =>
        new(SimEventKind.Moved, actor, default, from, to, 0, default, 0, 0, default);
}

public readonly struct ActorView
{
    public readonly UnitId Id;
    public readonly FactionId Faction;
    public readonly int Speed;
    public ActorView(UnitId id, FactionId faction, int speed) { Id = id; Faction = faction; Speed = speed; }
}

public interface ITurnOrder
{
    IEnumerable<UnitId> Order(IReadOnlyList<ActorView> actors);   // deterministic; can read Speed
}

public sealed class TurnManager
{
    public UnitId Current { get; }
    public TurnPhase Phase { get; }
    public IReadOnlyList<SimEvent> Step(ICommand command);    // advance one actor's action
    public void BeginRound();
}
```
(`UnitId` is defined in [units.md](units.md).)

**Order models** (`ITurnOrder`): `RoundRobin` · `Initiative` (by a speed stat, tie-break by id) · `Phase` (all players, then all enemies) · `SpeedMeter` (charge-time / CTB).

**Phases within a turn** — the five `TurnPhase` values are fixed; a game decides which it acts on (`Start → Move → Action → End`, or a single `ActorAct`).

**`SimEvent`** — the sim's ordered output (`SimEventKind`): `Spawned`, `Moved`, `Damaged`, `Died`, `StatusApplied`. The view plays them back; tests assert on them.

**Two vocabularies, deliberately.** The **event log** (`SimEvent`) is the sim's output. The **bus events** ([events.md](../architecture/events.md) — `UnitSpawned`, `UnitMoved`, `UnitFaced`, `UnitDamaged`, `UnitDied`, `ItemPickedUp`, `ResourceChanged` from the optional resources kit) are cross-cutting signals systems publish for UI, objectives, and audio. A system translates one to the other (a `Moved` sim event → a `UnitMoved` bus event). The foundation event log stays free of optional-kit types.

## Composition

- **Statuses** ([effects-and-statuses.md](effects-and-statuses.md)) tick on `RoundStart`/`ActorStart`/`ActorEnd`/`RoundEnd` — the turn manager *fires* those phases.
- **Cooldowns/timers** decrement on the same phases.
- **AI** decides the `ICommand` for the current actor.
- **Input** (the input system, [systems/input.md](../systems/input.md)) produces the player's battle `ICommand` (`Attack`, `UseItem`, `EndTurn`, …). Map movement/interaction commands belong to the [world-interaction kit](world-interaction.md).

## Determinism

- Order is **stable**; initiative ties break by id, never by dictionary order.
- **Replay = the seed + the command stream** ([random.md](random.md)). The event log is the sim's output, re-derived by replaying — not a separately stored format.

## How it sits with `ScopeStack`

The `ScopeStack`/`ITickable` loop still drives the **view** and the turn manager's *driver* — but the sim advances only in discrete `Step()` calls, not per frame. Real-time games skip this kit and use the tick loop directly.

## Not

- **Not coroutines/async for logic** — the sim is synchronous; the view awaits animation.
- **Not per-frame** — turns/rounds are the unit.
- **Not one hardcoded model** — `ITurnOrder` covers turn-based *and* tick-based.
- **Not coupled to presentation** — the sim emits events; the view animates.

## Test list

- Each `ITurnOrder` produces the expected, stable sequence.
- Initiative tie-breaks deterministically.
- Phase events fire in order (`RoundStart → ActorStart → ActorAct → ActorEnd → RoundEnd`).
- `Step` returns the expected events for a move, an attack, a death.
- Replay: same seed + same commands → identical event log.
