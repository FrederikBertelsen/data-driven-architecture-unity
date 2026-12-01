# Recipes

Step-by-step procedures for the tasks you will do repeatedly. Follow these exactly; they keep the architecture consistent.

---

## Recipe: Add content (no code)

For an existing content type (e.g. an ability):

1. In the **content studio window** (`Game/Content/Abilities`), click **New** (or create the asset via `Assets/Create/Game/Ability`).
2. Name it. The tool fills `Id` from the filename.
3. Fill the fields: trigger, targeting, conditions, effects.
4. Done. The `AssetPostprocessor` adds it to the catalog automatically.

No code. This is the path that must stay open for every content type.

---

## Recipe: Add a new effect / condition / mechanic (one class)

1. **Define the class** in `Code/Definitions/Effects/` (or `Code/Core/ContentModel/Effects/` if it needs no Unity types):

```csharp
[Serializable]
public sealed class KnockbackEffect : IEffect
{
    public int Distance = 1;
    public void Apply(IEffectContext ctx) => ctx.Push(ctx.Target, Distance);
}
```

2. **Ensure the context exposes what it needs.** If `ctx.Push` does not exist, add it to `IEffectContext` and implement it in `Game.Core`.

3. **Verify the drawer picks it up.** The `[CustomPropertyDrawer(typeof(IEffect), true)]` drawer (see [editor-tooling.md](../tooling/editor-tooling.md)) automatically lists new `IEffect` types. No registration needed.

4. **Test it** — in `Tests/Core.Tests` if the class lives in `Core` (pure logic), otherwise in edit-mode tests.

5. Done. The effect is now available to every ability, forever.

That is the "new capability" path: one small class, plus the context method it needs.

---

## Recipe: Add a new content type

1. **Create the definition** in `Code/Definitions/Types/`:

```csharp
[CreateAssetMenu(menuName = "Game/Item")]
public sealed class ItemDefinition : ScriptableObject, IDefinition
{
    [Required] public string Id;
    string IDefinition.Id => Id;   // serialized field satisfies the interface property
    public string DisplayName;
    public Sprite Icon;
    public int Value;
}
```

2. **Add a list to `ContentCatalog`** and a `DefinitionRegistry<ItemDefinition>`.

3. **Update `ContentSync`** to include the new content folder.

4. **Add validation** (unique IDs, required fields).

5. **Create the content folder** `Content/Items/`.

6. **Add a studio window** (or extend a generic browser) — `ItemStudioWindow`.

7. **Add a runtime instance** if the type has state (e.g. `ItemInstance`), otherwise use the definition directly.

> Adding a **content type** is a one-time structural change (like adding a system), not a per-item cost. Once the type exists, adding items of it is the zero-code path in "Add content".

---

## Recipe: Add a system / service

