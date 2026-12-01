# New Game Setup Guide

Follow this from top to bottom when starting a new project. By the end you will have a consistent project skeleton with enforced layers, a content pipeline, one working content type end-to-end, and validation.

Before step 1, settle the game's [shape](architecture/game-shapes.md), write the [GDD](onboarding/game-design-doc.md), and read [kits/README.md](kits/README.md) for the building blocks this project will adopt. Once the checklist at step 12 is green, generate the [agent setup](onboarding/agent-setup.md) inside the project.

Each step lists **why** so you can adapt it.

---

## 0. Prerequisites

- Unity Hub with the **latest Unity 6 LTS** (or newer) installed.
- Git and Git LFS installed.
- .NET SDK installed (for the headless `Game.Core` tests).

---

## 1. Create the Unity project

1. Unity Hub → **New project** → **Universal 2D** (or **Universal 3D**) template.
2. Use the latest Unity 6 version. Record the exact version; keep it pinned for the team.
3. Project name: whatever the game is.

---

## 2. Install packages

Window → Package Manager → install:

| Package | Source | Why |
|---|---|---|
| **Input System** | Unity registry | All input. Set "Active Input Handling" to *Input System Package*. |
| **Addressables** | Unity registry | Loading heavy assets on demand. |
| **Newtonsoft Json** (`com.unity.nuget.newtonsoft-json`) | Unity registry | Saves and tooling serialization. |
| **Test Framework** | Unity registry (usually built in) | Edit/play-mode tests. |
| **Localization** (`com.unity.localization`) | Unity registry | All game text. |
| **Tri-Inspector** | UPM git URL, pinned (`https://github.com/codewriter-packages/Tri-Inspector.git#1.15.1`) | Inspector attributes and validators. Free (MIT). Pin a `1.x` tag — `2.0` is UI-Toolkit preview. |
| **Ink Unity Integration** | UPM git URL (`https://github.com/inkle/ink-unity-integration.git#upm`) | Dialogue flow. |

> Ink is used for *flow only*. Text and localization come from the Unity Localization package. See [systems/dialog.md](systems/dialog.md).

---

## 3. Project settings

Edit → Project Settings:

- **Editor → Asset Serialization:** `Force Text`. Makes scenes/prefabs/SOs diffable. Required for a team.
- **Editor → Enter Play Mode Options:** leave defaults unless you have a reason.
- **Player → Active Input Handling:** `Input System Package`.
- **Version Control → Mode:** `Visible Meta Files`.
- **Version Control → Asset Serialization:** `Force Text`.

---

## 4. Create the folder structure

Create this layout under `Assets/`:

```
Assets/
  Code/
    Core/                ← assembly: Game.Core          (no UnityEngine)
      Common/  Stats/  ContentModel/  Abilities/  <Domain>/
    Definitions/         ← assembly: Game.Definitions   (definition SOs + catalog)
      Types/  Effects/  Registries/  Config/
    Runtime/             ← assembly: Game.Runtime
    Editor/              ← assembly: Game.Editor
  Content/               ← authored assets (definition SOs, ink, data). No code.
  Art/  Audio/  Scenes/  Prefabs/  Settings/
  Plugins/               ← native plugins / DLLs (Unity special folder)
  ThirdParty/            ← vendored source/assets from .unitypackage / Asset Store
  Tests/
    EditMode/            ← assembly: Game.Tests.EditMode   (must live under Assets/)
    PlayMode/            ← assembly: Game.Tests.PlayMode            (must live under Assets/)

Tests/                   ← OUTSIDE Assets/ (Unity ignores it — no asmdef, no import)
  Core.Tests/            ← standalone NUnit .csproj (no Unity)
```

