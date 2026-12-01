# Save / Load

A small, explicit save system: services register themselves, each owns its own data, the file is versioned and written atomically.

## The model

- Each service with persistent state implements **`ISaveable`**.
- Services **register** with the `SaveService`.
- The save service collects one **section** per saveable.
- Sections are keyed by a **stable key**, not the type name.
- The whole file is serialized with **Newtonsoft Json.NET**.
- The file carries a **version** and migrates forward.

## ISaveable

```csharp
public interface ISaveable
{
    string SaveKey { get; }     // stable, explicit — NOT the type name
    int LoadPriority { get; }   // lower loads first
    object CaptureState();      // return a serializable DTO
    void RestoreState(object state);
}
```

Example:

```csharp
public sealed class InventoryService : ISaveable
{
    public string SaveKey => "inventory";
    public int LoadPriority => 10;

    private List<ItemStack> _items = new();

    public object CaptureState() => new InventorySave { Items = _items };
    public void RestoreState(object state) => _items = ((InventorySave)state).Items;
}

[Serializable] public sealed class InventorySave { public List<ItemStack> Items; }
```

Why a DTO instead of serializing the service directly: the save format becomes explicit and versionable, independent of internal fields.

Kit state registers the same way. Each owner saves its own section with a bare lowercase key — flags `"flags"`, containers `"inventory"`, objectives `"objectives"`, resources `"resources"`, units/occupancy `"units"`/`"occupancy"`, RNG `"rng"`, spawners `"spawners"`, generation `"generation"`, progression `"progression"`/`"progression-run"`, world events `"world-events"`, and Ink `"dialog"`.

## SaveService and registration

```csharp
public sealed class SaveService
{
    private const int CurrentVersion = 1;
    private readonly List<ISaveable> _saveables = new();

    public void Register(ISaveable s)   => _saveables.Add(s);
    public void Unregister(ISaveable s) => _saveables.Remove(s);

    public void Save(string path)
    {
        var file = new SaveFile { Version = CurrentVersion };
        foreach (var s in _saveables)
            file.Sections[s.SaveKey] = s.CaptureState();
        AtomicWrite(path, JsonConvert.SerializeObject(file, Formatting.Indented));   // see "Writing safely"
    }

    public void Load(string path)
    {
        var file = JsonConvert.DeserializeObject<SaveFile>(File.ReadAllText(path));
        file = Migrate(file);
        foreach (var s in _saveables.OrderBy(s => s.LoadPriority))
            if (file.Sections.TryGetValue(s.SaveKey, out var state))
                s.RestoreState(state);
    }
}

public sealed class SaveFile
{
    public int Version;
    public Dictionary<string, object> Sections = new();
}
```

> **Newtonsoft needs `TypeNameHandling` here.** Sections are stored as `object`, so on load Newtonsoft
> would hand you a `JObject`, not your DTO — and `RestoreState((InventorySave)state)` would throw.
> Configure the serializer with `TypeNameHandling.Auto` (writes `$type` only for `object`-typed values)
> so each section round-trips to its concrete DTO:
> ```csharp
> var settings = new JsonSerializerSettings { Formatting = Formatting.Indented, TypeNameHandling = TypeNameHandling.Auto };
> JsonConvert.SerializeObject(file, settings);
> ```
> Local single-player saves only — type-name handling is not safe for untrusted input.

**Registration is explicit, at construction.** A service that lives in Root registers in `RootScope`:

```csharp
public RootScope(ContentCatalog catalog)
{
    // ...
    Save = new SaveService();
    Save.Register(/* root-level saveable services */);
}
```

A service that lives in a scope registers when the scope is created and unregisters on exit:

```csharp
public BattleScope(RootScope root)
{
    _root = root;
    Progress = new BattleProgress();
    root.Save.Register(Progress);          // registered on Enter/construction
}

public void Exit() => _root.Save.Unregister(Progress);
```

Rules:
- **Register what you create; unregister when it dies.** Same pattern as ticking.
- Only services with **persistent** state register. Transient state does not.
- Sections are keyed by `SaveKey`, so renaming a class never breaks a save.

## The save file

```json
{
  "Version": 3,
  "Sections": {
    "inventory": { "Items": [ ... ] },
    "flags": { "doorOpened": true, "goldBanked": 340 },
    "objectives": { "Progress": { ... } },
    "resources": { "gold": 340 },
    "units": { "Units": [ ... ] },
    "occupancy": { "Cells": [ ... ] },
    "progression": { "Unlocked": [ ... ] },
    "world-events": { "Done": [ ... ] },
    "rng": { "Seed": 12345, "Streams": [ ... ] },
    "spawners": { "Waves": [ ... ] },
    "generation": { "Seed": 12345 },
    "progression-run": { "Unlocked": [ ... ] },
    "dialog": { "StoryState": "..." }
  }
}
```

- **`Version`** — an integer bumped whenever the schema changes.
- **`Sections`** — a dictionary keyed by `SaveKey` (the lowercase strings above are save keys, not type names). Use a serializer that supports dictionaries and polymorphism (Newtonsoft), not `JsonUtility`.
- Field names are serialized as-is (Newtonsoft default is PascalCase); add a `CamelCasePropertyNamesContractResolver` if you prefer camelCase.

## Writing safely

Write atomically so a crash mid-write cannot corrupt the save:

1. Write to `save.tmp`.
2. On success, move the existing `save.json` to `save.bak`.
3. Move `save.tmp` to `save.json`.

```csharp
File.WriteAllText(tmpPath, json);
if (File.Exists(savePath)) File.Replace(tmpPath, savePath, bakPath);
else File.Move(tmpPath, savePath);
```

## Loading

1. Read the file.
2. Read `version`.
3. Run **migrations** from the stored version up to the current version.
4. Restore sections in `LoadPriority` order.
5. Missing sections are skipped (a new service simply starts fresh).

## Versioning and migration

Keep migrations explicit and ordered:

```csharp
private SaveFile Migrate(SaveFile file)
{
    if (file.Version < 2) { /* v1 -> v2 */ file.Version = 2; }
    if (file.Version < 3) { /* v2 -> v3 */ file.Version = 3; }
    return file;
}
```

Rules:
- **Never reuse a version number.**
- **Never delete a migration** — old saves must keep working.
- **Adding a field** does not require a migration if the default is correct.
- **Renaming/removing a field** does require one.
- Keep **save versioning separate from content versioning** — they change for different reasons.

## Serializer

Use **Newtonsoft Json.NET** (`com.unity.nuget.newtonsoft-json`):

- Handles dictionaries, polymorphism, and nulls — everything `JsonUtility` cannot.
- One serializer for the whole project. Do not mix multiple JSON systems.

See [tooling/serialization.md](../tooling/serialization.md).

## Should you use a save asset?

A dedicated save package (e.g. Easy Save) is worth it only if you need its **extras** — encryption, cloud sync, multiple platforms, spread formats. For basic save/load, a thin layer over Newtonsoft plus `ISaveable` is simpler, has no lock-in, and is about 100 lines. It also gives you the structure (sections, keys, versions, migrations) that a save package does not provide — you would build that on top regardless.

## Anti-patterns

- **Keying sections by type name** — renaming a class breaks old saves.
- **`JsonUtility`** — cannot handle dictionaries/polymorphism; leads to multiple JSON systems.
- **No version number** — any schema change breaks existing saves silently.
- **Non-atomic writes** — a crash mid-save corrupts the file.
- **Serializing services directly** — couples the save format to internal fields.
- **Storing runtime state on definitions** — see [principles.md](../principles.md).