1. **Decide its home** by the lowest-common-ancestor rule (see [runtime-composition.md](../architecture/runtime-composition.md#where-does-a-service-live)):

   - Global → `RootScope`.
   - Per-mode → a scope.
   - UI over the active mode → an overlay.

2. **Write the service** as a plain C# class (or MonoBehaviour only if it needs the scene):

```csharp
public sealed class CraftingService
{
    private readonly EventBus _bus;
    public CraftingService(EventBus bus) => _bus = bus;
    public bool TryCraft(RecipeDefinition recipe) { /* ... */ }
}
```

3. **Wire it by hand** in the owner's constructor:

```csharp
Crafting = new CraftingService(root.Bus);
```

4. **If it needs per-frame work**, implement `ITickable` and register it via `Track()` at construction (see [runtime-composition.md](../architecture/runtime-composition.md#ticking-one-source-one-pause)).

5. **Expose events** for consumers (local `event` preferred; bus for cross-cutting).

6. **Add a save section** if it has persistent state (see below).

---

## Recipe: Add a scope

Only when a group of services and scenes has a genuinely different lifetime.

1. **Create the scope** in `Code/Runtime/Scopes/`:

```csharp
public sealed class ArenaScope : IScope
{
    private readonly RootScope _root;
    private readonly List<ITickable> _ticks = new();
    public ArenaService Arena { get; }

    public ArenaScope(RootScope root)
    {
        _root = root;
        Arena = Track(new ArenaService(root.Bus));
    }

    public void Enter() { /* load scene, spawn */ }
    public void Exit()  { /* unload, dispose */ }
    public void Tick(float dt) { for (int i = 0; i < _ticks.Count; i++) _ticks[i].Tick(dt); }

    private T Track<T>(T s) where T : class { if (s is ITickable u) _ticks.Add(u); return s; }
}
```

2. **Register its scene** — add the scene name to [`SceneConfig`](../systems/time-and-scenes.md#scene-references) and the scene itself to Build Settings (the build validator checks they match).

3. **Push/pop it** from wherever the transition happens:

```csharp
stack.Pop(currentScope);
stack.Push(new ArenaScope(root));
```

---

## Recipe: Add an event

1. **Choose the channel** (see [events.md](../architecture/events.md#when-to-use-which)):
   - Sender can reference the receiver → **local `event`**.
   - Cross-cutting, sender must not know → **bus**.

2. **Local event:**

```csharp
public event Action<Item> ItemAdded;
ItemAdded?.Invoke(item);
```

3. **Bus event** — define a struct in `Game.Core` (or `Game.Runtime` if it references Unity) events folder:

```csharp
public readonly struct ItemPickedUp { public readonly string ItemId; }
```

Publish and subscribe:

```csharp
bus.Publish(new ItemPickedUp(id));
bus.Subscribe<ItemPickedUp>(OnPickedUp);
```

4. **Pair subscribe/unsubscribe** in the consumer's enable/disable (or constructor/dispose).

---

## Recipe: Add a world event

1. **Create a `WorldEventDefinition` asset** (`Assets/Create/Game/World Event`). Fill its `Pages` — each page is a trigger, a condition list, and an effect list:

   ```
   Page 0  Trigger: OnInteract
           Conditions: NotFlagSet("doorOpened")
           Effects:    ShowDialog("door_locked"), SetFlag("doorOpened", true)
   ```
   Use `Once` for one-shot pages; leave it off for repeatable ones. There is no event-command list — compose conditions and effects.

2. **Place it in the scene** — add a `MapEventController`, assign the definition, and set its cell (or owning unit). The gizmo shows where it lives. At `scope.Enter()` it registers with the `WorldEventIndex`, exactly like the grid kit's `TilemapReader`.

3. **Wire the step** — feed `MoveCommand`/`InteractCommand` from the input system into `WorldEventSystem.Step`, and hand each `WorldEventResult` to `WorldEventRunner` (dialog, audio, shop, encounter).

4. **Test it headless** — build a `WorldEventIndex` + `WorldEventSystem` in `Tests/Core.Tests`, step the commands, and assert the fired events and the queued intents. See the kit's test list.

---

## Recipe: Add a save section

1. **Implement `ISaveable`** on the service — the same `CraftingService` from the system recipe, gaining the interface:

```csharp
public sealed class CraftingService : ISaveable
{
    // ... existing members from the system recipe ...

    public string SaveKey => "crafting";
    public int LoadPriority => 20;
    private List<string> _knownRecipes = new();

    public object CaptureState() => new CraftingSave { Known = _knownRecipes };
    public void RestoreState(object state) => _knownRecipes = ((CraftingSave)state).Known;
}

[Serializable] public sealed class CraftingSave { public List<string> Known; }
```

2. **Register it** with the save service when the service is created, and unregister it when destroyed:

```csharp
root.Save.Register(crafting);      // on creation (e.g. in the owner's constructor)
root.Save.Unregister(crafting);    // on teardown (e.g. in IScope.Exit)
```

See [save.md](../systems/save.md#saveservice-and-registration).

3. **If the schema changes**, add a migration and bump the save version (see [save.md](../systems/save.md#versioning-and-migration)).

---

## Recipe: Add an editor window

1. **Prefer attributes and Tri-Inspector** over a custom window.
2. If a window is genuinely needed, build it as a UI Toolkit `EditorWindow` (see [editor-tooling.md](../tooling/editor-tooling.md)).
3. Put it in `Code/Editor/Windows/`.
4. Edit the **real assets inline**; do not copy.
5. Add a `[MenuItem]` entry under `Game/Content/...`.

---

## Recipe: Add a validation rule

1. Cheap field checks → `OnValidate` or Tri-Inspector `[ValidateInput]`.
2. Cross-asset checks (unique IDs) → the project-wide `ContentValidator`.
3. Anything that must block a build → it is already covered, because the build gate runs the validator.

---

## The two paths, summarized

| You want to... | You write... |
|---|---|
| Add content | nothing — an asset |
| Add a mechanic | one class + (maybe) one context method |
| Add a system | one service class + one wiring line |
| Add a mode | one scope class + a scene reference |
| Add a signal | one struct or one `event` |
| Add persistence | one `ISaveable` implementation |
| Add a screen | one view + one overlay scope |

If any of these requires editing many existing files, stop and reconsider — the architecture is meant to keep each of these a local change. (This applies to **per-item** costs: adding a new content *type* or *system* is a one-time structural change — see the note under [Add a new content type](#recipe-add-a-new-content-type).)
