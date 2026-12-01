# Glossary

Shared vocabulary. Keep this file current — consistent names prevent drift and help collaborators (human and LLM) understand the codebase quickly.

The full signatures of these types are in [appendix/core-types.md](appendix/core-types.md).

## Content

**Definition**
A `ScriptableObject` describing *what something is* (an ability, item, NPC). Shared, immutable at runtime. The class lives in `Code/Definitions/Types/`; the authored instance in `Content/`.

**Instance**
A plain C# object holding *what is happening now* (cooldown, charges, current values) for one owner. Created from a definition. State lives here, never on the definition.

**Content item**
One authored asset of a definition type (e.g. the `fireball` ability). Adding one requires no code.

**Content model**
The definitions + composition primitives + catalog that make content data-driven. Its code half is `Code/Core/ContentModel/` (engine-agnostic primitives); its authored half is the definition classes in `Code/Definitions/` and the `.asset` files in `Content/`. See [content-model.md](architecture/content-model.md).

**Mechanic / capability**
A *kind* of behavior (a new effect type, condition, or rule). Adding one is one small class.

**Primitive**
A small composable piece (an `IEffect`, `ICondition`, `ITargeting`, `ITrigger`, `StatModifier`). Definitions are built by combining primitives.

**`IEffect`**
The extension point for effects: `void Apply(IEffectContext ctx)`. One small class per *kind* of effect.

**`IEffectContext`**
The surface an effect acts through (`DealDamage`, `ApplyStatus`, `RemoveStatus`, `HasStatus`, `HasTag`, `GetStat`, `Push`, `Target`). Keeps effects decoupled from concrete game state. Spatial effects (`MoveTo`, `Knockback`) come from the grid kit's context extension.

**`ITarget`**
A marker interface for anything an effect can act on. Concrete targets implement it.

**`ITrigger`**
A marker type naming *what activates* a definition — an ability trigger (`OnCast`, `OnHit`) or a world-interaction trigger (`OnInteract`, `OnEnter`, `OnExit`, `OnTouch`, `EveryStep`). Systems dispatch by concrete type.

