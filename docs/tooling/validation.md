# Validation

The biggest content risk is **silent breakage** — a typo'd ID, a missing reference, or a duplicate key that ships because nothing checked. Five cheap layers prevent it.

## Layer 1 — Inline, at author time

`OnValidate` on definitions, for cheap checks that show up in the inspector immediately:

```csharp
private void OnValidate()
{
    if (string.IsNullOrWhiteSpace(Id))
        Debug.LogWarning($"{name}: Id is empty", this);
    if (Effects == null || Effects.Count == 0)
        Debug.LogWarning($"{name}: has no effects", this);
}
```

Keep it fast — `OnValidate` runs on every edit.

## Layer 2 — Declarative, via Tri-Inspector

No code per field:

```csharp
[Required, ValidateInput("HasEffects", "Needs at least one effect")]
public List<IEffect> Effects;

private bool HasEffects() => Effects is { Count: > 0 };
```

Tri-Inspector renders problems directly in the inspector and can offer a **fix action**. The same attributes power the project-wide validator in Layer 3.

## Layer 3 — Project-wide scan

A menu item (or the **Tri Project Validator**) that walks all content and reports:

- **Duplicate IDs** within a content type.
- **Missing references** (null where required).
- **Empty required fields.**
- **Dangling references** (an ID that no longer resolves).

```csharp
[MenuItem("Game/Validate Content")]
private static void ValidateAll()
{
    var errors = ContentValidator.ValidateAll();
    foreach (var e in errors) Debug.LogError(e);
}
```

Run on demand, and automatically before a build. The Tri Project Validator also runs headless for CI and agents — `TriValidator.ValidateProjectAsJson()`, or `unity command tri validate_project` when the Unity Pipeline package is installed (see [agent-integration.md](agent-integration.md)).

## Layer 4 — Build gate

The important one: a build with invalid content **fails loudly** instead of shipping.

```csharp
public sealed class BuildValidator : IPreprocessBuildWithReport
{
    public int callbackOrder => 0;

    public void OnPreprocessBuild(BuildReport report)
    {
        var errors = ContentValidator.ValidateAll();
        if (errors.Count > 0)
            throw new BuildFailedException(
                "Content validation failed:\n" + string.Join("\n", errors));
    }
}
```

Also validate that every referenced scene is in the build (see [time-and-scenes.md](../systems/time-and-scenes.md)).

## Layer 5 — Repository-level checks (CI)

For reference integrity without opening the editor:

- Scan `.meta` GUIDs and asset references for broken links.
- Detect missing scripts after merges.
- Fail CI on any of the above.

This catches the class of breakage that only appears after a merge.

## What to validate

| Content | Checks |
|---|---|
| Definitions | ID present, unique, non-empty fields, required references |
| Effects/conditions | Non-null, sane values (e.g. damage ≥ 0) |
| Catalog | Every definition is reachable; no orphaned entries |
| Scenes | Referenced scenes exist and are in the build |
| Save data | Version present; migrations run cleanly |

## Anti-patterns

- **Warn-and-skip at runtime** — broken content should fail at author/build time, not silently no-op in play.
- **Fuzzy matching to paper over typos** — a symptom of unvalidated string keys; validate instead.
- **Validation only in play mode** — catch it while authoring.
- **No build gate** — invalid content reaching a build.
- **Editor-coupled validation in runtime code** — validators live in `Game.Editor`.
