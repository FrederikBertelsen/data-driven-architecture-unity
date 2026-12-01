# Unity version, C# level & coexisting .NET projects

Three practical constraints that bite when you build this architecture for real. They are
environment rules, not design rules — but ignoring them is how a "compiles on my machine" project
breaks.

## Pin the Unity version — prefer LTS

Use the **latest Unity 6 LTS** and pin it (record the exact version; keep the team on it).

> **"or newer" is a trap.** A *newer* Unity can turn APIs into **obsolete-as-error** (`CS0619`) and
> break packages, because `CS0619` **cannot be suppressed for UPM package source** — `csc.rsp -nowarn`
> does not apply to packages, and it is an error, not a warning.

A real example: Unity **6.6** made `UnityEngine.Object.GetInstanceID()` (→ `GetEntityId()`) and
`UIElements.TreeView`/`TreeViewItem`/`TreeViewState` (→ generic `TreeView<int>` …) obsolete-as-error.
That broke both **Odin** *and* **Tri-Inspector 1.x** (no release of either compiles on 6.6). Staying on
**6.3 LTS** kept Tri-Inspector working unpatched.

**Rule:** pin an **LTS**, and before adopting a newer Editor, confirm your inspector library and other
packages compile on it. Revisit when the ecosystem catches up.

## Unity's C# level is the real gate

Code inside asmdefs is compiled by **Unity's compiler at Unity's C# level** (C# **9** on Unity 6 LTS)
against the **.NET Standard 2.1** profile. A standalone `net8.0` test project is the *laxer* compiler;
**Unity is the stricter one**. So `Game.Core` must satisfy Unity — not just `dotnet build`.

Rules for anything compiled by Unity (i.e. everything under `Assets/`):

- **C# 9 only.** No file-scoped namespaces (`namespace X;`), no `record struct`, no **collection
  expressions** (`= [ … ]`), no `global using`, no primary constructors. (These compile in a net8
  project and fail in Unity — an easy way to get a green `dotnet test` and a red Unity console.)
- **Don't rely on ImplicitUsings.** Unity has none — write the `using` directives explicitly.
- **`init` accessors need a polyfill.** netstandard2.1 lacks `System.Runtime.CompilerServices.IsExternalInit`:
  ```csharp
  #if !NET5_0_OR_GREATER
  namespace System.Runtime.CompilerServices { internal static class IsExternalInit { } }
  #endif
  ```
- **BCL gaps.** netstandard2.1 has no `System.Collections.Generic.PriorityQueue<,>` (write the ~40-line
  heap you need) and no `System.Text.Json`. Keep JSON/`System.Text.Json` tooling **out of `Game.Core`**
  (use Newtonsoft, or put the tooling in the harness project — see below).

> The headless wildcard project (below) is not a guardrail for this. It compiles the *same* sources with
> a *newer* compiler, so a green `dotnet test` does **not** prove Unity will compile. Unity is the gate;
> run `unity recompile` before you commit.

## Coexisting .NET projects in one repo

A standalone test project (and any headless harness) must live **outside `Assets/`**. Unity ignores
non-`Assets` folders — which is exactly what you want: the test `.cs` files stay out of the game's
`Assembly-CSharp`, and there is no asmdef/serialization surface to fight.

```
<project root>/
  Assets/                    ← Unity; all asmdefs live here
    Code/{Core,Definitions,Runtime,Editor}
    Content/  Art/  Audio/  Scenes/  Prefabs/  Settings/
    Plugins/  ThirdParty/
    Tests/{EditMode,PlayMode}   ← Unity Test Framework asmdefs
  Packages/                  ← Unity
  ProjectSettings/           ← Unity
  Tests/Core.Tests/          ← standalone NUnit/xUnit project — OUTSIDE Assets (no asmdef)
```

The standalone project compiles the **same `Game.Core` sources** via a wildcard — one source of truth,
no fork:

```xml
<!-- Tests/Core.Tests/Core.Tests.csproj -->
<ItemGroup>
  <Compile Include="../../Assets/Code/Core/**/*.cs" />
</ItemGroup>
```

(`../../` from `Tests/Core.Tests/` lands on the project root; `Assets/Code/Core` follows.)

### `.gitignore` gotchas

A common C#/VS `.gitignore` **silently breaks a Unity project**. Un-ignore Unity's pieces:

```gitignore
# Unity regenerates *.csproj/*.sln — but the hand-written test project IS committed:
*.csproj
!Tests/**/*.csproj

# ...and a C# template's package rule would drop Unity's manifest + every asset GUID:
#   **/[Pp]ackages/*   ← kills Packages/manifest.json + packages-lock.json
#   *.meta             ← kills every asset's GUID (breaks all references)
!Packages/
!Packages/**
!**/*.meta
```

Always commit `.meta` files and `Packages/manifest.json` + `packages-lock.json`.
