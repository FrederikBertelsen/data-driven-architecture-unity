# Content Model

This is the heart of the architecture. It is what makes content creation cheap and variety high.

## The core split: definition vs instance

| | Definition | Instance |
|---|---|---|
| What it is | Describes *what something is* | Tracks *what is happening now* |
| Form | `ScriptableObject` asset | Plain C# class |
| Lifetime | Shared, project-wide, immutable | Private to one owner, mutable |
| Example | "Fireball: 30 damage, applies Burn" | "this Fireball is on cooldown, cast by NPC #3" |

**Rule:** definitions are never mutated at runtime. All mutable state lives on instances.

## Definitions

A definition is a ScriptableObject holding only data:

```csharp
[CreateAssetMenu(menuName = "Game/Ability")]
public sealed class AbilityDefinition : ScriptableObject, IDefinition
{
    [Required] public string Id;
    string IDefinition.Id => Id;   // the serialized field satisfies the interface property
    public string DisplayName;
    public Sprite Icon;
    public float Cooldown = 1f;
    public float ManaCost;

    [SerializeReference] public List<ICondition> Conditions = new();
    [SerializeReference] public List<IEffect> Effects = new();
    [SerializeReference] public ITargeting Targeting;
    [SerializeReference] public ITrigger Trigger;
}
```

Notes:
- `Id` is a **stable string**, not a GUID and not the asset name at runtime.
- `[SerializeReference]` is what allows the polymorphic lists (see below).
- No runtime state, no logic beyond small helper methods.

## Composition: variety without new classes

The mechanism that delivers "a lot of variety" is `[SerializeReference]` lists of small, reusable primitives.

Define a tiny interface in `Code/Core/ContentModel/`:

```csharp
public interface IEffect
{
    void Apply(IEffectContext ctx);
}
```

`IEffectContext` is the surface an effect acts through — it keeps effects decoupled from the concrete game state:

```csharp
public interface IEffectContext
{
    ITarget Target { get; }
    void DealDamage(int amount);
    void ApplyStatus(StatusId statusId, int stacks, int duration);
    void RemoveStatus(StatusId statusId);
    bool HasStatus(StatusId statusId);
    bool HasTag(StatusTag tag);
    int  GetStat(StatId statId);
    void Push(ITarget target, int distance);
}

public interface ITarget { }   // marker; concrete targets implement it
```

The other primitives follow the same shape — each is a one-method interface implemented by small classes:

```csharp
public interface ICondition { bool IsMet(IEffectContext ctx); }
public interface ITargeting { ITarget Resolve(IEffectContext ctx); }
public interface ITrigger   { }   // marker; dispatched by concrete trigger type
// Stat changes are not an interface here — they are the StatModifier/StatBlock
// model in appendix/core-types.md (see kits/stats-and-modifiers.md).
```

> **Area abilities need multiple targets.** The canonical `Resolve` returns the single **anchor** target.
> AoE is an *effect* concern: an area effect walks the shape from the anchor (the grid kit's spatial
> context provides the cells). If a game genuinely needs a list, add a game-specific
> `IReadOnlyList<ITarget>` targeting; this primitive stays single-target.

Concrete effects implement `IEffect`:

```csharp
[Serializable]
public sealed class DamageEffect : IEffect
{
    public int Amount;
    public void Apply(IEffectContext ctx) => ctx.DealDamage(Amount);
}

[Serializable]
public sealed class ApplyStatusEffect : IEffect
{
    public StatusDefinition Status;   // a data asset (Game.Definitions); StatusDefinition.StatusId is a StatusId
    public int Duration;
    public void Apply(IEffectContext ctx) => ctx.ApplyStatus(Status.StatusId, 1, Duration);
}
```

Now content is composition, not inheritance:

```
Fireball    → [ Damage(30), ApplyStatus(Burn, 1, 2) ]
IceLance    → [ Damage(20), ApplyStatus(Chill, 1, 3) ]
ChainLight  → [ Damage(15), JumpToNearest(3) ]
```

