# Editor Tooling

Authoring UX is the one area worth investing heavily in — it is what makes content creation fast. But compose it from existing tools; do not hand-draw inspectors.

## Use Tri-Inspector, fully

**Tri-Inspector** (free, MIT, Unity 6.0+) provides most of what a content-heavy project needs. It ships its **attributes in a runtime assembly** — so `[Required]` works directly on `Game.Definitions` definitions — and its drawers/validators in an editor assembly.

| Need | Tri-Inspector feature |
|---|---|
| Required fields, validation | `[Required]`, `[ValidateInput]`, `[InfoBox]` |
| List / grid editing | `[TableList]` |
| Edit a referenced asset inline | `[InlineEditor]` |
| Buttons, groups, tabs | `[Button]`, `[Group]`, `[DeclareTabGroup]`, `[DeclareFoldoutGroup]` |
| Dropdowns and pickers | `[Dropdown]`, `[Scene]`, `[Layer]` |
| Project-wide validation | **Tri Project Validator** (see [validation.md](validation.md)) |

Install via UPM git URL, **pinned to a tag**: `https://github.com/codewriter-packages/Tri-Inspector.git#1.15.1`. It pulls the Unity Localization package as a dependency — which this architecture already uses (a stub package exists if you don't).

> **Pin a version.** `1.x` is the stable **IMGUI** line; `2.0` is **UI-Toolkit-based and preview**. Pin a `1.x` tag unless you specifically want the 2.0 preview. Most of this page applies to both (attributes, validators, `[TableList]`); only the **content-studio window** and **custom drawers** differ, and the examples below say which line they target.

If you prefer no attribute library at all, use Unity built-ins (`OnValidate`, `[Range]`, `[Header]`) plus the custom validator. Do **not** hand-write a table grid with `EditorGUILayout`.

## The "content studio" window

One window per content domain (Abilities, NPCs, Items) that lets an author browse, search, create, and edit everything of that type in one place.

Tri-Inspector has no asset-tree window of its own, so build it yourself: a search field and `ListView` on the left, the selected asset's inspector on the right. The example below targets the **2.0 / UI-Toolkit** line (`InspectorElement`); the **1.x / IMGUI** variant is shown after it.

```csharp
public sealed class AbilityStudioWindow : EditorWindow
{
    [MenuItem("Game/Content/Abilities")]
    private static void Open() => GetWindow<AbilityStudioWindow>("Abilities");

    private readonly List<AbilityDefinition> _all = new();
    private ListView _list;
    private VisualElement _inspector;

    private void CreateGUI()
    {
        foreach (var a in LoadAll<AbilityDefinition>()) _all.Add(a);

        var search = new ToolbarSearchField();
        search.style.width = 260;
        rootVisualElement.Add(search);

        var split = new TwoPaneSplitView(0, 260, TwoPaneSplitViewOrientation.Horizontal);

        _list = new ListView(_all, 20, () => new Label(), (e, i) => ((Label)e).text = _all[i].Id);
        _list.selectionChanged += sel => Show(sel.FirstOrDefault() as AbilityDefinition);
        split.Add(_list);

        _inspector = new VisualElement { style = { flexGrow = 1 } };
        split.Add(_inspector);

        rootVisualElement.Add(split);

        search.RegisterValueChangedCallback(_ => _list.itemsSource = Filter(search.value));
    }

    private void Show(AbilityDefinition def)
    {
        _inspector.Clear();
        if (def != null) _inspector.Add(new InspectorElement(def));   // the real asset, inline
    }

    private IEnumerable<AbilityDefinition> Filter(string q) =>
        string.IsNullOrEmpty(q) ? _all : _all.Where(a => a.Id.Contains(q, StringComparison.OrdinalIgnoreCase));
}
```

Key properties:
- Editing happens on the **real asset** (via `InspectorElement`), not a copy.
- The asset's own inspector is used, so **Tri-Inspector drawers apply** (2.0 is UI-Toolkit-based). On the 1.x/IMGUI line, use an `IMGUIContainer` with `Editor.CreateEditor(def).OnInspectorGUI()` instead.
- Search filters the list.

> **On the 1.x / IMGUI line** (the default pin), the same window works **without UI Toolkit** — host the
> asset's own inspector in an `IMGUIContainer`:
> ```csharp
> private IMGUIContainer _inspector;
> private Editor _editor;   // = Editor.CreateEditor(selectedAsset); DestroyImmediate on reselect/OnDisable
>
> _inspector = new IMGUIContainer(() => { if (_editor != null) _editor.OnInspectorGUI(); });
> ```
> Editing still happens on the real asset, so Tri-Inspector's 1.x IMGUI drawers apply.

Shared types used here (`AbilityDefinition`, `IEffect`, `ContentCatalog`) are defined in [appendix/core-types.md](../appendix/core-types.md) and the architecture pages.

Do **not** reimplement a table grid. If you want a table view, put `[TableList]` on a list, or use a generic SO browser asset.

## Editors per kit

Most kits need **no custom editor** — attributes + the generic studio cover them. Only content that isn't a flat list needs a specialized surface, and it stays lean:

| Kit | Editor |
|---|---|
| definitions (stats, items, units, abilities, statuses, resources, containers, objectives) | **attributes + the generic studio** |
| [grid-and-spatial](../kits/grid-and-spatial.md) | **author in the Unity Tilemap**; a Runtime adapter reads it at load — no painter |
| [generation](../kits/generation.md) | a `[TableList]` of steps + a **"Generate preview"** button |
| [spawners-and-waves](../kits/spawners-and-waves.md) | a list with inline rows — no timeline |
| [progression](../kits/progression.md) | a list with prerequisite dropdowns — **no graph editor** |
| [world-interaction](../kits/world-interaction.md) | a **list of pages** (trigger + conditions + effects) + a scene gizmo — **no event editor or graph** |
| [effects-and-statuses](../kits/effects-and-statuses.md) | the polymorphic drawer + a text summary |

Preview tooling (see [designer-preview.md](designer-preview.md)) is the other half: it lets a designer *see* what the data produces.

## Keep editors lean

Custom editor windows are the **highest-bug-surface area** — especially for LLM-authored code (Undo, `SerializedObject`, multi-object, prefab overrides, layout, edge cases). So:

- **Unity-native authoring first** — Tilemap, prefabs, scenes. Custom painters last.
- **Declarative attributes over imperative editors** — Tri-Inspector attributes are tiny and the library renders them.
- **One generic studio**, not N bespoke windows.
- **Prefer commands that compute and show** (preview) over interactive editors. Bake to an asset **only for the headless/test path**, never during Play.
- **No Play-mode asset baking** — read authoring surfaces (e.g. the Tilemap) into memory at load (see the [grid kit](../kits/grid-and-spatial.md)); never write assets during Play.
- **No graph editors** — a flat list with dropdowns beats a graph for most content.
- **Custom windows only where nothing native exists**, and keep them to a list + a button.

## Property drawers for polymorphic data

`[SerializeReference]` lists (effects, conditions) need a type picker so each element chooses a concrete type and edits inline. Extend Tri-Inspector's model for this rather than writing a one-off. The snippet below is the **2.0 / UI-Toolkit** API; on the **1.x / IMGUI** line, write an ordinary Unity `[CustomPropertyDrawer(typeof(IEffect), true)]` instead — the goal (a type dropdown + inline concrete fields) is the same.

```csharp
[RegisterTriValueDrawer]
public sealed class EffectDrawer : TriValueDrawer<IEffect>
{
    public override VisualElement CreateElement(TriProperty property)
    {
        // type dropdown + the concrete fields, inline
    }
}
```

This is the single most valuable custom drawer in the project: it is what makes composition usable in the inspector. Write it once; every effect benefits.

## Creating content

- Mark definitions with `[CreateAssetMenu(menuName = "Game/<Thing>")]` so creation is a menu item.
- Add a **"new content" wizard** for multi-step creation (pick a template, name it, auto-fill the ID from the filename).
- Batch creation uses `AssetDatabase.StartAssetEditing()` / `StopAssetEditing()` to avoid a reimport per asset.

## Validation and the catalog

- Tri-Inspector validators surface problems in the inspector, and the **Tri Project Validator** scans the whole project (see [validation.md](validation.md)).
- The `ContentCatalog` is kept up to date by an `AssetPostprocessor` (see [content-loading.md](../architecture/content-loading.md)) — authors never edit it.

## When to write a custom `[CustomEditor]`

Only when a type needs UX that attributes and drawers cannot express — for example a special graph or a two-panel layout. Default to attributes and Tri-Inspector. A custom editor is a maintenance cost; spend it deliberately.

## Anti-patterns

- **Hand-drawn inspector grids** — reimplementing `ReorderableList`/`[TableList]` and losing custom drawers.
- **`new SerializedObject(obj)` per row per repaint** — allocation churn on every GUI event.
- **Renaming assets on every keystroke** — rename on commit, not per character.
- **`FindAssets("t:" + typeName)`** — fragile across namespaces; use `TypeCache` and typed searches.
- **No undo / no multi-object edit** — use `SerializedObject`/`Undo` properly.
- **Editor code in runtime assemblies** — tooling lives in `Game.Editor`.

## Further reading

- The **editor UX survey** in [appendix/tooling-research.md §6](../appendix/tooling-research.md) compares Tri-Inspector, Odin, NaughtyAttributes, and SaintsField, and lists off-the-shelf SO browser/spreadsheet tools.
