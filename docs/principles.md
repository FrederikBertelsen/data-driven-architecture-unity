# Principles

The rest of the documentation is consequences of this page. Read it first.

## 1. Content is an asset; a mechanic is a class

There are two kinds of change in a game, and they must never be confused:

| Change | Cost | Mechanism |
|---|---|---|
| **Content** — a new enemy, item, ability, level, dialogue | **No code** | Author a `ScriptableObject` asset |
| **Mechanic** — a new *kind* of effect, condition, or rule | **One small class** | Add one class (+ a drawer if it needs custom inspector UX) |

If adding a new enemy requires a new class, the architecture has failed. If adding a new *kind* of damage requires editing every existing enemy, it has failed too.

**The design test:** the number of classes should track the number of *mechanics*, not the number of *content items*.

## 2. Definitions are immutable data; state lives on instances

Two distinct concepts, never merged:

- **Definition** — a `ScriptableObject`. Describes *what something is*. Shared. **Never mutated at runtime.**
- **Instance** — a plain C# class. Tracks *what is happening now* (cooldowns, charges, current values). Private to one owner.

```csharp
// Definition: shared, immutable.
public sealed class AbilityDefinition : ScriptableObject
{
    public string Id;
    public float Cooldown;
    [SerializeReference] public List<IEffect> Effects;
}

// Instance: private, mutable state.
public sealed class AbilityInstance
{
    private readonly AbilityDefinition _def;
    public float CooldownRemaining;          // state lives here, not on the asset

    public AbilityInstance(AbilityDefinition def) => _def = def;
}
```

`IEffect` and the other primitives are defined in [appendix/core-types.md](appendix/core-types.md).

Mutating a `ScriptableObject` at runtime causes the classic bug where the editor keeps the change but the build does not. **State never goes on an asset.**

## 3. Compose small pieces; don't inherit a hierarchy

Variety comes from **combining small, reusable pieces**, not from a class per variant.

An ability is not a `FireballAbility` class. It is an `AbilityDefinition` asset filled with a list of primitives:

```
Fireball (AbilityDefinition asset)
  Trigger:    OnCast
  Target:     NearestEnemy
  Conditions: HasMana(10)
  Effects:    SpawnProjectile(prefab), Damage(30), ApplyStatus(Burn, 1, 2)
```

Make a new ability by copying the asset and changing the list. Add a new *effect type* by writing one class. Both `Damage` and `ApplyStatus` work for every ability forever.

## 4. Use commodity tools for commodity problems

The project builds **four kinds of thing**, all small and bounded:

1. The **content model** (definitions, effects, IDs, catalog).
2. The **authoring tools** (editor windows, drawers, importers, validators).
3. A few **thin glue layers** where no good tool exists and the layer is genuinely small: the event bus, the save layer, the input claim stack, the logging wrapper.
4. The **foundation kits** ([kits](kits/README.md)) — the grid/stats/effects/random/turn/units building blocks that define the grid target (plus optional kits per genre).

Everything else uses an established tool:

| Problem | Use |
|---|---|
| Input | Unity Input System |
| Serialization | Newtonsoft Json.NET (Unity package) |
| Testing | Unity Test Framework / NUnit |
| Localization | Unity Localization package |
| Dialogue flow | Ink (or a similar established tool) |
| Inspector UX | Tri-Inspector (free) |
| Scene loading / assets | Addressables (or content directories) |

Do not reimplement these. Every hand-rolled framework is a permanent maintenance cost that competes with making the game.

## 5. Seams over frameworks; the compiler enforces layers

Architecture that relies **only** on discipline decays. Where the compiler can enforce a rule, use it.

- Every layer is an **assembly definition** (`.asmdef`) with a one-way reference direction.
- `Game.Core` has **no reference to UnityEngine**, so simulation logic stays headless and testable.
- `Game.Editor` is a **leaf** — runtime code *cannot* reference it, so editor-only code can never leak into a build.

Where a rule **can** be enforced by the compiler (the layer boundaries above), make violating it a **compile error**. Where it cannot — for example "definitions are immutable" — back it with validation and tooling instead of relying on discipline.

## 6. Explicit over magic

- **No reflection-based dependency injection.** Services are wired by hand in a composition root. It is more lines and it is *visible*.
- **No hidden lookups.** If an object needs a service, the service is passed to it.
- **No stringly-typed references** between content. Use stable IDs resolved through a registry, validated at authoring time.

Reflection makes dependencies invisible, failures arrive at runtime instead of compile time, and the architecture becomes impossible to reason about. The cost of writing wiring by hand is small; the cost of debugging invisible wiring is not.

## Consequences you should expect

- There is more explicit wiring code than in a reflection-based framework. This is intentional.
- Adding a new *mechanic* is one small class (plus a property drawer if it needs custom inspector UX). Adding *content* touches zero.
- Some decisions (e.g. the exact scope tree) must be made up front, because they are hardcoded rather than discovered.

## Kits & game shape

The core is genre-agnostic; a game's *shape* (time, space, state) is chosen, not baked in. The state, time, and space layers a genre needs come from [kits](kits/README.md) — the six **foundation** kits for a grid game, plus optional ones — see [game-shapes.md](architecture/game-shapes.md), which also lists the shapes this architecture does **not** take (thousands of entities → DOTS; multiplayer; physics).

## When to break these rules

- If a project grows to dozens of scopes with deep sharing, a real DI container (e.g. VContainer) earns its keep. Until then, manual wiring is simpler.
- If a subsystem's performance is proven to matter, profiling may justify deviating from a principle. Measure first.

Rules are defaults chosen for a small team building a content-heavy game. Deviate deliberately, and record why in an ADR (see [repo-hygiene.md](tooling/repo-hygiene.md)).
