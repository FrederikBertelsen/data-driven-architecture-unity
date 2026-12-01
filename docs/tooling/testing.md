# Testing

Use the Unity Test Framework (NUnit) for engine-touching tests, and a plain NUnit project for `Game.Core`. Do not write a custom runner.

## Two test homes

| Home | Runs | Use for |
|---|---|---|
| **`Tests/Core.Tests/`** (standalone NUnit `.csproj`, **outside `Assets/`**) | `dotnet test`, CI, milliseconds | Pure logic in `Game.Core` |
| **`Assets/Tests/EditMode/`** (Unity Test Framework) | Unity, edit mode | Editor tooling, asset/data logic |
| **`Assets/Tests/PlayMode/`** (Unity Test Framework) | Unity, play mode | Runtime integration, MonoBehaviours, coroutines |

EditMode/PlayMode are **asmdefs**, so they must live **under `Assets/`**. `Core.Tests` is a **standalone `.csproj`**, so it must live **outside `Assets/`** (no asmdef → its `.cs` files would otherwise be pulled into Unity's default assembly and fail). See [unity-and-dotnet.md](unity-and-dotnet.md).

Because `Game.Core` has no Unity reference (see [assemblies-and-folders.md](../architecture/assemblies-and-folders.md)), its tests can run without opening Unity — fast enough for every save and for CI.

## How the headless project consumes `Game.Core`

`Game.Core` is an asmdef *inside* the Unity project. A standalone `.csproj` cannot reference that asmdef directly, so it **compiles the Core source files itself** via a wildcard. This is the mechanism that makes "no Unity" real:

```xml
<!-- Tests/Core.Tests/Core.Tests.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>disable</Nullable>
    <IsPackable>false</IsPackable>
  </PropertyGroup>

  <ItemGroup>
    <!-- Compile the same source files the Game.Core asmdef compiles. -->
    <Compile Include="../../Assets/Code/Core/**/*.cs" />
  </ItemGroup>

  <ItemGroup>
    <PackageReference Include="NUnit" Version="4.*" />
    <PackageReference Include="NUnit3TestAdapter" Version="4.*" />
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.*" />
  </ItemGroup>
</Project>
```

Rules for this to keep working:
- `Game.Core` must contain **only** engine-agnostic code — no `using UnityEngine`. If it references Unity, the wildcard project will not compile, which is a useful guardrail.
- The wildcard path must match the `Game.Core` asmdef folder.
- Run with `dotnet test Tests/Core.Tests`.

> **This project is the *laxer* compiler — Unity is the gate.** It targets net8.0, so it happily
> accepts C# 10+ features (file-scoped namespaces, `record struct`, collection expressions) and BCL
> types (`PriorityQueue<,>`, `System.Text.Json`) that **Unity's C# 9 / netstandard2.1 profile rejects**.
> A green `dotnet test` does **not** prove Unity compiles. Keep `Game.Core` C# 9-compatible and run
> `unity recompile` before committing — see [unity-and-dotnet.md](unity-and-dotnet.md).

> **`.gitignore` caveat:** the usual Unity `.gitignore` excludes `*.csproj`/`*.sln` because Unity regenerates them. This test project is **hand-written and must be committed.** Do not use a blanket `*.csproj` ignore; either ignore Unity's generated projects by name, or un-ignore this one:
> ```
> *.csproj
> !Tests/**/*.csproj
> ```
> See [repo-hygiene.md](repo-hygiene.md).

## The Core test project

```csharp
[TestFixture]
public sealed class DamageTests
{
    [Test]
    public void Damage_reduces_health()
    {
        var target = new TestTarget { Health = 100 };
        new DamageEffect { Amount = 30 }.Apply(new TestContext(target));
        Assert.That(target.Health, Is.EqualTo(70));   // NUnit 4 constraint model
    }
}
```

Only references `Game.Core` types. `DamageEffect` lives in `Game.Core` because it needs no Unity types (see [content-model.md](../architecture/content-model.md#core-vs-definitions-placement-for-primitives)).

> The `.csproj` above pins NUnit 4, which uses the **constraint model** (`Assert.That(x, Is.EqualTo(y))`). The classic `Assert.AreEqual` moved to `ClassicAssert` in NUnit 4 — use `Assert.That`.

## Unity Test Framework tests

Use attributes, not manual registration:

```csharp
[Test]
public void Catalog_resolves_by_id() { /* ... */ }

[SetUp]    public void Setup()    { /* ... */ }
[TearDown] public void Teardown() { /* ... */ }

[TestCase(0)] [TestCase(1)] [TestCase(2)]
public void Parameterized_example(int value) { /* ... */ }
```

- **Edit mode** for anything that does not need to play (importers, drawers, validators, catalog building).
- **Play mode** for runtime behavior (scopes, ticking, input arbitration, save/load round-trips).

## What to test

- `Game.Core`: all rules, math, effects, conditions, resolvers. Most coverage lives here.
- Definitions: validation rules (unique IDs, required refs).
- Runtime: scope lifecycle, save/load round-trips, event subscribe/unsubscribe, input claim arbitration.

## CI

- Run `dotnet test Tests/Core.Tests` first — fast feedback, no Unity.
- Run Unity edit-mode tests via the Unity Test Runner in batch mode.
- Gate merges on both.

A headless simulation or benchmark harness (for a simulation-heavy game) consumes the **same `Game.Core` sources** (via the wildcard/project reference above), never a copied fork, so there is one source of truth.

## Anti-patterns

- **A homegrown test runner** — reimplements NUnit for no gain; no discovery, no setup/teardown, no CI.
- **Manually maintained test lists** — add tests via attributes so they are discovered.
- **Reflection to poke private fields in tests** — test through the public surface, or make the seam public.
- **Testing only through Unity** — pure logic belongs in the fast project.
- **Copying the engine into a second project** — consume the shared `Game.Core` sources instead.
- **Blanket `*.csproj` gitignore** — the test project must be committed.
