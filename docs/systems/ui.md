# UI

One rule drives everything:

> **UI reads state and raises intents. It never owns game logic.**

## The rule

- **Reads:** UI renders from data it is given and re-renders when an event fires.
- **Intents:** a button click raises an event. It does **not** call into game systems directly.

A view does **not** hold game services. Services are plain C# (or `MonoBehaviour`), and most cannot be assigned in the inspector — a `[SerializeField] private Inventory` field would not serialize. Instead, a small **presenter** connects a service to a view.

## View + presenter

The view is a dumb `MonoBehaviour`: it renders a view model and raises intents.

```csharp
public sealed class InventoryView : MonoBehaviour
{
    public event Action<string> BuyClicked;   // intent out: item id

    private readonly List<ItemVm> _items = new();
    private string _selectedId;

    public void Render(IReadOnlyList<ItemVm> items)
    {
        _items.Clear();
        _items.AddRange(items);
        // redraw from _items
    }

    private void OnBuyButton() => BuyClicked?.Invoke(_selectedId);
}
```

The presenter is plain C#: it holds the service, subscribes to its events, and wires the view.

```csharp
public sealed class InventoryPresenter : IDisposable
{
    private readonly InventoryService _inventory;
    private readonly InventoryView _view;

    public InventoryPresenter(InventoryService inventory, InventoryView view)
    {
        _inventory = inventory;
        _view = view;

        _inventory.ItemAdded += OnChanged;   // subscribe
        _view.BuyClicked += OnBuy;           // intent in
        _view.Render(BuildVm());
    }

    private void OnChanged(Item item) => _view.Render(BuildVm());
    private void OnBuy(string itemId) => _inventory.TryBuy(itemId);   // system decides
    private IReadOnlyList<ItemVm> BuildVm() => /* map service state → view models */ null;

    public void Dispose()
    {
        _inventory.ItemAdded -= OnChanged;   // unsubscribe
        _view.BuyClicked -= OnBuy;
    }
}
```

Who creates the presenter: the scope that owns `InventoryService` (the example service from [events.md](../architecture/events.md)), passing the scene's `InventoryView`. The view never reaches for anything.

Why:
- UI cannot become a second source of truth for game rules.
- UI is testable (the presenter is plain C#; the view renders a plain view model).
- The same intent can be triggered by keyboard, gamepad, or UI without duplication.

## View models

A **view model** is a small plain-C# snapshot of exactly what the screen needs:

```csharp
public readonly struct ItemVm
{
    public string Id;
    public string Name;
    public Sprite Icon;
    public int Price;
    public bool Affordable;
}
```

The presenter maps service state → view models. The view renders them. This keeps the view free of game logic and makes the mapping trivial to test.

## Overlay scopes

Screens that appear over whatever mode is active (dialogue, pause, inventory) are **overlay scopes**:

```csharp
stack.Push(new DialogOverlay(root, interactAction));   // overlay claims input while open
stack.Pop(overlay);
```

An overlay:
- Enters/exits with the screen.
- Claims input while open (see [input.md](input.md)).
- References Root services only — it owns no game state.

Keep overlays few. Not every panel needs to be a scope.

## Tooling choice — pick one

| Toolkit | Best for |
|---|---|
| **UI Toolkit** | Data-heavy, editor-like screens: inventory, stats, content browsers. Has runtime data binding in Unity 6. |
| **UGUI (Canvas)** | Diegetic HUDs, world-space UI, quick screens. |

Do not mix both for the same kind of screen. Pick the one that fits your game's UI weight and stay consistent.

## Subscribing to events

Subscribe in `OnEnable`, unsubscribe in `OnDisable` — always paired. The dialogue UI, for example, subscribes to the `DialogService`'s local events (the names match [dialog.md](dialog.md)):

```csharp
private void OnEnable()
{
    _dialog.LineShown += ShowLine;   // (lineId, text)
    _dialog.Ended += Close;
}
private void OnDisable()
{
    _dialog.LineShown -= ShowLine;
    _dialog.Ended -= Close;
}
```

## Anti-patterns

- **UI calling game logic directly** — raises intents instead.
- **`[SerializeField]` on a game service** — services are not `UnityEngine.Object`s; they will not serialize. Use a presenter or scene injection.
- **Game logic inside a view** — belongs in a system (or the presenter).
- **UI polling state every frame** — subscribe to change events.
- **Reaching into globals** — dependencies are passed in (via a presenter or `SceneActor.OnActorInitialized`).
- **Unpaired subscriptions** — leaks and exceptions after the view is destroyed.
