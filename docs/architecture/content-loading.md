# Content Loading

How definitions and assets are found and loaded at runtime — without path strings, without manual reference maintenance, and without loading the whole game into memory at startup.

## Split by weight

Content falls into two weight classes, handled differently:

| Kind | Size | Mechanism |
|---|---|---|
| **Definitions** (SOs holding IDs, numbers, references) | KBs | `ContentCatalog` with direct references — loaded once, always available |
| **Heavy assets** (prefabs, textures, audio, scenes) | MBs | Addressables (or content directories) — loaded on demand |

A definition stays small. Anything large it needs is referenced by `AssetReference`, not held directly.

```csharp
public sealed class NpcDefinition : ScriptableObject, IDefinition
{
    public string Id;
    string IDefinition.Id => Id;

    public AssetReferenceGameObject Prefab;   // heavy → Addressables
    public List<AbilityDefinition> Abilities;  // light → direct references
}
```

## The ContentCatalog

A single ScriptableObject (or one per content type) holding lists of definitions (shared types in [core-types.md](../appendix/core-types.md)):

```csharp
public sealed class ContentCatalog : ScriptableObject
{
    public List<AbilityDefinition> Abilities = new();
    public List<NpcDefinition>     Npcs = new();
    public List<ItemDefinition>    Items = new();

    public DefinitionRegistry<AbilityDefinition> AbilitiesById { get; private set; }
    public DefinitionRegistry<NpcDefinition>     NpcsById { get; private set; }

    public void Build()
    {
        AbilitiesById = new DefinitionRegistry<AbilityDefinition>(Abilities);
        NpcsById      = new DefinitionRegistry<NpcDefinition>(Npcs);
        // ... build each registry
    }
}
```

Registries resolve by **stable ID**:

```csharp
var npc = catalog.NpcsById.Get("goblin_chief");
```

## Auto-syncing the catalog

**Never maintain the catalog by hand.** An `AssetPostprocessor` rebuilds it whenever a definition asset is created, moved, or deleted:

```csharp
public sealed class ContentSync : AssetPostprocessor
{
    private static void OnPostprocessAllAssets(
        string[] added, string[] moved, string[] deleted, string[] movedFrom)
    {
        if (TouchesContent(added, moved, deleted))
            ContentCatalogBuilder.RebuildAll();
    }
}
```

The builder scans the `Content/` folders, finds every definition, sorts it into the right list, and writes the catalog. Creating an asset is all an author does.

This is a documented Unity pattern; content directories explicitly recommend keeping a root asset in sync with a folder via `AssetPostprocessor`.

> **Guard against import loops.** A postprocessor runs *during* import, so (a) filter hard — react only to
> paths under your `Content/` root — and (b) avoid `AssetDatabase.SaveAssets()`/`Refresh()` inside the
> callback; mark the catalog dirty (`EditorUtility.SetDirty`) and save on a deferred editor tick. Saving
> during import can re-trigger the postprocessor in a loop.

## IDs

- IDs are derived from the filename on asset creation (an editor tool fills the `Id` field).
- IDs are validated for uniqueness by the project-wide validator.
- Once content is referenced, the ID is **locked** — renaming the asset does not change the ID (store the ID explicitly; do not recompute it from the path at runtime).

If you want renaming to be safe, an editor tool can keep the filename and the `Id` in sync in one direction, with a warning when they diverge.

## Addressables / content directories

For heavy assets:

1. Mark assets as Addressable (or place them in a content directory).
2. Reference them from definitions with `AssetReference` / `AssetReferenceT<T>`.
3. Load and release explicitly:

```csharp
var handle = def.Prefab.InstantiateAsync();
await handle.Task;
// ...
Addressables.ReleaseInstance(handle);
```

Guidance:
- **Group by what loads and unloads together**, not by type.
- **Watch for duplicated dependencies** — a ScriptableObject referenced by both an addressable asset and a scene asset can be duplicated into different bundles and diverge in a build. Keep content in one place.
- **Release** every handle; leaked handles keep bundles in memory.

### Content directories (newer Unity)

Recent Unity versions introduce **content directories** and `Loadable<T>` as a successor to Addressables for player-shipped content:

- You build from a **root asset** (a ScriptableObject) and Unity follows tracked references.
- `Loadable<T>` is an engine-native loadable reference: `bodyMesh.Load()`.
- Entries can carry **metadata read without loading** the asset.
- Keep the root asset in sync with a folder via `AssetPostprocessor`.

If your Unity version has this, prefer it. Otherwise use Addressables. The definition/catalog design above is unchanged either way.

## Startup flow

```
1. Load the ContentCatalog asset (a single Addressable or a preloaded reference).
2. catalog.Build() — build ID lookups.
3. RootScope receives the catalog; services can resolve definitions by ID.
4. Heavy assets load lazily as scopes/features need them.
```

## Anti-patterns

- **`Resources.Load` / `Resources.LoadAll`** — eager, path-string-based, bloats builds, slow startup. Do not use.
- **Loading by path string** — breaks when files move; no compile-time check.
- **A hand-maintained catalog** — forgettable; automate it.
- **Holding heavy assets directly on definitions** — everything loads at once; use `AssetReference`.
- **Raw GUIDs as cross-content keys** — use stable IDs.

## Merge conflicts

The catalog is a generated artifact. If two people regenerate it at once, **resolve by regenerating**, not by hand-merging. With a small team this is rare; per-type catalogs reduce the chance further.
