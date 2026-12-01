# Runtime Composition

How the game is assembled at runtime: one root, a tree of scopes, overlays for UI, per-scene roots, and a single tick source with a single pause flag.

All types here are defined in full in [appendix/core-types.md](../appendix/core-types.md).

## The pieces

| Piece | Role |
|---|---|
| **RootScope** | Owns global services created once and living for the whole session |
| **Scope** | Owns per-mode services and their lifetime |
| **Overlay** | A scope that stacks on top of the active mode (UI) |
| **ScopeStack** | Holds the active scopes and drives ticking |
| **GameClock** | The single owner of the pause flag |
| **SceneRoot** | Per-scene composition root; injects scene actors |
| **SceneActor** | Base class for scene objects; receives dependencies |
| **GameBootstrap** | The one MonoBehaviour entry point in the bootstrap scene |

## RootScope — global services

Created once at startup. Holds only services needed by unrelated parts of the game and living for the whole session:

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

**Rule:** if RootScope grows past roughly six to eight unrelated services, you are misplacing things — a service belongs in a scope if only some modes need it. See "Where does a service live" below.

## Scopes — per-mode services

A scope owns services that must be created and destroyed together with a game mode:

```csharp
public interface IScope
{
    void Enter();
    void Exit();
    void Tick(float dt);
}
```

```csharp
public sealed class BattleScope : IScope
{
    private readonly RootScope _root;
    private readonly List<ITickable> _ticks = new();

    public BattleGrid Grid { get; }
    public BattleService Battle { get; }

    public BattleScope(RootScope root)
    {
        _root = root;
        Grid = new BattleGrid(12, 12);
        Battle = Track(new BattleService(Grid, root.Bus));
    }

    public void Enter() { /* load battle scene, spawn actors */ }
    public void Exit()  { /* unload scene, dispose services */ }
    public void Tick(float dt)
    {
        for (int i = 0; i < _ticks.Count; i++) _ticks[i].Tick(dt);
    }

    // Register a service for per-frame updates, automatically.
    private T Track<T>(T service) where T : class
    {
        if (service is ITickable u) _ticks.Add(u);
        return service;
    }
}
```

## Overlays — UI and modal layers

An overlay is a scope that stacks on top of the active mode instead of replacing it. Dialogues, pause menus, and cutscene blockers are overlays.

```csharp
public sealed class DialogOverlay : IScope
{
    private readonly RootScope _root;
    private readonly InputAction _interact;
    private ClaimHandle _claim;

    public DialogOverlay(RootScope root, InputAction interact)
    {
        _root = root;
        _interact = interact;
    }

    public void Enter() { /* push dialog UI */ _claim = _root.Input.ClaimOverride(_interact, OnAdvance, this, priority: 100); }
    public void Exit()  { /* pop UI */ _claim.Dispose(); }
    public void Tick(float dt) { }
    private void OnAdvance(InputEvent e) { if (e.Pressed) _root.Dialog.Advance(); }
}
```

Pushed and popped:

```csharp
stack.Push(new DialogOverlay(root, interact));
// ...
stack.Pop(overlay);
```

Keep overlays few. "Everything is a layer" becomes its own kind of spaghetti.

