# Kit — World interaction & triggers

NPCs, doors, chests, signs, plates, cutscene entry points — the *event* layer that turns "the player walked here / talked to this / stepped on that" into authored outcomes. Authored data plus the existing primitives; **never a scripting language**.

## Why

The content model already has triggers, conditions, and effects, but they drive abilities — not the map. The grid has cells and occupancy; it does not say what happens when an actor enters a cell, bumps a door, or talks to an NPC. RPG Maker-style games call this the event layer; adventure, sim, and roguelike games want it too. Model it once, as composed data, and keep the "script" out of the asset.

## Architecture

**Layers:** `Game.Core` + `Game.Definitions` + `Game.Runtime`.

The composition primitives it reuses — `ITrigger`, `ICondition`, `IEffect`, `IEffectContext`, `ITarget` — are defined in [appendix/core-types.md](../appendix/core-types.md) and [content-model.md](../architecture/content-model.md); the grid, unit, and command types come from the foundation kits.

> This is the world *event* layer. It is not the [EventBus](../architecture/events.md) — see Composition.

### `Game.Core` — detection, conditions, actions

```csharp
public readonly struct WorldEventRef { public readonly string Value; public WorldEventRef(string value) => Value = value; }

// Triggers reuse the ITrigger marker; the world system dispatches only these types.
public sealed class OnInteractTrigger : ITrigger { }   // actor presses Interact, target = facing cell
public sealed class OnEnterTrigger    : ITrigger { }   // actor moves into a cell
public sealed class OnExitTrigger     : ITrigger { }   // actor moves out of a cell
public sealed class OnTouchTrigger    : ITrigger { }   // actor tries to move into a blocked/interactable cell
public sealed class EveryStepTrigger  : ITrigger { }   // RPG-Maker "parallel process", gated by page conditions

public interface IInteractable : ITarget { }           // door, chest, NPC, sign, lever

// Commands reuse the foundation ICommand marker; the world system handles these two.
public readonly struct MoveCommand : ICommand
{
    public readonly UnitId Actor; public readonly Direction Dir;
    public MoveCommand(UnitId actor, Direction dir) { Actor = actor; Dir = dir; }
}
public readonly struct InteractCommand : ICommand
{
    public readonly UnitId Actor;
    public InteractCommand(UnitId actor) { Actor = actor; }
}

// Per-dispatch surface for page conditions and actions. It extends IEffectContext, so existing
// ICondition/IEffect implementations keep working; world ones cast ctx to this type.
public interface IWorldEventContext : IEffectContext
{
    UnitId Actor { get; }                         // who triggered it
    WorldEventRef Event { get; }
    Coord Cell { get; }                           // where it happened
    bool IsDone(WorldEventRef e);
    void MarkDone(WorldEventRef e);               // backs "Once"
    bool GetFlag(string key);
    int  GetCounter(string key);
    void SetFlag(string key, bool value);
    void AddCounter(string key, int delta);       // → FlagStore.Add
    void Teleport(UnitId actor, Coord to);
    // Presentation is *queued*, never executed in Core:
    void ShowDialog(string dialogId);
    void PlayAudio(string audioId);
    void StartEncounter(string encounterId);
    void OpenShop(string shopId);
}

public interface IWorldEventContextFactory          // built per dispatch from the sim's services
{
    IWorldEventContext Create(UnitId actor, WorldEventRef e, Coord cell, ITarget target);  // target may be null
}

// Core views of definition assets. `WorldEventDefinition` (Game.Definitions) implements both, so Core never
// references a ScriptableObject or a Unity attribute — the rule GeneratorDefinition → IGenerationStep
// follows too.
public interface IWorldEventPage
{
    ITrigger Trigger { get; }
    IReadOnlyList<ICondition> Conditions { get; }
    IReadOnlyList<IEffect> Actions { get; }
    bool Once { get; }
}

public interface IWorldEventDefinition
{
    WorldEventRef Id { get; }
    IReadOnlyList<IWorldEventPage> Pages { get; }
}

public enum WorldIntentKind { Dialog, Audio, Encounter, Shop }
public readonly struct WorldIntent
{
    public readonly WorldIntentKind Kind; public readonly string Id;
    public WorldIntent(WorldIntentKind kind, string id) { Kind = kind; Id = id; }
}

public readonly struct WorldEventResult             // the sim's output; the view plays it
{
    public readonly WorldEventRef Event;
    public readonly UnitId Actor;
    public readonly ITarget Target;
    public readonly IReadOnlyList<WorldIntent> Presentation;
    public WorldEventResult(WorldEventRef e, UnitId actor, ITarget target, IReadOnlyList<WorldIntent> presentation)
    { Event = e; Actor = actor; Target = target; Presentation = presentation; }
}

public sealed class WorldEventIndex                 // built from placements at scope.Enter
{
    public void Register(IWorldEventDefinition e, Coord cell);
    public void Register(IWorldEventDefinition e, UnitId owner);   // NPC / prop event
    public void RegisterInteractable(IInteractable target, Coord cell);
    public IReadOnlyList<IWorldEventDefinition> At(Coord cell);
    public IReadOnlyList<IWorldEventDefinition> On(UnitId owner);
    public IReadOnlyList<IWorldEventDefinition> EveryStep();       // events with an EveryStep page
    public bool TryGetInteractable(Coord cell, out IInteractable target);
}

public sealed class WorldEventSystem
{
    public WorldEventSystem(WorldEventIndex index, INavGrid grid, IOccupancy occupancy,
                            UnitRegistry units, IWorldEventContextFactory contexts);
    public IReadOnlyList<WorldEventResult> Step(ICommand command);   // move / interact (+ EveryStep)
}

public sealed class WorldEventState : ISaveable     // "Once" state; see Save
{
    public string SaveKey => "world-events";
    public int LoadPriority => 10;
    public bool IsDone(WorldEventRef e);
    public void MarkDone(WorldEventRef e);
    public object CaptureState();
    public void RestoreState(object state);
}
```

