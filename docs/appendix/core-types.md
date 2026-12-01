# Appendix — Core Types

The canonical signatures of the shared building-block types. Other pages restate types inline for readability; **where they disagree, this file wins.**

Use these as the reference when implementing any page.

> **Notation.** Method bodies are elided as `{ /* ... */ }` or `=> default;`. Types that appear only in examples and are not part of this architecture (`MainMenuScope`, `BattleService`, `BattleGrid`, `Item`, `MapState`, `ContentCatalogBuilder`, `ContentValidator`, `TestTarget`, `TestContext`, …) are illustrative — create them as your game needs. Third-party types (`InkFile`, `Story`, `InputAction`, `AssetReferenceGameObject`) come from their packages.

## Composition

### `IScope`
```csharp
public interface IScope
{
    void Enter();
    void Exit();
    void Tick(float dt);
}
```

### `ITickable`
```csharp
public interface ITickable { void Tick(float dt); }
```
The per-frame tick, driven by the architecture (the owning scope or `SceneRoot`), not by Unity's `Update` message. The method is `Tick`, not `Update` — a parameterized `Update` is illegal on a MonoBehaviour.

### `GameClock` — the single pause owner
```csharp
public sealed class GameClock
{
    public bool Paused { get; private set; }

    public void Pause()  { Paused = true;  Time.timeScale = 0f; }
    public void Resume() { Paused = false; Time.timeScale = 1f; }
}
```
Lives in `Game.Runtime` (it uses `UnityEngine.Time`), not `Game.Core`.

### `RootScope` — global services
```csharp
public sealed class RootScope
{
    public ContentCatalog Catalog { get; }
    public EventBus Bus { get; }
    public SaveService Save { get; }
    public AudioService Audio { get; }
    public InputService Input { get; }
    public LocalizationService Loc { get; }
    public DialogService Dialog { get; }

    public RootScope(ContentCatalog catalog)
    {
        Catalog = catalog;
        Bus = new EventBus();
        Save = new SaveService();
        Audio = new AudioService();
        Input = new InputService(Bus);
        Loc = new LocalizationService();
        Dialog = new DialogService(Loc);
    }
}
```

### `LocalizationService` — text and locale
```csharp
public sealed class LocalizationService
{
    public string CurrentLocale { get; private set; }
    public string Get(string lineId) => default;              // resolve for the current locale
    public void SetLocale(string localeCode) { /* switch */ }
}
```
Backed by the Unity Localization package. See [systems/dialog.md](../systems/dialog.md).

### `ScopeStack` — active scopes + ticking
```csharp
public sealed class ScopeStack
{
    private readonly GameClock _clock;
    private readonly List<IScope> _active = new();

    public ScopeStack(GameClock clock) => _clock = clock;

    public void Push(IScope s) { s.Enter(); _active.Add(s); }
    public void Pop(IScope s)  { _active.Remove(s); s.Exit(); }

    public void Tick(float dt)
    {
        if (_clock.Paused) return;            // pause is checked in exactly one place
        for (int i = 0; i < _active.Count; i++) _active[i].Tick(dt);
    }
}
```

### `SceneRoot` — per-scene composition root
```csharp
public sealed class SceneRoot : MonoBehaviour
{
    private readonly List<ITickable> _ticks = new();

    // Called by the scope that loaded this scene, after the load completes.
    public void Initialize(RootScope root)
    {
        foreach (var actor in FindObjectsByType<SceneActor>(FindObjectsSortMode.None))
            actor.Init(root, this);
    }

    public T Track<T>(T service) where T : class
    {
        if (service is ITickable u) _ticks.Add(u);
        return service;
    }

    public void Tick(float dt)
    {
        for (int i = 0; i < _ticks.Count; i++) _ticks[i].Tick(dt);
    }
}
```