All three are the **same class** (`AbilityDefinition`), differing only in data. Add a new kind of effect (`JumpToNearest`) and it becomes available to every ability forever.

### Adopting the content model in an existing engine

If you already have a runtime ability/part/enemy model — often **enum-driven** (`EffectType`/`TargetType`
switches) — reconcile it; do **not** keep two models. The pattern:

1. **Definitions → instances.** Keep the asset as the *definition*; add a plain-C# **instance**
   (`AbilityInstance`, `PartInstance`) built from it, holding the primitive lists
   (`ITrigger`/`ITargeting`/`ICondition`/`IEffect`). The definition stays immutable.
2. **Replace enum dispatch with the primitives.** `switch (effectType)` / `switch (targetType)` becomes
   `foreach (var e in instance.Effects) e.Apply(ctx)` and `instance.Targeting.Resolve(ctx)`, where `ctx`
   is a small adapter over your battle/actor state (`IEffectContext`). Effects stay decoupled from
   concrete types.
3. **Update the decision code.** AI/agents that scored abilities by enum (`EffectType == Recharge`)
   pattern-match the primitive instead (`effect is RechargeEffect r`). This is the fiddliest part — keep
   behaviour identical and lean on the tests.
4. **Delete the enum model** once nothing references it, and migrate the tests to assert observable
   outcomes (resource deltas) or primitive types.

Payoff is the same as for new code: a new *kind* of effect is one class, usable by every asset — no
engine change.

### The primitive categories

Most content-heavy games need a small set of these categories. Define them once in `Game.Core` and let content combine them:

| Category | Type | Examples |
|---|---|---|
| Effect | `IEffect` | damage, heal, apply status, spawn, move |
| Condition | `ICondition` | has resource, is in state, target has tag |
| Targeting | `ITargeting` | self, nearest enemy, area, all allies |
| Trigger | `ITrigger` | on cast, on hit, on actor start, on kill |
| Modifier | `StatModifier` | flat / additive / multiplicative stat changes |

Keep each primitive **small and single-purpose**. A "Fireball" is never a class; it is a list.

### How the pieces run

The ability system dispatches on the **trigger**. When the game event matching an ability's trigger kind fires, the system checks each `ICondition`, resolves the anchor via `ITargeting`, then applies each `IEffect` through a context whose `Target` is that anchor. `Resolve` itself is side-effect free.

```csharp
public sealed class OnCastTrigger : ITrigger { }   // marker type = "when this ability is cast"

// The system resolves the anchor, then calls this with a context whose Target is it.
void Fire(AbilityDefinition def, IEffectContext ctx)
{
    foreach (var c in def.Conditions) if (!c.IsMet(ctx)) return;
    foreach (var e in def.Effects) e.Apply(ctx);
}
```

A trigger is a marker type; the ability system has one dispatch path per trigger *kind* (`OnCast`, `OnHit`, `ActorStart`, `RoundEnd`, …) and calls `Fire` from whichever path matches `def.Trigger`.

A stat change is a `StatModifier` (see [appendix/core-types.md](../appendix/core-types.md) and [kits/stats-and-modifiers.md](../kits/stats-and-modifiers.md)), added to a `StatBlock` with a `Source` so it can be removed when its origin goes away:

```csharp
stats.AddModifier(new StatModifier(
    stat:  new StatId("attack"),
    op:    StatOp.Flat,
    value: 5,
    source: thisStatusInstance));   // removed via StatBlock.RemoveBySource when the status expires
```

## Core vs Definitions placement for primitives

The rule is mechanical:

- **`Game.Core`** — primitives that use only engine-agnostic types (`int`, `string`, IDs). `DamageEffect` needs only an `int`, so it lives in `Code/Core/ContentModel/Effects/` and is unit-testable without Unity.
- **`Game.Definitions`** — primitives that reference Unity types or other assets (a `Sprite`, a `StatusDefinition`, a prefab). `ApplyStatusEffect` references a `StatusDefinition` asset, so it lives in `Code/Definitions/Effects/`.

