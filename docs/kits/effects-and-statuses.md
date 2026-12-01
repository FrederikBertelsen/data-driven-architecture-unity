# Kit — Effects & statuses

Instant actions (effects) and persistent, ticking things (statuses): poison, shields, buffs, stuns.

## Why

The composition primitives (`IEffect`, `ICondition`, `ITargeting`, `ITrigger`) exist but are **instant-only**. Grid games need persistence: durations, periodic ticks, stacking, and magnitudes computed from stats instead of hardcoded ints.

## Two concepts, not one

- **Effect** — an *instant* action applied now (damage, heal, move, apply-status). **Already exists** as `IEffect`.
- **Status** — a *persistent* thing on a unit: a duration, optional stacks, and behaviour that fires on triggers. **New.**

A status is essentially **a mini-ability that runs on a schedule** — it reuses `ITrigger` + `IEffect`, not a parallel system.

## Architecture

**Layers:** `Game.Core` + `Game.Definitions` (no Runtime bridge — the view reads status events).

### `Game.Core` — pure logic

```csharp
public readonly struct StatusId
{
    public readonly string Value;
    public StatusId(string value) => Value = value;
}
public readonly struct StatusTag
{
    public readonly string Value;
    public StatusTag(string value) => Value = value;
}

// A status fires its effects on these triggers. The phase triggers mirror
// TurnPhase (see turn-and-phase.md); the rest are lifecycle events.
public enum StatusTrigger { OnApply, OnRemove, OnHit, RoundStart, ActorStart, ActorAct, ActorEnd, RoundEnd }

public sealed class StatusInstance            // per-unit runtime state
{
    public StatusId Id;
    public object Source;                     // who applied it
    public int Stacks;
    public int RemainingTurns;                // -1 = until removed
}

public sealed class StatusContainer           // one per unit (see units.md)
{
    public StatusInstance Add(StatusId id, int stacks, int duration, object source);
    public void Remove(StatusId id);              // remove all instances of a status
    public void Remove(StatusInstance instance);  // remove one (Independent stacking)
    public bool HasTag(StatusTag tag);        // for ICondition queries (ctx.HasTag)
    public void Tick(TurnPhase phase, IEffectContext ctx);   // fires the matching trigger
}

public interface IMagnitude { int Evaluate(IEffectContext ctx); }
// ConstantMagnitude(5) · StatMagnitude(new StatId("attack"), x1.5) · PercentMaxHpMagnitude(10)
```

### `Game.Definitions` — the content

A `StatusDefinition` is data = *duration + stacking + tags + a list of (trigger → effects)*:

```csharp
// Game.Definitions
public sealed class StatusDefinition : ScriptableObject, IDefinition
{
    public string Id;
    string IDefinition.Id => Id;
    public StatusId StatusId => new StatusId(Id);   // typed id for runtime calls
    public int Duration;                            // -1 = until removed
    public StackingRule Stacking;
    public List<StatusTag> Tags;
    [SerializeReference] public List<StatusTriggerRule> Rules;   // trigger → IEffect[]
}
```

```
Poison   Duration 3 · Stacking StackCount(max 5) · Tags [Poisoned]
         ActorStart: [ Damage( Magnitude: 2 × stacks ) ]

Haste    Duration 5
         OnApply / OnRemove: [ StatModifierEffect( move, +2 ) ]
```

`StackingRule`, `StatusTriggerRule`, and `StatModifierEffect` are illustrative content types — define them as your game needs.

Plus `ApplyStatusEffect : IEffect` → `ctx.ApplyStatus(statusId, stacks, duration)`.

A stat change is applied by a `StatModifierEffect : IEffect` (with `Source = the status instance`) — statuses reuse `IEffect`, not a special path.

**Stacking** is a policy: `Refresh` · `StackCount(max)` · `Independent` · `Replace`.

## Composition

- A status granting a stat modifier adds a `StatModifier` ([stats-and-modifiers.md](stats-and-modifiers.md)) with `Source = this instance` → removed cleanly on expiry.
- A status granting a **tag** (`Stunned`, `Burning`) is queried via `ctx.HasTag` / `ICondition` — no boolean soup on the unit.
- `IEffectContext` exposes `ApplyStatus`, `RemoveStatus`, `HasStatus`, `HasTag`, `GetStat`.
- **Save** — status instances (`StatusId`, `Source`, `Stacks`, `RemainingTurns`) live on the unit and save through the map/encounter scope's `MapState` service (key `"units"`, [units.md](units.md)). See [systems/save.md](../systems/save.md).

## Damage mitigation (a hook, not a system)

Shields need the **damage pipeline to consult the target's statuses** before HP loss:
```
raw → modifiers → status hooks (absorb/reduce) → apply
```
Design `ctx.DealDamage` as this small pipeline. It's the one place effects and statuses genuinely interlock.

## Timing

Statuses tick on the **turn phases** (`RoundStart`, `ActorStart`, `ActorAct`, `ActorEnd`, `RoundEnd` — see [turn-and-phase.md](turn-and-phase.md)) plus the lifecycle triggers `OnApply`, `OnRemove`, `OnHit`. This kit exposes `Tick(TurnPhase phase, ctx)`; the turn manager fires the phases. **A *turn* is one actor's `ActorStart`…`ActorEnd`**, and `RemainingTurns` decrements at that actor's `ActorEnd`. **Tick order is deterministic** (insertion order).

## Not

- **Not a coroutine/timer system** — turn/event-driven, never Unity `Time`.
- **Not one class per status** — compose from trigger + effects; a new *behaviour* is one class, a new *status* is an asset.
- **Not per-frame**, and **not GAS** — no tag hierarchy, no attribute aggregator.

## Test list

- Apply/remove status; duration decrements per tick; expiry fires `OnRemove`.
- Stacking policies (refresh, stack cap, independent, replace).
- `ActorStart` effects apply (e.g. poison damage) with magnitude from stats/stacks.
- Tag queries gate conditions.
- Stat modifier added on apply and removed on expiry (via `RemoveBySource`).
- Damage pipeline: shield absorbs before HP loss.