### `SceneActor` — base for scene objects
```csharp
public abstract class SceneActor : MonoBehaviour
{
    public void Init(RootScope root, SceneRoot scene) => OnActorInitialized(root, scene);
    protected virtual void OnActorInitialized(RootScope root, SceneRoot scene) { }
}
```

### `GameBootstrap` — the one entry point
```csharp
public sealed class GameBootstrap : MonoBehaviour
{
    [SerializeField] private ContentCatalog _catalog;

    public RootScope Root { get; private set; }
    public GameClock Clock { get; private set; }
    public ScopeStack Stack { get; private set; }

    private void Awake()
    {
        Root = new RootScope(_catalog);
        Clock = new GameClock();
        Stack = new ScopeStack(Clock);
        Stack.Push(new MainMenuScope(Root));   // enter the first scope
    }

    private void Update() => Stack.Tick(Time.deltaTime);
}
```

## Effects

### `ITarget`
```csharp
public interface ITarget { }   // marker; concrete targets implement it
```

### `StatusId` — status identity
```csharp
public readonly struct StatusId
{
    public readonly string Value;
    public StatusId(string value) => Value = value;
}
```

### `IEffectContext` — what an effect can do
```csharp
public interface IEffectContext
{
    ITarget Target { get; }
    void DealDamage(int amount);
    void ApplyStatus(StatusId statusId, int stacks, int duration);
    void RemoveStatus(StatusId statusId);
    bool HasStatus(StatusId statusId);
    bool HasTag(StatusTag tag);
    int  GetStat(StatId statId);
    void Push(ITarget target, int distance);
}
```
This base interface is grid-agnostic: `Push` is expressed only in terms of `ITarget`, so it stays here. Effects that need grid types (`MoveTo`, `Knockback`) live in a context extension the [grid kit](../kits/grid-and-spatial.md) provides.

### `IEffect` — the extension point
```csharp
public interface IEffect { void Apply(IEffectContext ctx); }
```

### `IDefinition` — content identity
```csharp
public interface IDefinition { string Id { get; } }
```
Definitions implement it so registries can index them by stable ID. `Id` is a serialized **field** on definitions (Unity does not serialize auto-properties), so each implements the interface property explicitly:

```csharp
public sealed class AbilityDefinition : ScriptableObject, IDefinition
{
    [Required] public string Id;
    string IDefinition.Id => Id;
}
```

`ContentCatalog` is defined in [architecture/content-loading.md](../architecture/content-loading.md); `DefinitionRegistry<T>` in [architecture/content-model.md](../architecture/content-model.md).

### `ICondition` — a gate on whether an ability/effect runs
```csharp
public interface ICondition { bool IsMet(IEffectContext ctx); }
```

### `ITargeting` — resolves who an ability affects
```csharp
public interface ITargeting { ITarget Resolve(IEffectContext ctx); }
```
> `Resolve` is side-effect free; the ability system applies effects through a context whose `Target` is its result.
>
> **Area abilities need multiple targets.** The canonical `Resolve` picks the single **anchor** target. An area effect expands from it by walking the shape's cells (`IShape.Cells(origin, facing)` above). If a game genuinely needs a list, add a game-specific `IReadOnlyList<ITarget>` targeting interface; this canonical primitive stays single-target.

### `ITrigger` — which event activates an ability
```csharp
public interface ITrigger { }   // marker; the ability system dispatches by concrete trigger type
```

### `StatModifier` / `StatBlock` — stat changes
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
    public readonly int Value;       // per-mille for Percent*
    public readonly object Source;   // the item/status that added it

    public StatModifier(StatId stat, StatOp op, int value, object source)
    { Stat = stat; Op = op; Value = value; Source = source; }
}

