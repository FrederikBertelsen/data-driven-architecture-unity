# Anti-Patterns

The specific things this architecture refuses to build, and why. If you (or an LLM) find yourself building one of these, stop.

## Infrastructure you must not hand-roll

| Do not build | Use instead | Why |
|---|---|---|
| A DI container | Manual wiring in composition roots *(a container may earn its keep at scale — see [principles §When to break these rules](../principles.md#when-to-break-these-rules))* | Invisible dependencies, runtime failures, unreadable flow |
| An input router | Unity Input System + a thin claim stack | Loses rebinding, control schemes, the debugger |
| A dialogue language | Ink (+ Unity Localization) | A custom DSL grows into a general scripting language |
| An event/command scripting language | [`WorldEventDefinition` pages](../kits/world-interaction.md) (trigger + conditions + effects) | A DSL or command list grows into a general programming language; compose the existing primitives |
| A test runner | Unity Test Framework / NUnit | No discovery, no setup/teardown, no CI |
| An SO inspector grid | Tri-Inspector `[TableList]` / UI Toolkit | Loses custom drawers, churns allocations |
| A logging framework | `Debug.Log` + a tiny wrapper | A logger + config asset + config editor for `Debug.Log` |
| A serialization library | Newtonsoft Json.NET | `JsonUtility` limits force multiple systems |
| An event/stat **library** | a ~40-line `EventBus`, plain C# `event`; the bounded [`StatBlock`](../kits/stats-and-modifiers.md) | Reinventing a *library* with assets/codegen/editor surface |
| A save framework | `ISaveable` + Newtonsoft | A package does not give you sections/versions/migrations |

> **What this does *not* ban.** Stateless static **utilities** are fine — the `Log` wrapper, a pure math helper. The anti-pattern is a *stateful* global service (a static event bus, a static `GameManager` holding game state). The optional editor log console (see [logging.md](../systems/logging.md)) is dev tooling, not runtime infrastructure, so it is not the refused "config editor".

## Architectural mistakes

### One class per content item
`FireballAbility : Ability` kills variety and adds code per item. Use composition: one definition type filled with effect lists.

### Mutating a ScriptableObject at runtime
State on an asset diverges between editor and build. State belongs on plain-C# instances.

### Deep inheritance hierarchies
`BaseEffect → DamageEffect → FireDamageEffect → FireballDamageEffect`. Use small composable primitives.

### Stringly-typed cross-content references
Keys, paths, and IDs resolved by string with no validation, patched by fuzzy matching. Use stable IDs + a validated registry.

### Loading content by path
`Resources.Load("GameContent/Abilities/fireball")`, `Resources.LoadAll`. Use a catalog + registries, and Addressables for heavy assets.

### A `static` global service
Event bus, input, audio as statics: hidden coupling, untestable, ordering you cannot see. Inject instances.

### Editor code in runtime assemblies
`using UnityEditor` in a runtime file. Breaks builds and headless tests. Enforce with assembly boundaries.

### Reflection in core paths
DI resolution, `[Inject]` scanning, reflective key generation. Opaque, unverifiable, runtime failures. Prefer explicit wiring.

### Warn-and-skip at runtime
Broken content that logs and continues. Fail at author/build time instead.

### A hand-maintained catalog/list
Manually adding every asset to a list. Automate with an `AssetPostprocessor`.

### Multiple systems for one problem
Three JSON stacks, two test runners, two event systems. One system, one mental model.

## Process smells

- **Design docs far ahead of code** — describe what exists, not an aspiration.
- **No build gate** — invalid content reaches a build.
- **Binary serialization** — undiffable, unmergeable.
- **Ignored `.meta` files** — broken references.
- **No ADRs** — decisions get relitigated; deviations are forgotten.

## Early-warning signs you are drifting

- Adding content requires a code change.
- Adding a new mechanic requires editing existing content.
- A new system needs a new "framework" to fit in.
- A file imports `UnityEditor` in a runtime assembly.
- Something is reached through a static or a service locator.
- Two systems do the same job.
- You cannot answer "where does this service live?" from the lowest-common-ancestor rule.

When you see one, stop and fix it before continuing. Each is cheap early and expensive later.
