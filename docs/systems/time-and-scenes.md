# Time & Scenes

One tick source, one pause owner, one bootstrap scene, and scopes that own their scenes.

## Time — a single source

There is exactly one update source: `ScopeStack.Tick`, called from `GameBootstrap.Update`.

```csharp
private void Update() => _stack.Tick(Time.deltaTime);
```

Services tick through `ITickable` (`void Tick(float dt)`), registered at construction (see [runtime-composition.md](../architecture/runtime-composition.md)). MonoBehaviours use Unity's own `Update` normally; a MonoBehaviour can also implement `ITickable` and register via `Track()` to be pause-gated, in which case the stack drives its `Tick` — never Unity's `Update` message.

## Pause — one owner

Pausing is one decision in one place, owned by `GameClock`:

```csharp
public sealed class GameClock
{
    public bool Paused { get; private set; }

    public void Pause()  { Paused = true;  Time.timeScale = 0f; }
    public void Resume() { Paused = false; Time.timeScale = 1f; }
}
```

- `GameClock.Paused` is the **only** pause flag. `ScopeStack` reads it (and skips ticking when set) — nothing else has its own pause boolean.
- `Time.timeScale = 0` stops Unity-side things (animations, physics, `Update`-driven MonoBehaviours).
- `Pause()` sets both, so a caller says `clock.Pause()` and gets consistent behavior.

**Ownership summary:** `GameClock` owns pause. `ScopeStack` checks it. No other type has a `Paused` field.

### Time scales for special cases

Some things must run during pause (menus, UI animations). Use `unscaledDeltaTime` for those, and tick them outside the paused stack or from the UI overlay's own `Update`.

If you need multiple time scales (slow-motion, per-entity time), extend `GameClock` with named scales rather than reading `Time.deltaTime` directly everywhere. Always pass `dt` down through `Tick(dt)` — never read global time inside a service.

## Scenes — one bootstrap, scopes own the rest

### The bootstrap scene

One scene loads first and **never unloads**. It holds the `GameBootstrap` object and the persistent services object (audio, etc.). It creates `RootScope` and `ScopeStack`, then loads everything else additively.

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
        Stack.Push(new MainMenuScope(Root));
    }

    private void Update() => Stack.Tick(Time.deltaTime);
}
```

This single-loader-scene pattern is also the Addressables best practice.

### Scopes own their scenes

A scope loads and unloads the scenes it needs, additively, and initializes the scene's `SceneRoot` after the load completes:

```csharp
public sealed class OverworldScope : IScope
{
    private readonly RootScope _root;
    private SceneRoot _scene;

    public OverworldScope(RootScope root) => _root = root;

    public async void Enter()
    {
        var op = SceneManager.LoadSceneAsync("Overworld", LoadSceneMode.Additive);
        while (!op.isDone) await Task.Yield();   // AsyncOperation isn't reliably awaitable as-is
        _scene = FindSceneRoot("Overworld");     // the SceneRoot in the loaded scene
        _scene.Initialize(_root);                // inject scene actors
    }

    public void Exit() => SceneManager.UnloadSceneAsync("Overworld");
    public void Tick(float dt) => _scene?.Tick(dt);   // scene ticking stays pause-gated
}
```

Scenes live and die with their scope — one clear owner, no orphaned scenes. The `SceneRoot` and its injection model are described in [runtime-composition.md](../architecture/runtime-composition.md#per-scene-injection).

### Scene references

`SceneAsset` is an **editor-only** type, so a runtime `ScriptableObject` cannot hold one. Store the scene **name** (a string) instead, with an editor picker and a build check:

```csharp
// Marker attribute so the editor drawer knows which string fields are scene names.
// Uses UnityEngine.PropertyAttribute, so it is runtime-safe.
public sealed class SceneNameAttribute : PropertyAttribute { }

[CreateAssetMenu(menuName = "Game/Scene Config")]
public sealed class SceneConfig : ScriptableObject
{
    // Scene names as they appear in Build Settings (or Addressables keys).
    [SceneName] public string MainMenu;
    [SceneName] public string Overworld;
    [SceneName] public string Battle;
}
```

An **editor-only** drawer shows a real `SceneAsset` picker and writes the name:

```csharp
// Game.Editor
[CustomPropertyDrawer(typeof(SceneNameAttribute))]
public sealed class SceneNameDrawer : PropertyDrawer
{
    public override void OnGUI(Rect pos, SerializedProperty prop, GUIContent label)
    {
        var current = ScenePathFromName(prop.stringValue);
        var scene = AssetDatabase.LoadAssetAtPath<SceneAsset>(current);

        EditorGUI.BeginChangeCheck();
        scene = EditorGUI.ObjectField(pos, label, scene, typeof(SceneAsset), false) as SceneAsset;
        if (EditorGUI.EndChangeCheck())
            prop.stringValue = scene != null
                ? Path.GetFileNameWithoutExtension(AssetDatabase.GetAssetPath(scene))
                : "";
    }
}
```

- **Editor:** authors pick a scene with a picker; the name is stored.
- **Runtime:** `SceneManager.LoadSceneAsync(config.Overworld, LoadSceneMode.Additive)`.
- **Build validator:** assert every name exists in `EditorBuildSettings.scenes`. A missing scene becomes a build failure, not a runtime error.

**Alternative:** use **Addressables** scene references (`AssetReferenceScene`), which are runtime-safe and loaded by key. Use that when scenes ship as addressable content.

### Additive loading rules

- Load/unload scenes in `IScope.Enter`/`Exit`, never ad hoc from gameplay code.
- Keep scenes **thin** — mostly GameObjects and references, little logic. Content lives in assets.
- If two people work on the same area, split it into multiple scenes to avoid merge conflicts.

## Putting it together

```
Bootstrap scene (always loaded)
  ├─ GameBootstrap   → creates RootScope + GameClock + ScopeStack, drives Tick
  ├─ Services object → AudioService sources, etc.

MainMenuScope.Enter → load MainMenu scene
  push BattleScope → load Battle scene additively → BattleSceneRoot.Initialize(root)
    push DialogOverlay → (no scene; UI overlay)
```

## Anti-patterns

- **Multiple update sources** — services reading `Time.deltaTime` directly, scattered `Update` loops. Pass `dt` through `Tick`.
- **A second pause flag** — only `GameClock.Paused` exists.
- **Unvalidated scene references** — store the scene name, provide an editor picker, and validate against Build Settings at build time.
- **Loading scenes from gameplay code** — scopes own scene loading.
- **Fat scenes** — content belongs in assets, scenes stay thin.
