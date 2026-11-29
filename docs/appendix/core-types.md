# Appendix — Core Types

The canonical signatures of the shared building-block types. Other pages restate types inline for readability; **where they disagree, this file wins.**

Use these as the reference when implementing any page.

> **Notation.** Method bodies are elided as `{ /* ... */ }` or `=> default;`. Types that appear only in examples and are not part of this architecture (`MainMenuScope`, `BattleService`, `BattleGrid`, `Item`, `ItemStack`, `StatusDefinition`, `ContentCatalogBuilder`, `ContentValidator`, `TestTarget`, `TestContext`, …) are illustrative — create them as your game needs. Third-party types (`InkFile`, `Story`, `InputAction`, `AssetReferenceGameObject`) come from their packages.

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

### `IUpdatable`
```csharp
public interface IUpdatable { void Update(float dt); }
```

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
    private readonly List<IUpdatable> _ticks = new();

    // Called by the scope that loaded this scene, after the load completes.
    public void Initialize(RootScope root)
    {
        foreach (var actor in FindObjectsByType<SceneActor>(FindObjectsSortMode.None))
            actor.Init(root, this);
    }

    public T Track<T>(T service) where T : class
    {
        if (service is IUpdatable u) _ticks.Add(u);
        return service;
    }

    public void Tick(float dt)
    {
        for (int i = 0; i < _ticks.Count; i++) _ticks[i].Update(dt);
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

### `IEffectContext` — what an effect can do
```csharp
public interface IEffectContext
{
    ITarget Target { get; }
    void DealDamage(int amount);
    void ApplyStatus(string statusId, int duration);
    void Push(ITarget target, int distance);
}
```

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
> Most games have **AoE** abilities. Return `IReadOnlyList<ITarget>` (or yield a set) when targeting can
> affect more than one unit; the ability system applies each `IEffect` once per resolved target.

### `ITrigger` — which event activates an ability
```csharp
public interface ITrigger { }   // marker; the ability system dispatches by concrete trigger type
```

### `IModifier` / `IStatBlock` — stat changes
```csharp
public interface IModifier { void Apply(IStatBlock stats); }

public interface IStatBlock
{
    int Get(string statId);
    void Add(string statId, int amount);
}
```

## Persistence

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
