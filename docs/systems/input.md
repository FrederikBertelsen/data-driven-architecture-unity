# Input System

Use the Unity Input System for bindings, devices, control schemes, and rebinding. Layer a small **claim stack** on top for modal arbitration (a menu stealing input, a dialogue box taking over).

Two layers:

1. **Unity Input System** — the `.inputactions` asset, action maps, devices, rebinding.
2. **Claim stack** — decides *which* system receives an input right now.

## Layer 1 — Unity Input System

- Define actions in a `.inputactions` asset (not in code).
- Group them into **action maps** (`Gameplay`, `UI`, `Dialog`).
- Use **control schemes** for keyboard/gamepad.
- Enabling/disabling whole maps is the coarse-grained arbitration Unity provides.

Authoring bindings as an asset gives you rebinding, device switching, and the input debugger for free. Hardcoding bindings in C# throws all of that away.

## Layer 2 — The claim stack

Action maps are all-or-nothing. The claim stack adds **per-action** arbitration: two systems can negotiate over a single action without owning a whole map.

Model: for each input action, a **stack of claims**. The top claim receives the input. New claims can be added, and a claim can override (steal) the top.

## The types

```csharp
public readonly struct InputEvent
{
    public readonly bool Pressed;
    public readonly float Value;
    public readonly Vector2 Position;

    public InputEvent(bool pressed, float value = 0f, Vector2 position = default)
    {
        Pressed = pressed;
        Value = value;
        Position = position;
    }
}

public sealed class ClaimHandle : IDisposable
{
    private readonly Action _release;
    internal ClaimHandle(Action release) => _release = release;
    public void Dispose() => _release();
}

public sealed class DisableHandle : IDisposable
{
    private readonly Action _release;
    internal DisableHandle(Action release) => _release = release;
    public void Dispose() => _release();
}
```

## The service

```csharp
public sealed class InputService
{
    private readonly Dictionary<InputAction, List<Claim>> _claims = new();

    // Exclusive: fails (returns null) if the action is already claimed.
    public ClaimHandle Claim(InputAction action, Action<InputEvent> handler, object owner, int priority = 0) => default;

    // Override: always succeeds, pushes on top (steals input).
    public ClaimHandle ClaimOverride(InputAction action, Action<InputEvent> handler, object owner, int priority = 0) => default;

    // Refcounted suspend without releasing the claim.
    public DisableHandle Disable(InputAction action, object owner) => default;

    public void ClearClaims() { /* ... */ }

    private sealed class Claim
    {
        public object Owner;
        public int Priority;
        public Action<InputEvent> Handler;
    }
}
```

Dispatch gives the input to the **highest-priority** live claim (ties go to the most recently added):

```csharp
private void Dispatch(InputAction action, InputEvent evt)
{
    if (!_claims.TryGetValue(action, out var stack)) return;

    // Highest priority wins; >= means a later claim wins ties (most recent first).
    Claim winner = null;
    for (int i = 0; i < stack.Count; i++)
    {
        var claim = stack[i];
        if (!IsAlive(claim.Owner)) { stack.RemoveAt(i); i--; continue; }
        if (winner == null || claim.Priority >= winner.Priority)
            winner = claim;
    }

    winner?.Handler(evt);   // only the winner consumes the input
}
```

### Handles

Claims return an `IDisposable` handle so ownership is explicit:

```csharp
using var claim = input.ClaimOverride(actions.Gameplay.Interact, OnInteract, this);
// released automatically at end of scope
```

A handle-based release is important: releasing "by owner" or "by action" lets whichever system closes first release someone else's claim. Handles release only their own.

### Priority

Pure LIFO breaks when two systems push in unpredictable order. Give claims an optional **priority**; resolve ties by priority, then by insertion order.

Typical priorities:

| Priority | System |
|---|---|
| 0 | gameplay |
| 80–90 | menus, pause |
| 95 | global hotkeys (screenshot, quit) |
| 100 | modal dialogs, rebinding |

### Disable (refcounted)

Sometimes you want to suspend an input without releasing the claim — e.g. pause disabling movement while a menu is open. Use a refcounted disable with its own disposable handle:

```csharp
using var disabled = input.Disable(action, this);
```

Nested disables are counted, so releasing one does not re-enable while another is active.

## Lifetime

- Claims are tied to an owner. When the owner is destroyed, the claim is dropped.
- Clear claims when the scope that owns them exits, so a stale owner cannot block input after a scene change:

```csharp
public void Exit() => _root.Input.ClearClaims();
```

Prefer explicit disposal over weak-reference cleanup; the handle should be released in the owner's teardown.

## Diagnostics

Stuck claims are a real debugging pain. Provide:

- `ValidateClaims()` — drop dead owners.
- `GenerateClaimsReport()` — list current claims per action with owner and priority.

## Using it

```csharp
// A dialogue overlay steals the Interact action while open.
public sealed class DialogOverlay : IScope
{
    private readonly RootScope _root;
    private readonly InputAction _interact;
    private ClaimHandle _claim;

    public DialogOverlay(RootScope root, InputAction interact) { _root = root; _interact = interact; }

    public void Enter() => _claim = _root.Input.ClaimOverride(_interact, OnAdvance, this, priority: 100);
    public void Exit()  => _claim.Dispose();
    private void OnAdvance(InputEvent e) { if (e.Pressed) _root.Dialog.Advance(); }
    public void Tick(float dt) { }
}
```

This is the same overlay shown in [runtime-composition.md](../architecture/runtime-composition.md); the dialogue flow it drives is in [dialog.md](dialog.md).

## Anti-patterns

- **Hardcoded bindings in C#** — loses rebinding, control schemes, and the debugger. Use a `.inputactions` asset.
- **A global static input singleton** — inject the service instead.
- **Release-by-owner only** — handle-based release is safer.
- **One consumer per event as a hard rule** — sometimes multiple listeners need a signal; if so, expose a separate local event in addition to the consumed action.
- **Reinventing devices/schemes** — that is what the Input System is for.