public sealed class StatBlock
{
    public int  Get(StatId id);
    public void SetBase(StatId id, int value);
    public void AddModifier(in StatModifier m);
    public void RemoveBySource(object source);
}
```
This replaces the earlier `IModifier`/`IStatBlock` placeholder. See [kits/stats-and-modifiers.md](../kits/stats-and-modifiers.md).

> **Identity wrappers** all follow one shape — `public readonly struct X { public readonly T Value; public X(T value) => Value = value; }` — for `StatId`, `StatusId`, `StatusTag`, `UnitId`, `ItemId`, `StackId`, `ResourceId`, `NodeId`, `ObjectiveId`, `GroupId`, `FactionId`, `TerrainId`, `BiomeId`, `UnitDefinitionRef`, `WorldEventRef`. Each kit page may show the fields only; the constructor is canonical.

## Shared state

### `FlagStore` (shared named state)
```csharp
public sealed class FlagStore
{
    public event Action<string> Changed;   // for event-driven objectives
    public bool GetFlag(string key);
    public void SetFlag(string key, bool value);
    public int  GetCounter(string key);
    public void Add(string key, int delta);
}
```
Shared by [objectives](../kits/objectives.md), [progression](../kits/progression.md), and [world-interaction](../kits/world-interaction.md); [dialog](../systems/dialog.md) binds selected Ink variables to it. One owner — the run/encounter service that creates it — implements `ISaveable` under the `"flags"` key. (Ink's own `story.state` is separate, saved under `"dialog"`.)

## Persistence

`ISaveable` is `Game.Core` (no Unity). `SaveService` is `Game.Runtime` — it does the file I/O and uses Newtonsoft Json.NET.

### `ISaveable`
```csharp
public interface ISaveable
{
    string SaveKey { get; }
    int LoadPriority { get; }
    object CaptureState();
    void RestoreState(object state);
}
```

### `SaveService`
```csharp
public sealed class SaveService
{
    private readonly List<ISaveable> _saveables = new();

    public void Register(ISaveable s)   => _saveables.Add(s);
    public void Unregister(ISaveable s) => _saveables.Remove(s);

    public void Save(string path) { /* collect, serialize, atomic write */ }
    public void Load(string path) { /* read, migrate, restore by LoadPriority */ }
}
```

## Events

### `EventBus`
```csharp
public sealed class EventBus
{
    private readonly Dictionary<Type, List<Delegate>> _subs = new();