Reusing `ICondition` / `IEffect` means a world page can apply a combat effect (`Damage`) or a status, and an ability can use a world-only condition — the context is the union. `IWorldEventContext` is the world analogue of the grid kit's `ISpatialContext : IEffectContext`.

**Step order** (one documented order):

1. `MoveCommand`: face `Dir`; compute the target cell. If it is out of bounds, blocked, or occupied, fire `OnTouch` (do **not** move). Otherwise `UnitRegistry.TryMove`, then fire `OnExit` at the old cell and `OnEnter` at the new one.
2. `InteractCommand`: target the cell in front (`Neighbours.Step(Position, Facing)`, [grid kit](grid-and-spatial.md)); fire `OnInteract` with the `IInteractable`/occupant there.
3. Fire the registered `EveryStep` events, in index order, for the step's actor — each page's conditions gate it.

For `OnTouch` and `OnInteract`, `Target` is the `IInteractable`/occupant involved — an NPC `Unit` that implements `IInteractable` is the common case — or `null` when the trigger has none.

Events at one cell run in registration order; within an event, pages run in list order and the **first** page whose trigger matches and conditions all pass runs. Actions run in list order; `Once` marks done after they complete. No nested dispatch — a `RunEvent(id)` effect is an explicit, depth-limited call if a game needs it.

### `Game.Definitions` — the content

```csharp
[Serializable]
public sealed class WorldEventPage : IWorldEventPage     // Game.Definitions: the asset serialises this
{
    [SerializeReference] public ITrigger Trigger;
    [SerializeReference] public List<ICondition> Conditions = new();
    [SerializeReference] public List<IEffect>     Actions    = new();
    public bool Once;

    ITrigger IWorldEventPage.Trigger => Trigger;
    IReadOnlyList<ICondition> IWorldEventPage.Conditions => Conditions;
    IReadOnlyList<IEffect> IWorldEventPage.Actions => Actions;
    bool IWorldEventPage.Once => Once;
}

public sealed class WorldEventDefinition : ScriptableObject, IDefinition, IWorldEventDefinition
{
    public string Id;
    public List<WorldEventPage> Pages = new();

    private List<IWorldEventPage> _pages = new();
    private void OnEnable() => _pages = Pages.ConvertAll(p => (IWorldEventPage)p);  // definitions are immutable at runtime; rebuilt on enable

    string IDefinition.Id => Id;
    WorldEventRef IWorldEventDefinition.Id => new WorldEventRef(Id);
    IReadOnlyList<IWorldEventPage> IWorldEventDefinition.Pages => _pages;
}
```

A page is *trigger + conditions + effects*. `[SerializeReference]` and the asset live in `Game.Definitions`; Core only sees `IWorldEventPage`. There is no event-command list and no per-page script; variety comes from composing the same primitives used everywhere else. Placement (which cell or unit an event lives on) is authored in the scene, not baked into the asset.

### `Game.Runtime` — the bridge

- `MapEventController` — a scene component referencing a `WorldEventDefinition`, with its cell (or owning `UnitId`); registers with the `WorldEventIndex` at `scope.Enter()`, like the grid kit's `TilemapReader`. Draws a gizmo. No graph editor.
- `WorldEventRunner` — drains `WorldEventResult`s; plays dialog (`DialogService`/Ink), audio, shop UI, and encounter transitions; holds input claims while a blocking sequence runs.
- `InteractionPromptView` — the "talk / open" prompt over the facing cell.
- `UnityWorldEventContext` — implements `IWorldEventContextFactory`/`IWorldEventContext` over `UnitRegistry`, `WorldEventState`, and the shared `FlagStore`; the optional kits (`ObjectiveTracker`, `Container`, `ResourcePool`) are added only when adopted. The presentation sinks go with it.