**`FlagStore`**
The shared named state (flags + counters) read and written by objectives, progression, dialog, and world-interaction. Saves as one `"flags"` section; canonical in [appendix/core-types.md](appendix/core-types.md#flagstore-shared-named-state). Ink's own `story.state` is separate, saved under `"dialog"`.

**`MapState`**
The game-defined map/encounter scope service that owns per-map state — the `UnitRegistry` and its `OccupancyGrid` — and saves it under `"units"` and `"occupancy"`. See [units.md](kits/units.md) and [grid-and-spatial.md](kits/grid-and-spatial.md).

**Stable ID**
A unique, human-readable string identifying a content item (`fireball`, `goblin_chief`). Used instead of GUIDs or paths. Locked once content references it.

**Catalog / `ContentCatalog`**
A `ScriptableObject` holding references to all definitions, grouped by type. Maintained automatically by an `AssetPostprocessor`.

**Registry / `DefinitionRegistry<T>`**
A lookup wrapper over the catalog that resolves definitions by stable ID.

**Source of truth**
Where authored content lives: the SO asset (default) or an external table that bakes into SOs (optional, per domain).

## Composition & runtime

**`RootScope`**
The object owning global, whole-session services (event bus, save, input, audio, localization, dialog). Created once.

**Scope / `IScope`**
A class owning services and scenes for one game mode, with a defined lifetime (`Enter` / `Exit` / `Tick`).

**Overlay**
A scope that stacks on top of the active mode (dialogue, pause, inventory) rather than replacing it.

**`ScopeStack`**
Holds the active scopes and drives ticking. Reads `GameClock.Paused` and skips ticking when paused.

**`GameClock`**
The **single owner of the pause flag**. `Pause()` sets the flag and `Time.timeScale`. Nothing else has a pause boolean.

**`GameBootstrap`**
The single MonoBehaviour entry point in the bootstrap scene. Creates `RootScope`, `GameClock`, and `ScopeStack`, and calls `Tick`.

**Composition root**
Where services are wired by hand (`new`). The explicit replacement for a DI container.

**`SceneRoot`**
A per-scene MonoBehaviour that receives `RootScope` from the scope that loaded the scene, then injects every `SceneActor` in the scene. Also ticks scene-level `ITickable`s.

**`SceneActor`**
A base MonoBehaviour for scene objects. Receives dependencies once via `Init(root, scene)` and overrides `OnActorInitialized`.

**`ITickable`**
The interface for anything that needs a per-frame tick — plain-C# services and MonoBehaviours alike. The method is `Tick(float dt)`, deliberately **not** `Update` (Unity reserves that name for its own message on MonoBehaviours). Registered at construction via `Track()`; ticked by the owning scope or `SceneRoot`.

**`Track()`**
The scope/`SceneRoot` helper that registers a service for ticking at the moment it is constructed, so registration cannot be forgotten.

## Communication

**Local event**
A C# `event` on a service for things it owns. The default communication channel.

**Event bus / `EventBus`**
An injected (never static) object that routes typed struct events between decoupled systems. Used only for cross-cutting signals.

**Event struct**
A small `readonly struct` published on the bus (`EnemyKilled`, `ItemPickedUp`).

**Intent**
A signal raised by UI (e.g. `BuyClicked`) that a system decides how to handle. UI raises intents; it does not execute logic.

**View model**
A small plain-C# snapshot of the data a screen needs to render.

**Presenter**
A plain-C# class that connects a service to a view: it subscribes to the service's events, maps state to view models, and handles the view's intents. Keeps views free of game logic and services out of the inspector. See [systems/ui.md](systems/ui.md).

## Persistence

**`ISaveable`**
Implemented by services with persistent state. Exposes a stable `SaveKey`, a `LoadPriority`, and `CaptureState`/`RestoreState`.

**`SaveService`**
Collects one section per registered `ISaveable`, serializes with Newtonsoft, writes atomically, and migrates on load. Services call `Register` when created and `Unregister` when destroyed.

**Save key**
A stable string identifying a save section (`"inventory"`). Never the type name.

## Input

**Claim stack**
The per-action stack in `InputService` that arbitrates which system receives an input right now.

**`InputEvent`**
The struct delivered to an input handler: `Pressed`, `Value`, `Position`.

**`ClaimHandle`**
An `IDisposable` returned by `Claim`/`ClaimOverride`. Disposing it releases exactly that claim.

**`DisableHandle`**
An `IDisposable` returned by `Disable`. Refcounted: nested disables are counted, so releasing one does not re-enable while another is active.

## Kits & game shape

**Game shape**
A game's configuration on the five axes (time, space, actors, persistence, sim/present split). See [game-shapes.md](architecture/game-shapes.md).

**Kit**
A composable building block for the state, time, or space layer (grid, stats, effects, random, …). Six foundation kits define the grid target; optional kits are added per genre. See [kits/README.md](kits/README.md).

**World event**
A placed interaction on a cell or unit — a list of *pages*, each a trigger, a condition list, and an effect list. Authored as a `WorldEventDefinition` asset; **not** the `EventBus`. See [world-interaction.md](kits/world-interaction.md).

**Interactable**
Anything an actor interacts with (door, chest, NPC, sign): `IInteractable : ITarget`. Movement into it fires `OnTouch`; pressing Interact facing it fires `OnInteract`.

**Page**
One trigger + conditions + effects inside a world event. Pages are checked in order; the first whose trigger matches and conditions pass runs.

**Sim**
The Unity-free simulation in `Game.Core` — rules, state, and resolution. Contrasted with presentation.

**Bridge**
A small `Game.Runtime` adapter that connects a Unity surface to the sim (e.g. reading a Tilemap into the Core grid).

**View**
A `Game.Runtime` `MonoBehaviour` that renders a sim object (e.g. `UnitView` for a `Unit`).

## Tooling

**Content studio**
An editor window for browsing and editing all assets of one content type, built on a UI Toolkit `EditorWindow` plus Tri-Inspector attributes.

**AssetPostprocessor**
A Unity hook used to keep the catalog in sync with content folders automatically.

**Build gate**
An `IPreprocessBuildWithReport` that fails the build when content validation fails.

**ADR**
Architecture Decision Record — a short file recording a significant decision and why.

**CONTEXT.md**
A glossary of the project's domain vocabulary. (This doc set uses `glossary.md` for that role.)

## Acronyms

- **SO** — `ScriptableObject`.
- **asmdef** — Assembly Definition file; defines a compiled assembly and its references.
- **UPM** — Unity Package Manager.
- **LCA** — lowest common ancestor; the scope rule for where a service lives.
- **DI** — dependency injection.