    public void Subscribe<T>(Action<T> handler)   { /* add */ }
    public void Unsubscribe<T>(Action<T> handler) { /* remove */ }
    public void Publish<T>(T evt)                 { /* invoke all, snapshot */ }
}
```

## Input

### `InputEvent`
```csharp
public readonly struct InputEvent
{
    public readonly bool Pressed;
    public readonly float Value;
    public readonly Vector2 Position;

    public InputEvent(bool pressed, float value = 0f, Vector2 position = default)
    {
        Pressed = pressed;
        Value = value;
        Position = position;
    }
}
```

### `ClaimHandle`
```csharp
public sealed class ClaimHandle : IDisposable
{
    private readonly Action _release;
    internal ClaimHandle(Action release) => _release = release;
    public void Dispose() => _release();
}
```

### `InputService`
```csharp
public sealed class InputService
{
    public ClaimHandle Claim(InputAction action, Action<InputEvent> handler, object owner, int priority = 0) => default;
    public ClaimHandle ClaimOverride(InputAction action, Action<InputEvent> handler, object owner, int priority = 0) => default;
    public DisableHandle Disable(InputAction action, object owner) => default;
    public void ClearClaims() { /* ... */ }
}
```

### `DisableHandle`
```csharp
public sealed class DisableHandle : IDisposable
{
    private readonly Action _release;
    internal DisableHandle(Action release) => _release = release;
    public void Dispose() => _release();
}
```

## Kit types (index)

Canonical one-line signatures for the [kit](../kits/README.md) types. This index is **partial** — full definitions are on each kit page.

**Grid** ([grid-and-spatial](../kits/grid-and-spatial.md)): `Coord { int X, Y }` · `Direction` (4/8-way enum) · `TerrainId` · `IGridSpace` (`Width`, `Height`, `InBounds`, `IsWalkable`, `IsBlocked`) · `ITerrain` · `INavGrid` · `IOccupancy` · `ISpatialContext` · `IShape.Cells(origin, facing)` · `PathResult { bool Found; IReadOnlyList<Coord> Cells }` · `GridMap` · `OccupancyGrid`.

**Stats** ([stats-and-modifiers](../kits/stats-and-modifiers.md)): `StatId { string Value }` · `StatOp` (enum) · `StatModifier { StatId, StatOp, int, object }` · `StatBlock` (`Get`, `SetBase`, `AddModifier`, `RemoveBySource`).

**Effects & statuses** ([effects-and-statuses](../kits/effects-and-statuses.md)): `StatusId { string Value }` · `StatusTag { string Value }` · `StatusTrigger` (enum) · `StatusInstance` · `StatusContainer` · `StatusDefinition` (SO) · `IMagnitude`.

**Units** ([units](../kits/units.md)): `UnitId { int Value }` · `FactionId { string Value }` · `UnitDefinitionRef { string Value }` · `Unit` (id, definition ref, faction, position, facing, `StatBlock`, `StatusContainer`, alive) · `UnitRegistry`.

**Random** ([random](../kits/random.md)): `Rng` · `RngState { ulong A, B }` · `RngStreams` · `RngChannel` (sim streams only — no presentation channel).

**Turn** ([turn-and-phase](../kits/turn-and-phase.md)): `TurnPhase` (enum) · `ITurnOrder.Order(actors)` · `TurnManager.Step(ICommand)` · `SimEvent` · `ICommand` (a **battle** intent — e.g. attack, use item, end turn; map movement/interaction belongs to world-interaction).

**Containers** ([containers](../kits/containers.md)): `ItemId { string Value }` · `StackId { int Value }` · `ItemStack { ItemId, StackId, int }` · `Container`.

**Resources** ([resources](../kits/resources.md)): `ResourceId { string Value }` · `Cost { ResourceId, int }` · `ResourcePool` · `Flow { ResourceId, int PerTurn }`.

**Objectives** ([objectives](../kits/objectives.md)): `ObjectiveId { string Value }` · `GroupId { string Value }` · `UnitGroup` · `Objective { Progress, Target }` · `ObjectiveTracker`. (`FlagStore` is shared — see above.)

**Progression** ([progression](../kits/progression.md)): `NodeId { string Value }` · `IRequirement` · `IProgressionContext` · `ProgressionState`.

**Generation** ([generation](../kits/generation.md)): `WeightedTable<T>` · `IGenerationStep` · `GenerationPipeline` · `GenerationContext` · `GridDraft` · `SpawnPlacement` · `BiomeId`.

**Spawners** ([spawners-and-waves](../kits/spawners-and-waves.md)): `Spawner` · `WaveState` (runtime) · `WaveDefinition` (SO) · `SpawnEntry` · `SpawnTrigger` · `SpawnZone` · `SpawnContext`.

**World interaction** ([world-interaction](../kits/world-interaction.md)): `WorldEventRef { string Value }` · `IInteractable : ITarget` · `OnInteractTrigger` / `OnEnterTrigger` / `OnExitTrigger` / `OnTouchTrigger` / `EveryStepTrigger` (`ITrigger`) · `MoveCommand` / `InteractCommand` (`ICommand`) · `IWorldEventContext : IEffectContext` · `IWorldEventContextFactory` · `IWorldEventPage` (Core view) · `IWorldEventDefinition` (Core view) · `WorldEventPage` (Data, implements `IWorldEventPage`) · `WorldEventDefinition` (SO, implements `IWorldEventDefinition`) · `WorldEventIndex` · `WorldEventSystem` · `WorldIntent` · `WorldEventResult` · `WorldEventState`.
