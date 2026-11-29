# UI

One rule drives everything:

> **UI reads state and raises intents. It never owns game logic.**

## The rule

- **Reads:** UI subscribes to events (prefer local events from the owning service; the bus only for cross-cutting signals) and renders from data.
- **Intents:** a button click raises an event or command. It does **not** call into game systems directly.

```csharp
public sealed class InventoryView : MonoBehaviour
{
    [SerializeField] private Inventory _inventory;

    public event Action<Item> BuyClicked;   // intent out

    private void OnEnable()  => _inventory.ItemAdded += Render;
    private void OnDisable() => _inventory.ItemAdded -= Render;

    private void Render(Item item) { /* update visuals */ }
    private void OnBuyButton() => BuyClicked?.Invoke(_selected);   // raise, don't execute
}
```

The system that owns the logic listens for the intent and decides:

```csharp
view.BuyClicked += item => shop.TryBuy(item);
```

Why:
- UI cannot become a second source of truth for game rules.
- UI is testable and replaceable.
- The same intent can be triggered by keyboard, gamepad, or UI without duplication.

## View models

For screens with several fields, render from a small plain-C# **view model** — a snapshot of exactly what the screen needs:

```csharp
public readonly struct CharacterSheetVm
{
    public string Name;
    public int Health;
    public int MaxHealth;
    public IReadOnlyList<AbilityVm> Abilities;
}
```

The view subscribes to a change event and re-renders from the view model. This keeps the view free of game logic and makes it trivial to test the mapping.

## Overlay scopes

Screens that appear over whatever mode is active (dialogue, pause, inventory) are **overlay scopes**:

```csharp
stack.Push(new DialogOverlay(root));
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

## Events for UI

UI subscribes in `OnEnable` and unsubscribes in `OnDisable` — always paired:

```csharp
private void OnEnable()
{
    _dialog.LineShown += ShowLine;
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
- **Game logic inside a view** — belongs in a system.
- **UI polling state every frame** — subscribe to change events.
- **Reaching into globals** — dependencies are passed in (via the scene root or serialized references).
- **Unpaired subscriptions** — leaks and exceptions after the view is destroyed.