The top level is **kinds of building block**, consistently — `Code/`, `Content/`, `Art/`, `Audio/`, `Scenes/`, `Prefabs/`, `Settings/` — not a mix of provenance and kind. Code lives in `Code/`, content in `Content/`; never mix them. `Code/` is deliberately not `Scripts/`: the unit of composition here is a plain class, most of which is never attached to a GameObject. UPM packages live under `Packages/` (outside `Assets/`); an Asset Store / `.unitypackage` import goes to `Assets/ThirdParty/<Name>/`, never into the project folders. See [architecture/assemblies-and-folders.md](architecture/assemblies-and-folders.md#where-does-this-file-go) for the placement ladder.

> **Why `Core.Tests` is outside `Assets/`:** asmdefs (EditMode/PlayMode) must live under `Assets/`, but a
> *standalone* `.csproj` must not — without an asmdef, its test `.cs` files would land in Unity's default
> assembly and fail to compile. So the headless project sits at the repo root and compiles the `Game.Core`
> sources via a wildcard. See [tooling/unity-and-dotnet.md](tooling/unity-and-dotnet.md).

---

## 5. Create the assemblies (asmdefs)

Right-click each code folder → **Create → Assembly Definition**. Name and configure them exactly as below. Clear **Auto Referenced** on all of them so references are explicit.

| Assembly | Folder | References | Must NOT reference |
|---|---|---|---|
| `Game.Core` | `Code/Core/` | *(none — no Unity)* | UnityEngine, UnityEditor, Game.Definitions, Game.Runtime, Game.Editor |
| `Game.Definitions` | `Code/Definitions/` | `Game.Core`, Tri-Inspector attributes | Game.Runtime, Game.Editor |
| `Game.Runtime` | `Code/Runtime/` | `Game.Core`, `Game.Definitions` | Game.Editor |
| `Game.Editor` | `Code/Editor/` | `Game.Core`, `Game.Definitions`, `Game.Runtime` | — |
| `Game.Tests.EditMode` | `Assets/Tests/EditMode/` | all | — |
| `Game.Tests.PlayMode` | `Assets/Tests/PlayMode/` | all | — |

`Tests/Core.Tests/` is **not** an asmdef — it is a standalone `.csproj` at the **repo root, outside `Assets/`** (step 11). Also add third-party assemblies to the relevant references: Tri-Inspector **attributes** to `Game.Definitions` (definitions use `[Required]`), Tri-Inspector's editor assemblies to `Game.Editor`, and Ink to `Game.Runtime`.

> **Notes that will bite otherwise:** (1) `Game.Core` is compiled by **Unity's** C# 9 compiler — keep it C# 9-compatible (no file-scoped namespaces, `record struct`, collection expressions, `global using`) and avoid BCL types missing from netstandard2.1 (`PriorityQueue<,>`, `System.Text.Json`). See [tooling/unity-and-dotnet.md](tooling/unity-and-dotnet.md). (2) Reference **precompiled** assemblies (e.g. `Newtonsoft.Json`) by name in an asmdef; if `Game.Core` needs one, it becomes a Core dependency.

**Why:** the reference table is the architecture. `Game.Core` cannot see Unity, so simulation logic is portable and headless-testable. `Game.Runtime` cannot see `Game.Editor`, so editor code can never leak into a build. Both are enforced by the compiler.

See [architecture/assemblies-and-folders.md](architecture/assemblies-and-folders.md).

---

## 6. Repo hygiene

Create these at the repository root:

**`.gitignore`** (Unity). If you start from a general C#/VS template, **un-ignore Unity's pieces** — a
template's package rule silently drops the manifest and every `.meta`:
```
[Ll]ibrary/
[Tt]emp/
[Oo]bj/
[Bb]uild/
[Bb]uilds/
[Ll]ogs/
[Uu]serSettings/

# Unity regenerates these; do not commit them…
*.csproj
*.sln
# …but the hand-written headless test project must be committed:
!Tests/**/*.csproj
# A C# template would also ignore these — they MUST be tracked:
!Packages/
!Packages/**
!**/*.meta
```

**`.gitattributes`** (Unity YAML merge + LFS):
```
*.cs text diff=csharp
*.unity   merge=unityyamlmerge
*.prefab  merge=unityyamlmerge
*.asset   merge=unityyamlmerge
*.meta    merge=unityyamlmerge

*.png  filter=lfs diff=lfs merge=lfs -text
*.psd  filter=lfs diff=lfs merge=lfs -text
*.wav  filter=lfs diff=lfs merge=lfs -text
*.fbx  filter=lfs diff=lfs merge=lfs -text
```

Configure the `unityyamlmerge` driver (see [tooling/repo-hygiene.md](tooling/repo-hygiene.md)).

Commit `.meta` files **always**. They hold the GUIDs every reference depends on.

---

## 7. Create the runtime skeleton

Create these in `Code/Runtime/`. Together they compile into a consistent bootstrap.

**`Bootstrap/RootScope.cs`** — global services, created once:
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

**`Bootstrap/IScope.cs`** and **`Bootstrap/ITickable.cs`**:
```csharp
public interface IScope { void Enter(); void Exit(); void Tick(float dt); }
public interface ITickable { void Tick(float dt); }
```

**`Bootstrap/GameClock.cs`** — the single pause owner:
```csharp
public sealed class GameClock
{
    public bool Paused { get; private set; }
    public void Pause()  { Paused = true;  Time.timeScale = 0f; }
    public void Resume() { Paused = false; Time.timeScale = 1f; }
}
```

**`Bootstrap/ScopeStack.cs`** — active scopes + ticking:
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

**`Bootstrap/SceneRoot.cs`** and **`Bootstrap/SceneActor.cs`** — per-scene injection:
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

public abstract class SceneActor : MonoBehaviour
{
    public void Init(RootScope root, SceneRoot scene) => OnActorInitialized(root, scene);
    protected virtual void OnActorInitialized(RootScope root, SceneRoot scene) { }
}
```

**`Bootstrap/GameBootstrap.cs`** — the one entry-point MonoBehaviour, placed in the bootstrap scene:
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

The full type set is collected in [appendix/core-types.md](appendix/core-types.md). The design rationale is in [architecture/runtime-composition.md](architecture/runtime-composition.md).

---

## 8. Create the content pipeline

1. Create `Code/Definitions/Registries/ContentCatalog.cs` — a ScriptableObject holding lists of definitions (one list per content type), plus a `DefinitionRegistry<T>` per type. See [architecture/content-loading.md](architecture/content-loading.md).
2. Create the `ContentCatalog` **asset** in `Content/` and assign it to `GameBootstrap`'s `_catalog` field in the bootstrap scene.
3. Create `Code/Editor/ContentSync.cs` — an `AssetPostprocessor` that rebuilds the catalog whenever a definition asset is added, moved, or deleted. This removes all manual reference maintenance.
4. Create the `Content/` subfolders for each content type (e.g. `Content/Abilities/`).

---

## 9. Build one content type end-to-end

Do not build the whole game's content model up front. Build **one** content type all the way through, then repeat the recipe. This proves the pattern.

Pick a genre-agnostic type (e.g. an **Ability**). For it:

1. **A definition SO** in `Code/Definitions/Types/`:
   ```csharp
   [CreateAssetMenu(menuName = "Game/Ability")]
   public sealed class AbilityDefinition : ScriptableObject, IDefinition
   {
       [Required] public string Id;
       string IDefinition.Id => Id;   // serialized field satisfies the interface property
       public float Cooldown = 1f;
       [SerializeReference] public List<IEffect> Effects = new();
   }
   ```
2. **An effect primitive** — `IEffect` and `IEffectContext` in `Code/Core/ContentModel/`, plus one concrete effect (`DamageEffect` in `Code/Core/ContentModel/Effects/` because it needs no Unity types).
3. **A property drawer** in `Code/Editor/Drawers/` so effects edit inline.
4. **A runtime instance** in `Code/Runtime/` (plain C#) that holds cooldown state.
5. **An editor window** ("Ability Studio") listing all abilities — a UI Toolkit `EditorWindow` with Tri-Inspector drawers. See [tooling/editor-tooling.md](tooling/editor-tooling.md).
6. **A catalog list + registry** so the ability is discoverable by ID at runtime.

Now adding an ability = authoring an asset. Adding a *kind* of effect = one class + its drawer. That is the whole architecture in miniature.

The exact steps are in [guides/recipes.md](guides/recipes.md).

---

## 10. Add validation

1. `OnValidate` on definitions for cheap checks (missing ID, empty lists).
2. Tri-Inspector validators (`[Required]`, `[ValidateInput]`) for declarative rules.
3. A **project-wide validator** (menu item or the **Tri Project Validator**) that scans all content: duplicate IDs, missing references.
4. A **build gate** implementing `IPreprocessBuildWithReport` that throws `BuildFailedException` when content is invalid.

See [tooling/validation.md](tooling/validation.md).

---

## 11. Add testing

1. Create `Tests/Core.Tests/Core.Tests.csproj` — a standalone NUnit project that compiles the `Game.Core` sources via a wildcard and runs **without Unity**. See [tooling/testing.md](tooling/testing.md) for the exact `.csproj` and the `.gitignore` caveat.
2. Add Unity Test Framework tests in `Assets/Tests/EditMode/` and `Assets/Tests/PlayMode/` for anything touching the engine.

Do not write a custom test runner.

---

## 12. Setup checklist

- [ ] Unity 6 pinned; Force Text serialization on.
- [ ] Packages installed (Input System, Addressables, Newtonsoft, Localization, Tri-Inspector, Ink, Test Framework).
- [ ] Folder structure created; `Content/` separate from code.
- [ ] Four code assemblies + test assemblies created with the correct reference directions.
- [ ] `.gitignore` / `.gitattributes` / LFS in place; `.meta` files committed; headless test `.csproj` un-ignored.
- [ ] `RootScope`, `GameClock`, `ScopeStack`, `IScope`, `ITickable`, `SceneRoot`, `SceneActor`, `GameBootstrap` exist and the bootstrap scene runs.
- [ ] `ContentCatalog` + `ContentSync` `AssetPostprocessor` exist; the catalog asset is assigned to `GameBootstrap`.
- [ ] One content type works end-to-end (definition → effect → drawer → instance → studio window → catalog).
- [ ] Validation layers + build gate in place.
- [ ] Headless `Game.Core` test project + Unity test assemblies in place.
- [ ] `CONTEXT.md` (glossary) and the ADR folder created.

Once the checklist is green, the architecture is in place. Everything after that is content and mechanics — not infrastructure.