When unsure, put it in `Core/ContentModel/` if it compiles there. Moving a primitive down to `Core/ContentModel/` later is easy; pulling Unity out of `Definitions` is not.

## Definition → instance

Instances are created from definitions by the system that owns them:

```csharp
public sealed class AbilityInstance
{
    private readonly AbilityDefinition _def;
    public float CooldownRemaining;

    public AbilityInstance(AbilityDefinition def) => _def = def;

    public void Cast(IEffectContext ctx)
    {
        foreach (var effect in _def.Effects)
            effect.Apply(ctx);
    }
}
```

Add a factory method to keep construction in one place — on `AbilityDefinition`:

```csharp
// on AbilityDefinition
public AbilityInstance CreateInstance() => new AbilityInstance(this);
```

Only create an instance when there is **state to hold**. A stateless ability can be executed directly from its definition.

## Stable IDs

Every definition carries a stable `Id` string. IDs are:

- **Unique per content type** (validated).
- **Stable** — once content is referenced, the ID must not change.
- **Not the asset GUID** — GUIDs are internal and fragile across tooling.
- **Not the asset path** — paths change when files move.

Derive the ID automatically from the filename on creation (an editor tool fills it in), so authors do not type it by hand. Lock it once the content is referenced.

At runtime, IDs resolve through a **registry**:

```csharp
var ability = catalog.AbilitiesById.Get("fireball");   // by stable ID
```

Never load content by path (`Resources.Load("GameContent/Abilities/fireball")`). See [content-loading.md](content-loading.md).

## Registries and the catalog

A **`ContentCatalog`** ScriptableObject holds references to all definitions, grouped by type. A generic registry wraps it:

```csharp
public interface IDefinition { string Id { get; } }

public sealed class DefinitionRegistry<T> where T : ScriptableObject, IDefinition
{
    private readonly Dictionary<string, T> _byId = new();

    public DefinitionRegistry(IEnumerable<T> items)
    {
        foreach (var item in items) _byId[item.Id] = item;
    }

    public T Get(string id) => _byId.TryGetValue(id, out var v) ? v : null;
}
```

The catalog is **maintained automatically** by an `AssetPostprocessor` (see [content-loading.md](content-loading.md)). Authors never edit it by hand.

## Source of truth

The default in this architecture is **SO-native**: the `.asset` file *is* the source of truth, edited in Unity.

An **external-table** pipeline (author in Google Sheets/Excel/CSV, bake into SOs) is an *optional* alternative for bulk, tabular content — see [appendix/tooling-research.md §2](../appendix/tooling-research.md). If you adopt it:

- Pick **one** source of truth **per content domain** and write it down.
- Make generated assets visually distinct (`Generated/` folder, a `sourceHash` field).
- Never hand-edit generated assets.

Do not mix the two within a single domain. The main docs assume SO-native unless a domain explicitly opts into a table pipeline.

## Validation

Every definition should validate itself:

- `Id` present and unique.
- Required references assigned (`[Required]`).
- Lists non-empty where required.
- Values in sane ranges.

Enforced across the layers described in [tooling/validation.md](../tooling/validation.md) (inline, declarative, project-wide, build gate, CI).

## Anti-patterns

- **One class per content item** (`FireballAbility : Ability`) — kills variety, adds code per item.
- **Mutable fields on a definition** — editor/build divergence.
- **Deep inheritance** (`BaseEffect → DamageEffect → FireDamageEffect → FireballDamageEffect`) — use composition instead.
- **String paths / raw GUIDs as keys** — use stable IDs.
- **Hand-maintained catalogs** — automate with an `AssetPostprocessor`.

## Further reading

- The **effect/ability modeling survey** in [appendix/tooling-research.md §5](../appendix/tooling-research.md) covers the Trigger × Target × Effect × Values decomposition, SO-per-effect vs `[SerializeReference]`, and GAS-style models, with sources.
