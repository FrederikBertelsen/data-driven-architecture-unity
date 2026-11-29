# Repo & Workflow Hygiene

Process, not architecture — but the wrong settings cause a class of "valid-but-wrong" merge bugs that are expensive to untangle.

## Required Unity settings

Edit → Project Settings:

- **Editor → Asset Serialization:** `Force Text`. Scenes, prefabs, and SOs become diffable YAML.
- **Version Control → Mode:** `Visible Meta Files`.
- **Version Control → Asset Serialization:** `Force Text`.

Without Force Text, `.unity`/`.prefab`/`.asset` files are binary and cannot be merged.

## `.gitignore`

Ignore Unity's generated folders:

```
# macOS
.DS_Store

[Ll]ibrary/
[Tt]emp/
[Oo]bj/
[Bb]uild/
[Bb]uilds/
[Ll]ogs/
[Uu]serSettings/

# Unity regenerates these project files; do not commit them…
*.csproj
*.sln
*.user
# …but the hand-written headless test project IS committed:
!Tests/**/*.csproj
# A C# template would also ignore these — they MUST be tracked:
!Packages/
!Packages/**
!**/*.meta
```

The `!Tests/**/*.csproj` line matters: the `Tests/Core.Tests/Core.Tests.csproj` is hand-written (see [testing.md](testing.md)) and must be committed. A blanket `*.csproj` ignore would drop it.

## `.gitattributes` — YAML merge and LFS

```
*.cs text diff=csharp

# Unity YAML
*.unity   merge=unityyamlmerge
*.prefab  merge=unityyamlmerge
*.asset   merge=unityyamlmerge
*.meta    merge=unityyamlmerge

# Large binaries via LFS
*.png  filter=lfs diff=lfs merge=lfs -text
*.psd  filter=lfs diff=lfs merge=lfs -text
*.wav  filter=lfs diff=lfs merge=lfs -text
*.fbx  filter=lfs diff=lfs merge=lfs -text
```

Configure the merge driver (run once, per machine). Find the `UnityYAMLMerge` binary inside your Editor
install — **the path differs by platform/version; don't assume `Contents/Tools/`:**

```sh
git config --global merge.unityyamlmerge.name "Unity SmartMerge"
# macOS:   /Applications/Unity/Hub/Editor/<version>/Unity.app/Contents/Helpers/UnityYAMLMerge
# Windows: C:/Program Files/Unity/Hub/Editor/<version>/Editor/Data/Tools/UnityYAMLMerge.exe
# Linux:   <editor>/Editor/Data/Tools/UnityYAMLMerge
git config --global merge.unityyamlmerge.driver '"<path-to-Unity>/UnityYAMLMerge" merge -p %O %B %A %A'
```

Verify it runs (`"<path>" merge` prints usage). SmartMerge resolves most scene/prefab conflicts automatically. Where it cannot, the conflict is at least structured.

## Always commit `.meta` files

`.meta` files hold the GUIDs that every reference depends on. Losing or regenerating one breaks every reference to that asset. Never add `*.meta` to `.gitignore`.

> **C#-template hazard.** If the repo also contains .NET projects (a headless test project, a console
> harness), a general C#/VS `.gitignore` will **silently drop Unity's `Packages/manifest.json` +
> `packages-lock.json`** (its `**/[Pp]ackages/*` rule) and **every `.meta` file** (its `*.meta` rule) —
> breaking all references. Un-ignore them explicitly and commit the manifest + lock. See
> [unity-and-dotnet.md](unity-and-dotnet.md).

## Git LFS

Track art and audio with LFS so the repository stays fast and clones stay small. Add patterns to `.gitattributes` (above) and run `git lfs install` once per machine.

## Conventions that cut conflicts

- **Prefab everything.** Keep scenes thin; two people editing one scene conflict often.
- **Split scenes** by area so different people edit different files.
- **Folder ownership.** One person owns a content folder where possible.
- **Small, frequent commits.** Easier merges and clearer history.

## Documentation discipline

Keep a small set of living docs:

- **`CONTEXT.md`** — a glossary of the project's domain vocabulary. Shared language prevents drift and helps LLMs.
- **ADRs** (`docs/adr/`) — one short file per significant decision: context, decision, consequences. Record *why*, especially when deviating from these principles.

These are cheap and pay off repeatedly.

> This section is guidance for **game projects** built on this architecture. This documentation repository is itself a doc set, and it plays the `CONTEXT.md` role with [glossary.md](../glossary.md).

## Anti-patterns

- **Binary serialization** — undiffable, unmergeable.
- **Ignoring `.meta` files** — broken references.
- **Large binaries in plain git** — slow clones.
- **One giant scene** — merge conflicts.
- **No ADRs** — the same decisions get relitigated; deviations are forgotten.
