# Assemblies & Folders

The assembly definitions are the architecture. They define the layers, and the compiler enforces the reference direction. Where a rule **can** be enforced by the compiler — the reference direction here — violating it must fail to compile; other rules are validation-backed.

## The assemblies

| Assembly | Contains | References | Must NOT reference |
|---|---|---|---|
| `Game.Core` | Domain/simulation logic, pure C# | *(nothing Unity)* | UnityEngine, UnityEditor, Data, Runtime, Editor |
| `Game.Data` | ScriptableObject definitions, `[SerializeReference]` effect types | `Game.Core`, Tri-Inspector attributes | Runtime, Editor |
| `Game.Runtime` | MonoBehaviours, views, scopes, services | `Game.Core`, `Game.Data` | Editor |
| `Game.Editor` | Editor windows, drawers, importers, validators | `Game.Core`, `Game.Data`, `Game.Runtime` | — |
| `Game.Tests.EditMode` | Unity Test Framework edit-mode tests | all | — |
| `Game.Tests.PlayMode` | Unity Test Framework play-mode tests | all | — |

Set **Auto Referenced = false** on all of them so every reference is explicit.

> **Why `Game.Data` references Tri-Inspector:** definitions use attributes such as `[Required]` and `[ValidateInput]`. Tri-Inspector ships its **attributes in a runtime assembly** (`Runtime/`), separate from its editor drawers, so referencing it from `Game.Data` is safe and pulls no editor code into a build.

> **Not an asmdef:** `Tests/Core.Tests/` is a standalone NUnit `.csproj` (not a Unity assembly) that compiles the `Game.Core` sources directly so it can run without Unity. See [testing.md](../tooling/testing.md).

## What each layer is for

### `Game.Core` — the engine, without Unity

Pure C#: rules, simulation, math, the effect/condition/ability primitives, stat math, IDs. It knows nothing about `GameObject`, `MonoBehaviour`, or `ScriptableObject`.

Because it has no Unity dependency:
- It can be tested in a plain .NET test project in milliseconds.
- It can be reused by a headless benchmark/simulation harness.
- It cannot accidentally depend on the editor.

Only put something in `Game.Core` if it is genuinely engine-agnostic. When in doubt, put it in `Game.Data` or `Game.Runtime` and move it down later.

### `Game.Data` — definitions

ScriptableObject definitions and the polymorphic primitives that reference assets (`[SerializeReference]` types). Engine-agnostic primitives (e.g. `DamageEffect`) live in `Game.Core`; primitives that reference Unity assets (a `Sprite`, another definition — e.g. `ApplyStatusEffect`) live here. This layer *uses* `Game.Core` types but adds Unity serialization.

Definitions are **immutable at runtime**. They describe *what something is*, never *what is happening*.

### `Game.Runtime` — the game

MonoBehaviours, views, scopes, services, the bootstrap. This is where definitions become instances and where the game actually runs.

`Game.Runtime` cannot reference `Game.Editor`. That single restriction is what keeps editor-only code out of player builds — a rule that is easy to state and impossible to enforce without assemblies.

### `Game.Editor` — authoring tools

Content studio windows, property drawers, importers, validators, build gates. Editor-only. Because it is a leaf, nothing in the game can depend on it.

## Folder structure

```
Assets/
  _Project/
    Core/                     Game.Core.asmdef
      Common/                 math, IDs, result types
      Stats/                  stat blocks, modifiers
      Effects/                IEffect, engine-agnostic effects (DamageEffect), resolvers
      Abilities/              ability runtime logic
      <Domain>/               other pure-logic domains

    Data/                     Game.Data.asmdef
      Definitions/            <Thing>Definition SOs
      Effects/                asset-referencing primitives (ApplyStatusEffect)
      Registries/             ContentCatalog, DefinitionRegistry
      Config/                 GameSettings, tuning

    Runtime/                  Game.Runtime.asmdef
      Bootstrap/              RootScope, ScopeStack, GameBootstrap
      Scopes/                 IScope + one class per scope
      Actors/                 NPCs, interactables, player
      <Feature>/              feature-first: Battle/, Overworld/, Dialog/
      UI/
      Services/               non-MonoBehaviour services (audio, save, ...)

    Editor/                   Game.Editor.asmdef
      Windows/                content studio windows
      Drawers/                property drawers
      Importers/              .ink and data importers
      Validation/             validators, build gate

    Content/                  ← assets only, no code
      Abilities/  Npcs/  Items/  Dialog/  ...

  ThirdParty/                 Tri-Inspector, Ink, ...
  Art/  Audio/  Scenes/  Settings/

  Tests/                      ← under Assets/ (EditMode/PlayMode asmdefs)
    EditMode/                 Game.Tests.EditMode.asmdef
    PlayMode/                 Game.Tests.PlayMode.asmdef

Tests/                        ← OUTSIDE Assets/ (Unity ignores it)
  Core.Tests/                 standalone Core.Tests.csproj (not an asmdef)
```

> **Test placement rule:** EditMode/PlayMode are **asmdefs → under `Assets/`**; the standalone
> `Core.Tests` **.csproj → outside `Assets/`** (no asmdef, so Unity must not import its `.cs`). See
> [tooling/unity-and-dotnet.md](../tooling/unity-and-dotnet.md).

## Conventions

- **One folder per assembly**; the `.asmdef` sits at its root.
- **Code and content are separate.** `.cs` files live in the code folders; `.asset`, `.ink`, and data files live in `Content/`. Never mix them.
- **`Runtime/` is feature-first** (`Battle/`, `Overworld/`, `Dialog/`) so folders mirror the scopes and features. **`Core/` is domain-first** (`Stats/`, `Effects/`).
- **`Editor/` mirrors `Runtime/`** names where useful (`Editor/Windows/BattleWindow.cs`).
- **`_Project/` prefix** keeps your code out of third-party import rules and validation.
- **Language level:** code under `Assets/` is compiled by Unity (**C# 9**, netstandard2.1). Keep `Game.Core` C# 9-compatible — no file-scoped namespaces, `record struct`, collection expressions, or `global using`, and no BCL types missing from the profile. See [tooling/unity-and-dotnet.md](../tooling/unity-and-dotnet.md).

## Naming

| Thing | Convention | Example |
|---|---|---|
| Definition SO | `<Thing>Definition` | `AbilityDefinition`, `NpcDefinition` |
| Definition asset | `<thing>_<variant>` | `ability_fireball.asset` |
| Stable ID | lowercase, snake or kebab | `fireball`, `goblin_chief` |
| Effect / condition type | `<Verb><Noun>Effect` | `DamageEffect`, `ApplyStatusEffect` |
| Service | `<Thing>Service` | `AudioService`, `SaveService` |
| Scope | `<Mode>Scope` | `BattleScope`, `OverworldScope` |
| Event struct | `<Thing><PastTense>` | `EnemyKilled`, `LevelCompleted` |
| Editor window | `<Thing>StudioWindow` or `<Thing>Window` | `AbilityStudioWindow` |

## Adding a new assembly

Only add one when a group of code has a genuinely different dependency rule. Examples where it is justified:

- A **platform/SDK integration** that must not leak into core.
- A **headless simulation** that must not reference Unity at all.
- A **large optional feature** you may strip from builds.

Do **not** create an assembly per feature by default; it slows iteration and adds reference bookkeeping for no boundary benefit.

When you do add one, write down its allowed references in a table like the one above, and keep the direction one-way.
