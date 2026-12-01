# Kit — Objectives

Goals tracked against game state: win/lose conditions, quests, missions, bounties, tutorials.

## Why

Every game has goals, and they all reduce to "a goal tracked against game state that fires when met." Model that once.

## Event-driven, two shapes

Objectives are **not polled** — they subscribe to events and update.

- **Condition** — a boolean checked when relevant: "all enemies dead," "flag `doorOpened` set."
- **Counter** — progress toward a target: "kill 10 enemies → 3/10," "bank 500 gold."

## Scope: objectives are specific, not global

An objective is **scoped and filtered**, never a world query. It uses a **group** (`UnitGroup`, below):

- A **group** is a set of specific unit ids, defined by the *level/encounter content* — e.g. `room3_enemies` = the three goblins in front of that door.
- The objective references that group (or a filter: `faction == enemy && room == 3`), so it advances only on events from **those** units.
- Objectives are **activated by their scope** — the door objective starts listening on entering room 3, dormant otherwise.

So the door opens when **that group** is dead, not when "no enemies exist anywhere." Groups are reusable beyond objectives — targeting, AI, and spawners all want named groups.

## Architecture

**Layers:** `Game.Core` + `Game.Data` (no Runtime bridge — UI reads objective events).

### `Game.Core`

```csharp
public readonly struct ObjectiveId
{
    public readonly string Value;
    public ObjectiveId(string value) => Value = value;
}

public readonly struct GroupId
{
    public readonly string Value;
    public GroupId(string value) => Value = value;
}
public sealed class UnitGroup { public GroupId Id; public IReadOnlyList<UnitId> Members; }   // e.g. room3_enemies

public sealed class Objective
{
    public ObjectiveId Id;
    public int Progress;         // counters; 0/1 for conditions
    public int Target;
    public bool IsComplete => Progress >= Target;
}

public sealed class ObjectiveTracker
{
    public void Track(ObjectiveId id, int target, GroupId scope = default);   // scope = group/filter
    public void Activate(GroupId scope);     // start listening for that scope
    public void Deactivate(GroupId scope);   // stop listening
    public void Advance(ObjectiveId id, int by);   // called by scoped event handlers
    public event Action<ObjectiveId> Completed;
}

public sealed class FlagStore           // arbitrary named game state
{
    public event Action<string> Changed;   // for event-driven objectives
    public bool GetFlag(string key);
    public void SetFlag(string key, bool value);
    public int  GetCounter(string key);
    public void Add(string key, int delta);
}
```

### `Game.Data`

- `ObjectiveDefinition` (SO): id, description, kind (condition/counter), target, **scope/filter**, reward.
- `QuestDefinition` (SO, optional): a set of objectives + an all/any rule + rewards.
- `RewardDefinition`: resources ([resources.md](resources.md)), items ([containers.md](containers.md)), unlocks ([progression.md](progression.md)), flags.

## Composition

- **Objectives watch events** — `UnitDied` → increment "slay 10"; `ItemPickedUp`, `ResourceChanged`, etc. — filtered by scope.
- **Flags** are the generic state store that conditions, **dialog (Ink)**, and progression read/write. Ink sets a flag → an objective reads it. See [systems/dialog.md](../systems/dialog.md).
- **Rewards** grant resources/items/unlocks on completion.
- **Win/lose** = objectives that end the run/scope.
- **Save** serializes progress + flags as an `ISaveable` section (key `"objectives"`); flags are the same store dialog and progression read.

## Not

- **Not a quest/dialogue engine** — narrative is Ink; this tracks *state*, not text.
- **Not polled per frame** — event-driven.
- **Not global** — scoped to a group/room/encounter/quest; dormant outside it.

## Test list

- Counter advances only on events matching its scope/filter.
- Condition objectives complete on the right state change.
- Dormant objectives ignore events until activated by their scope.
- Completion fires once, not repeatedly.
- Rewards granted exactly once.
- Flags read/write round-trip through save.
