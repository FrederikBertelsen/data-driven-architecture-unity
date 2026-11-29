# Serialization

**One JSON system for the whole project: Newtonsoft Json.NET.** Content is ScriptableObjects, not JSON, so JSON is only used for saves and tooling.

## The rule

- **Saves and tooling** → Newtonsoft Json.NET (`com.unity.nuget.newtonsoft-json`).
- **Content** → ScriptableObjects. Not JSON.
- **Do not use `JsonUtility`** for anything non-trivial.
- **Do not vendor a JSON library.**

## Why Newtonsoft

`JsonUtility` cannot handle:

- Dictionaries.
- Polymorphism (`[SerializeReference]`-style data).
- Nulls.
- Arbitrary nested types.

Those limits are what push teams into multiple JSON systems. Newtonsoft handles all of them, and its `JObject` covers the "dynamic/loose JSON" case that a hand-rolled parser would otherwise be written for.

```csharp
string json = JsonConvert.SerializeObject(saveFile, Formatting.Indented);
var file = JsonConvert.DeserializeObject<SaveFile>(json);
```

## Where JSON is used

| Use | Serializer |
|---|---|
| Save files | Newtonsoft |
| Editor import/export (CSV↔SO, tooling) | Newtonsoft |
| Loose/debug JSON | Newtonsoft `JObject` |

Content stays in `.asset` files. Nothing at runtime reads gameplay content from JSON.

## Versioning

Any persisted JSON (saves) carries a version and migrates forward. See [save.md](../systems/save.md).

## Anti-patterns

- **Multiple JSON systems** — the real failure mode. One serializer, one mental model.
- **`JsonUtility` plus a vendored library plus a custom flattener** — pick one.
- **Content as JSON** — use ScriptableObjects.
- **Vendored JSON/utility code** — prefer a maintained package, unless a small self-contained utility (e.g. a `PriorityQueue`) is genuinely not available in Unity's .NET profile, in which case a single frozen copy is acceptable.