## ScopeStack — activation and ticking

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
        if (_clock.Paused) return;
        for (int i = 0; i < _active.Count; i++) _active[i].Tick(dt);
    }
}
```

The stack supports **overlap**: more than one scope can be active at once (a mode plus its overlays). Whether a scope replaces others or stacks is a per-scope decision.

## Manual wiring — the DI stance

Services are wired **by hand**, in constructors:

```csharp
Battle = new BattleService(Grid, root.Bus);
```

No reflection, no container, no `[Inject]`, no service locator.

Why:
- **Compile-checked.** A missing dependency is a compile error, not a runtime null.
- **Visible.** You can read the composition root and know exactly what exists and what depends on what.
- **Debuggable.** No magic resolution order to reverse-engineer.

The cost is more lines. That cost is small and fixed; the cost of invisible wiring is neither.

**When to reconsider:** if the project grows to dozens of scopes with deep, overlapping sharing, a real container (e.g. VContainer's child `LifetimeScope`s) starts to pay for itself. Until then, manual wiring is simpler and safer. See [principles.md](../principles.md#when-to-break-these-rules).

## Ticking: one source, one pause

There is exactly **one** update source: `ScopeStack.Tick`, called from `GameBootstrap.Update`. It checks `GameClock.Paused` in that one place.

Services that are not MonoBehaviours implement `ITickable`:

```csharp
public interface ITickable { void Tick(float dt); }
```

Who registers them: **whoever constructs them**, via `Track()` (above). Creation and registration are the same act, so nothing can be forgotten.

MonoBehaviours use Unity's own `Update` normally. A MonoBehaviour **may** implement `ITickable` and register via `Track()` when it must be **pause-gated** by the stack (or cheaply culled per frame); its `Tick` is driven by the `SceneRoot`/`ScopeStack`, not by Unity's `Update` message. `ITickable`'s method is `Tick`, not `Update`, precisely so it can never be mistaken for — or silently shadow — a Unity message.

**Pause** is owned by `GameClock` alone:

```csharp
public sealed class GameClock
{
    public bool Paused { get; private set; }
    public void Pause()  { Paused = true;  Time.timeScale = 0f; }
    public void Resume() { Paused = false; Time.timeScale = 1f; }
}
```

- `Paused` stops the `ScopeStack` from ticking services.
- `Time.timeScale = 0` stops Unity-side things (animations, physics, `Update`-driven MonoBehaviours).
- Both are set by the one `Pause()` call, so pausing is genuinely one call and one owner. See [systems/time-and-scenes.md](../systems/time-and-scenes.md).

## Per-scene injection

`RootScope` lives in the bootstrap scene. Gameplay scenes loaded additively need access to it, and their objects need dependencies. A per-scene composition root handles that.

`SceneRoot` sits in each gameplay scene:

```csharp
public sealed class SceneRoot : MonoBehaviour
{
    private readonly List<ITickable> _ticks = new();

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
    public void Tick(float dt) { for (int i = 0; i < _ticks.Count; i++) _ticks[i].Tick(dt); }
}
```

The scope that loads the scene calls `Initialize` after the load completes:

```csharp
public sealed class OverworldScope : IScope
{
    private readonly RootScope _root;
    private SceneRoot _scene;

    public OverworldScope(RootScope root) => _root = root;

    public async void Enter()
    {
        await SceneManager.LoadSceneAsync("Overworld", LoadSceneMode.Additive);
        _scene = FindSceneRoot("Overworld");   // the SceneRoot in the loaded scene
        _scene.Initialize(_root);
    }

    public void Exit() => SceneManager.UnloadSceneAsync("Overworld");
    public void Tick(float dt) => _scene?.Tick(dt);   // keeps scene ticking pause-gated
}
```

Scene objects derive from `SceneActor` and receive their dependencies once:

```csharp
public sealed class Npc : SceneActor
{
    [SerializeField] private InkFile _dialogue;
    private RootScope _root;

    protected override void OnActorInitialized(RootScope root, SceneRoot scene)
        => _root = root;

    public void Interact() => _root.Dialog.Run(_dialogue);
}
```

Notes:
- **No static access.** Dependencies flow down from the scope → `SceneRoot` → actors.
- Injection happens **once** at scene load, not per frame.
- A scene's `SceneRoot` ticks its `ITickable` actors, so they stay pause-gated through the same `ScopeStack` path.
- Registering an actor for ticking is explicit: `scene.Track(this)` inside `OnActorInitialized`, only when it needs per-frame work.

## Where does a service live?

| Service kind | Home | Example |
|---|---|---|
| Cross-cutting, cheap, whole-session | **RootScope** | event bus, save, input, audio, localization |
| Tied to a mode's lifetime | **Scope** | battle grid, overworld map, encounter service |
| UI over whatever is active | **Overlay** | dialogue box, pause menu |

**The rule:** a service lives in the **lowest scope that is an ancestor of every scope that needs it**. If two scopes share a service, move it up one level. If it cannot find a clean lowest common ancestor, it belongs in Root (or you need an intermediate scope).

If a service would be shared by MainMenu and Battle but not Overworld, it goes in Root. If Root starts accumulating services with no relationship to each other, add a mid-level scope.

## Lifecycle

```
GameBootstrap.Awake
  └─ new RootScope(catalog)
  └─ new GameClock()
  └─ new ScopeStack(clock)
  └─ stack.Push(firstScope)            → scope.Enter()

every frame
  └─ stack.Tick(dt)
       └─ if clock.Paused → skip
       └─ each active scope.Tick(dt)
            └─ scope ticks its ITickables
            └─ scene scope ticks its SceneRoot, which ticks scene ITickables

on transition
  └─ stack.Pop(oldScope)               → scope.Exit()  (dispose services, unload scene)
  └─ stack.Push(newScope)              → scope.Enter()
```

## Anti-patterns

- **Static/global services** — hidden coupling, untestable. Inject instead (no static `SceneRoot`, no static bus).
- **A reflective DI container** — invisible dependencies, runtime failures. Wire by hand.
- **Every object its own `Update`** — scattered timing, no central pause. Use the stack.
- **Services in Root that only one mode needs** — Root balloons; place by lowest common ancestor.
- **A scope per trivial feature** — scopes are for real lifetime boundaries, not organization.
