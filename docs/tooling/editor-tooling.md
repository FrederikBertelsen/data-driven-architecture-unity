# Editor Tooling

Authoring UX is the one area worth investing heavily in — it is what makes content creation fast. But compose it from existing tools; do not hand-draw inspectors.

## Use Odin (or an equivalent), fully

Odin Inspector (already commonly owned) provides most of what a content-heavy project needs:

| Need | Odin feature |
|---|---|
| List/grid editing of many assets | `[TableList]` |
| Edit a referenced asset inline | `[InlineEditor]` |
| Required fields, validation | `[Required]`, `[ValidateInput]` |
| Buttons, groups, tabs | `[Button]`, `[FoldoutGroup]`, `[TabGroup]` |
| A browsable asset window | `OdinMenuEditorWindow` |
| Serialize dictionaries / polymorphism | Odin serializer |
| Project-wide validation | Odin Validator |

If you do not use Odin, use **Tri-Inspector** (free, open source, has a CLI validator) or **UI Toolkit**. Do not hand-write a table grid with `EditorGUILayout`.

## The "content studio" window

One window per content domain (Abilities, NPCs, Items) that lets an author browse, search, create, and edit everything of that type in one place.

Build it on `OdinMenuEditorWindow`:

```csharp
public sealed class AbilityStudioWindow : OdinMenuEditorWindow
{
    [MenuItem("Game/Content/Abilities")]
    private static void Open() => GetWindow<AbilityStudioWindow>().Show();

    protected override OdinMenuTree BuildMenuTree()
    {
        var tree = new OdinMenuTree();
        foreach (var ability in LoadAll<AbilityDefinition>())
            tree.Add(ability.Id, ability);          // edit the real asset inline
        return tree;
    }
}
```

Key properties:
- Editing happens on the **real asset** (inline), not a copy.
- Uses the asset's own inspector (`[TableList]`, drawers), so your custom drawers apply.
- Search comes from the menu tree.

Shared types used here (`AbilityDefinition`, `IEffect`, `ContentCatalog`) are defined in [appendix/core-types.md](../appendix/core-types.md) and the architecture pages.

Do **not** reimplement a table grid. If you want a table view, use `[TableList]` on a list, or a generic SO browser asset.

## Property drawers for polymorphic data

`[SerializeReference]` lists (effects, conditions) need a drawer so each element picks a concrete type and edits inline. Write one reusable drawer:

```csharp
[CustomPropertyDrawer(typeof(IEffect), true)]
public sealed class EffectDrawer : PropertyDrawer
{
    // draw a type dropdown + the concrete fields
}
```

This is the single most valuable custom drawer in the project: it is what makes composition usable in the inspector. Write it once; every effect benefits.

## Creating content

- Mark definitions with `[CreateAssetMenu(menuName = "Game/<Thing>")]` so creation is a menu item.
- Add a **"new content" wizard** for multi-step creation (pick a template, name it, auto-fill the ID from the filename).
- Batch creation uses `AssetDatabase.StartAssetEditing()` / `StopAssetEditing()` to avoid a reimport per asset.

## Validation and the catalog

- Validators surface problems in the inspector (see [validation.md](validation.md)).
- The `ContentCatalog` is kept up to date by an `AssetPostprocessor` (see [content-loading.md](../architecture/content-loading.md)) — authors never edit it.

## When to write a custom `[CustomEditor]`

Only when a type needs UX that attributes and drawers cannot express — for example a special graph or a two-panel layout. Default to attributes and Odin. A custom editor is a maintenance cost; spend it deliberately.

## Anti-patterns

- **Hand-drawn inspector grids** — reimplementing `ReorderableList`/`[TableList]` and losing custom drawers.
- **`new SerializedObject(obj)` per row per repaint** — allocation churn on every GUI event.
- **Renaming assets on every keystroke** — rename on commit, not per character.
- **`FindAssets("t:" + typeName)`** — fragile across namespaces; use `TypeCache` and typed searches.
- **No undo / no multi-object edit** — use `SerializedObject`/`Undo` properly.
- **Editor code in runtime assemblies** — tooling lives in `Game.Editor`.

## Further reading

- The **editor UX survey** in [appendix/tooling-research.md §6](../appendix/tooling-research.md) compares Odin, Tri-Inspector, NaughtyAttributes, and SaintsField, and lists off-the-shelf SO browser/spreadsheet tools.