## Composition

- **Grid & units** — cells, passability, and occupancy come from [grid-and-spatial.md](grid-and-spatial.md); movement goes through [`UnitRegistry`](units.md) (`TryMove`/`Face`). Trigger detection reads cells and occupancy — **never** Unity colliders.
- **Effects, conditions, triggers** — reused as-is. World-only effects and conditions implement `IEffect`/`ICondition` and cast `ctx` to `IWorldEventContext`.
- **Flags & objectives** — the context's `GetFlag`/`SetFlag`/`AddCounter` are backed by the shared `FlagStore` (`GetFlag`/`SetFlag`/`Add`, [appendix/core-types.md](../appendix/core-types.md#flagstore-shared-named-state)); objectives by `ObjectiveTracker.Advance` (add an `AdvanceObjective(ObjectiveId, int)` context method when the objectives kit is adopted). Ink writes flags too, so a conversation can open a door.
- **Containers & resources** — when those kits are adopted, add `HasItem`/`GiveItem`/`ConsumeItem` and `TrySpend` as one-line context methods. Chests, shops, and costs reuse the same `ItemId`/`Cost` types.
- **Dialog** — a `ShowDialog` intent carries a dialog id; the `WorldEventRunner` resolves it through the catalog to an `InkFile` (and an optional knot) and calls `DialogService.Run` (an overload that starts at that knot). Text is resolved by the Unity Localization package; no dialogue text in the event asset. See [systems/dialog.md](../systems/dialog.md).
- **Turn & battle** — `MoveCommand`/`InteractCommand` reuse the foundation `ICommand` marker ([turn-and-phase.md](turn-and-phase.md)); only one system consumes a given command — the world system owns these two, `TurnManager` owns battle commands (`Attack`, `EndTurn`, …). `StartEncounter` queues a battle transition, the scope pushes the battle scope, and the map resumes afterwards.
- **Input** — the input system ([systems/input.md](../systems/input.md)) produces `MoveCommand`/`InteractCommand`; the world system consumes them. Commands are sim inputs, so replay stays command-driven.
- **Save** — `WorldEventState` owns `Once`/page state (key `"world-events"`); flags live in the shared `"flags"` section, containers/objectives/Ink in theirs. See [systems/save.md](../systems/save.md).
- **Events vs the bus** — the sim's output is `WorldEventResult`, the world analogue of `SimEvent`. The [EventBus](../architecture/events.md) stays for cross-cutting signals (`WorldEventCompleted` for UI, achievements, analytics). A system translates one to the other.

## Determinism

- Fixed step order and page order; events at a cell run in registration order. No `Dictionary`/`HashSet` iteration.
- No `Time`, no Unity physics, no colliders — integer cell/occupancy checks only.
- Presentation intents do not mutate sim state; the view plays them after the step.
- Replay = the command stream + the seed (the same rule as [turn-and-phase.md](turn-and-phase.md)).
- `Once` and page state live in `WorldEventState`; same commands + state → same results.

## Authoring & preview

Pages are a list — trigger, conditions, effects — edited with the polymorphic drawer (see [editor-tooling.md](../tooling/editor-tooling.md)). No graph editor and no event-command editor.

Placement is the scene: `MapEventController` components with gizmos. A **trigger overlay** shows which cells carry which trigger, and a **"simulate one step from (cell, facing)"** command prints the matching page and queued intents. See [designer-preview.md](../tooling/designer-preview.md).

## Not

- **Not a scripting language / event-command list.** One trigger, a conditions list, an effects list, and order. No loops, branches, or script blocks; a new *kind* of behavior is one small effect class.
- **Not a graph editor.** A flat page list beats a node graph; see the anti-patterns page.
- **Not a cutscene or timeline system.** Presentation sequencing belongs to the view; the sim emits intents and advances.
- **Not a quest engine** — long-lived goals and progress are [objectives.md](objectives.md); this fires authored outcomes.
- **Not per-frame / not polled** — driven by commands and a documented step order, never `Update`.
- **Not driven by Unity physics** — `OnTouch` is an occupancy check, not `OnTriggerEnter`.
- **Not global/static** — one `WorldEventSystem` per map scope, injected like any service.

## Test list

- Each trigger fires on the right input: `OnInteract` (facing), `OnEnter`, `OnExit`, `OnTouch` (blocked), `EveryStep`.
- A blocked move fires `OnTouch` and leaves the actor in place; a free move fires `OnExit` then `OnEnter`.
- Page order: first matching page wins; conditions gate; `Once` fires once and survives save/load.
- Actions run in order; flag/counter/teleport mutations apply; presentation intents are queued, not executed in Core.
- Deterministic order across multiple events at one cell and across steps.
- `WorldEventState` round-trips through `SaveService`.
- No `Time`/collider dependency: the same command stream produces identical results.
