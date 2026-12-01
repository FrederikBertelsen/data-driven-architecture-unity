# Events & Communication

Two channels, for two different jobs. Use the right one.

> **World events are content, not bus events.** The [world-interaction kit](../kits/world-interaction.md) models in-game interactions (doors, NPCs, triggers) as data. That “world event” is unrelated to this `EventBus`; the two are different things with an overlapping word.

> **Why a hand-written bus is acceptable here.** A typed, ~40-line `EventBus` is one of the small glue layers this architecture builds deliberately (see [principles.md §4](../principles.md#4-use-commodity-tools-for-commodity-problems)). It is *not* the "event library" the [anti-patterns page](../guides/anti-patterns.md) refuses: it has no asset graph, no code generation, and no editor surface — it is a `Dictionary<Type, List<Delegate>>` and nothing more. Prefer local C# events first; use the bus only for cross-cutting signals.

## Channel 1 — Local events (the default)

A service exposes a normal C# `event` for things **it owns**:

```csharp
public sealed class InventoryService
{
    private readonly List<Item> _items = new();

    public event Action<Item> ItemAdded;
    public event Action<Item> ItemRemoved;

    public void Add(Item item)
    {
        _items.Add(item);
        ItemAdded?.Invoke(item);
    }

    public bool TryBuy(string itemId) { /* business logic */ return true; }
}
```

Consumers subscribe directly:

```csharp
inventory.ItemAdded += OnItemAdded;
```

Why this is the default:
- **Scoped to the object's lifetime** — no global state.
- **Explicit** — you can see who depends on what.
- **Easy to test** — create the service, subscribe, assert.

Use this whenever the sender can hold a reference to the receiver (which is most of the time).

## Channel 2 — The bus (cross-cutting only)

For signals where the **sender must not know who cares** — achievements, quests, analytics, audio, tutorial hints.

```csharp
public sealed class EventBus
{
    private readonly Dictionary<Type, List<Delegate>> _subs = new();

    public void Subscribe<T>(Action<T> handler)
    {
        if (!_subs.TryGetValue(typeof(T), out var list))
            _subs[typeof(T)] = list = new List<Delegate>();
        list.Add(handler);
    }

    public void Unsubscribe<T>(Action<T> handler)
    {
        if (_subs.TryGetValue(typeof(T), out var list))
            list.Remove(handler);
    }

    public void Publish<T>(T evt)
    {
        if (!_subs.TryGetValue(typeof(T), out var list)) return;
        // Snapshot so subscribers may unsubscribe during publish.
        var snapshot = list.ToArray();
        foreach (var d in snapshot) ((Action<T>)d).Invoke(evt);
    }
}
```

Events are **small structs**, grouped by domain:

```csharp
public readonly struct EnemyKilled   { public readonly string EnemyId; }
public readonly struct LevelCompleted{ public readonly string LevelId; }
public readonly struct ItemPickedUp { public readonly string ItemId; }
```

Publish / subscribe:

```csharp
bus.Publish(new EnemyKilled("goblin"));       // sender
bus.Subscribe<EnemyKilled>(OnEnemyKilled);    // listener
```

## The rules

### The bus is an instance, injected — never `static`

Created once in `RootScope` and passed to whoever needs it.

- **One owner, clear lifetime.**
- **No code anywhere can secretly publish.**
- **Tests can create a fresh bus.**

A `static` bus is the same trap as any global: hidden coupling, ordering you cannot see, and cleanup you cannot guarantee.

### Events are structs

No heap allocation per event. Cheap to publish.

### Subscribe and unsubscribe are always paired

```csharp
void OnEnable()  => bus.Subscribe<EnemyKilled>(OnEnemyKilled);
void OnDisable() => bus.Unsubscribe<EnemyKilled>(OnEnemyKilled);
```

Miss the unsubscribe and a destroyed listener stays on the bus, throwing on the next event. For services (not MonoBehaviours), pair subscribe in the constructor with unsubscribe in `Dispose`.

## When to use which

| Use | When |
|---|---|
| **Local `event`** | The sender can reference the receiver. The common case. |
| **Bus** | Cross-cutting: the sender must not know the listener. |

**Rule of thumb:** if the sender can hold a direct reference, use a local `event`. Reach for the bus only when it cannot.

If you find yourself publishing many events through the bus, check whether those senders and receivers actually have a direct relationship — often they do, and a local event is clearer.

## Naming

- Event structs: `<Subject><PastTense>` — `EnemyKilled`, `LevelCompleted`, `ItemPickedUp`.
- Local events: named for the fact that happened — `ItemAdded`, `LineShown`, `Ended`.
- Handler methods that subscribe: `On<Thing>` — `OnItemAdded`, `OnLineShown`.
- Group bus events by domain in folders or namespaces (`Events/Combat/`, `Events/Progression/`).

## Anti-patterns

- **A `static` global bus** — hidden coupling; use an injected instance.
- **Untracked subscriptions** — always pair subscribe with unsubscribe.
- **The bus as a dumping ground** — if two objects have a direct relationship, use a local event.
- **Events carrying logic** — events are data; behavior belongs to the receiver.
- **Mutable state inside event structs** — keep them readonly.
