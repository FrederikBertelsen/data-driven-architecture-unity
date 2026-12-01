# Dialogue System

Dialogue is **flow** (branching, choices, state) plus **text** (the actual lines). Treat them as two separate problems:

- **Flow** → Ink.
- **Text and localization** → Unity Localization package.

Ink is used for logic only. Text is resolved through the localization system by line ID.

## Why Ink

- Light dependency: a UPM package plus a dependency-free runtime.
- `.ink` files compile automatically via a `ScriptedImporter` into an `InkFile` asset.
- A real editor (Inky) for authors.
- Battle-tested flow features: knots, diverts, choices, variables, external functions.

Do not build a custom dialogue DSL. A hand-rolled parser becomes a general scripting language one feature at a time; that treadmill never ends.

## The adapter

Wrap Ink in a thin `DialogService` (a Root service) so the rest of the game never touches `Ink.Runtime` directly. The adapter is the only file that knows Ink exists.

```csharp
public sealed class DialogService
{
    private readonly LocalizationService _loc;
    private Story _story;

    // Local events — the dialogue UI (a direct consumer) subscribes to these.
    public event Action<string, string> LineShown;              // (lineId, text)
    public event Action<IReadOnlyList<string>> ChoicesOffered;
    public event Action Ended;

    public DialogService(LocalizationService loc) => _loc = loc;

    public void Run(InkFile file) => Run(file, knot: null);

    public void Run(InkFile file, string knot)
    {
        _story = new Story(file.storyJson);
        BindExternalFunctions(_story);
        if (!string.IsNullOrEmpty(knot)) _story.ChoosePathString(knot);
        Advance();
    }

    public void Advance()
    {
        while (_story.canContinue)
        {
            var line = _story.Continue();                 // ignore the raw text
            var id = ExtractLineId(_story.currentTags);   // "#id:..."
            LineShown?.Invoke(id, _loc.Get(id));           // localized text
            return;                                        // pause per line
        }
        if (_story.currentChoices.Count > 0)
            ChoicesOffered?.Invoke(ReadChoices());
        else
            Ended?.Invoke();
    }

    public void Choose(int index) { _story.ChooseChoiceIndex(index); Advance(); }
}
```

The dialogue UI is a **direct consumer**, so the adapter exposes **local events** (see [events.md](../architecture/events.md)). A cross-cutting listener (achievements, analytics) can subscribe to the same events or, if it must stay decoupled, the game can republish a bus event where needed.

Responsibilities of the adapter:
- Compile/load the story.
- Map **line IDs → localized strings**.
- Bind **external functions** (typed).
- Sync Ink variables with game state.
- Expose **events** for UI (line shown, choices offered, ended).
- Save/load `story.state`.

Nothing else in the game references `Ink.Runtime`.

## Line IDs and localization

Every line and choice gets a **stable ID**. Ink supports line tags (`#id:...`); tools exist that add them automatically and export ID→text pairs (CSV/JSON/PO/POT).

Pipeline:
1. Authors write `.ink` with line IDs (added by tooling).
2. IDs are exported to a string table (CSV / Google Sheets) for translators.
3. The string table is imported into the **Unity Localization** package (String Table Collections).
4. At runtime the adapter resolves the ID through Unity Localization for the current locale.

**Design the line IDs in from day one**, even if you never localize — extraction later is then mechanical instead of a rewrite.

## External functions and variables

Bind game functions with typed signatures (not raw string arrays):

```csharp
// The adapter maps Ink's string ids to the typed Container API.
_story.BindExternalFunction("GiveItem", (string itemId) => inventory.Add(new ItemId(itemId), 1));
_story.BindExternalFunction("HasItem",  (string itemId) => inventory.Has(new ItemId(itemId), 1));
```

Expose game state to Ink via `story.variablesState`, and observe Ink variables to sync back. Keep the mapping explicit; do not reflect over game state.

Flags and counters live in the shared `FlagStore` ([core-types](../appendix/core-types.md#flagstore-shared-named-state)); bind the Ink variables you care about to it so a conversation, an objective, and a world event read the same state. Ink's own `story.state` is a separate store, saved under `"dialog"`.

## Saving

Ink can serialize its state:

```csharp
string state = _story.state.ToJson();   // save
_story.state.LoadJson(state);            // load
```

Store this in the save file as one section. See [save.md](save.md).

## UI

The dialogue box is an **overlay scope** pushed when dialogue starts and popped when it ends. It subscribes to the adapter's events and renders. It does not drive flow. See [ui.md](ui.md).

## World events

The [world-interaction kit](../kits/world-interaction.md) drives dialogue through this adapter: a page's `ShowDialog` intent carries a dialog id, the `WorldEventRunner` resolves the `InkFile` and calls `DialogService.Run` (an overload taking a knot id to start at), and the dialogue UI overlay collects input. Ink flags/variables are the shared state between a conversation and the event layer, so a line can open a door or complete an objective.

## Text from the Localization package

- One String Table Collection per language, per content area (dialogue, UI, items).
- Smart Strings for placeholders and pluralization.
- Locale switching and fallbacks handled by the package.
- CSV / Google Sheets round-trip for translators.

## What to avoid

- **Ink's text-stitching features** (glue, `<>`, inline `{variable}` fragments, shuffling sentence fragments). They break translation and voice-over. Restrict to whole-line content.
- **A custom dialogue language** — see above.
- **Coupling gameplay to `Ink.Runtime`** — keep it behind the adapter.
- **Storing dialogue as escaped strings inside JSON** — use real `.ink` text assets.

## When to reconsider

If the game's dialogue is genuinely tiny (yes/no and a flag), a very small custom format is defensible. The moment it grows toward a general scripting language, switch to Ink. If dialogue is a pillar, start with Ink.
