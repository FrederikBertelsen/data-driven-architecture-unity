# Agent ↔ Unity Integration

How to give a coding agent (OpenCode, Claude Code, Cursor, …) a **live feedback loop** with the Unity Editor: read the console, run tests, inspect the scene, trigger editor actions, and verify its own changes — instead of you copy-pasting console output back and forth.

Two mechanisms:

| | **Unity CLI** (preferred) | **MCP server** |
|---|---|---|
| Transport | shell commands | Model Context Protocol |
| Best for | agents that can run shell commands (OpenCode, Claude Code, Codex) | agents that cannot run shells |
| Cost | free | free (server); you pay for the model |
| Token cost | low — no tool schemas | high — schemas load into context (~23k tokens for 48 tools, before any work) |
| Requires | Unity 6.0+, a Unity sign-in | a server package + a matching bridge |

Unity's own guidance: **if the agent can run shell commands, use the CLI directly** — it is faster and uses fewer tokens than MCP.

> **Status note (Nov 2026).** Unity **deprecated the MCP server inside the AI Assistant package** and replaced it with `unity mcp` in the Unity CLI. The CLI left beta at 1.0.0. Third-party MCP servers are unaffected. Verify exact commands against the current [Unity CLI docs](https://docs.unity.com/en-us/unity-cli).

---

## Option A — Unity CLI (recommended for OpenCode)

The CLI is a standalone `unity` binary that manages editors, drives a **running** Editor, and evaluates C# live.

### Setup

```sh
# Install (macOS/Linux; see docs for Windows)
curl -fsSL https://unity.com/install.sh | bash

unity --version
unity auth login                 # driving an Editor needs a signed-in session

# In your project folder:
unity pipeline install           # adds com.unity.pipeline (Unity 6.0+)
unity pipeline editors           # confirm: Pipeline: Installed
```

`com.unity.pipeline` is **experimental** — expect it to evolve.

### Driving the Editor

```sh
unity command                    # list what the connected Editor exposes
unity command <command-name>     # run one

# Live C# REPL inside the running Editor (no recompile, no domain reload):
unity command script eval --code "return Application.version;"
unity command script eval --code "return UnityEditor.EditorApplication.isPlaying;"
unity command script eval --file path/to/script.cs
```

`eval` is compiled with Roslyn and runs on the Editor's main thread, so it reaches any engine or editor API. It is **token-gated** (security token) precisely because it is powerful.

### Exposing your own commands

Any static method becomes an agent-callable command with `[CliCommand]`:

```csharp
using Unity.Pipeline.Commands;
using UnityEngine;

public static class GamePipelineCommands
{
    [CliCommand("validate-content", "Run the content validator and return the error count")]
    public static int ValidateContent()
        => ContentValidator.ValidateAll().Count;

    [CliCommand("greet", "Log a greeting and return its length")]
    public static int Greet([CliArg("name", "Who to greet", Required = true)] string name)
    {
        Debug.Log($"Hello, {name}!");
        return name.Length;
    }
}
```

`unity command validate-content` runs it against the connected Editor. This is how you turn your project's own tooling (validation, catalog rebuild, content-studio actions) into agent tools — and it fits this architecture directly (see [validation.md](validation.md)).

### Why it beats MCP here

- **Structured output:** `--format json` / `--format tsv`, results on stdout, errors on stderr, exit codes `0`/`1`/`130`. A model gets parseable results instead of scraped console text.
- **Self-describing:** `unity command` with no args lists what the Editor exposes, so the agent discovers capabilities at runtime.
- **Tight loop:** `eval` answers in milliseconds against an instance that is already up, versus edit → recompile → relaunch.

---

## Option B — MCP server

Use MCP when the agent cannot run shell commands, or does not write command lines reliably. The architecture is always the same:

```
AI client (OpenCode, …)
    │  MCP protocol (stdio or HTTP)
    ▼
MCP server / relay  ──IPC (named pipe / Unix socket)──▶  Unity Editor bridge  ──▶  tools
```

### Which server

| Server | License | Notes |
|---|---|---|
| **Unity CLI `unity mcp`** | Unity | Official; Unity 6.0+; built on `com.unity.pipeline`; needs a Unity sign-in. Free. |
| **MCP for Unity** (CoplayDev) | MIT | Most popular; Unity 2021.3 LTS–6.x; needs Python 3.10+ with `uv`; ~50 tools; its own `unity-mcp` CLI. HTTP at `localhost:8080/mcp` by default. |
| **AI Game Developer** (IvanMurzak) | Apache-2.0 | Unity 2022.3+; runs locally or via the ai-game.dev cloud relay; tools also work in a built game. |
| **MCP Unity** (CoderGamester) | MIT | Unity scene, console, Play mode, and test tools; needs Node.js 18+. |

Pick by **the loop you need**, not the longest tool list. The agent should be able to: read console errors, report compile/Play state, run EditMode and PlayMode tests, read the scene, and take a screenshot.

> On Unity 2021/2022 the official CLI path is unavailable — choose a third-party server.

### Installing (example: MCP for Unity)

In Unity: **Window → Package Manager → + → Add package from git URL**, then paste the package URL, and use the setup wizard to install Python/`uv` and pick your clients. The wizard writes most client configs for you; OpenCode is configured by hand (below).

### Configuring OpenCode

OpenCode reads MCP servers from `opencode.jsonc` under **`mcp.servers`** (V2 does not put server names directly under `mcp`). Add one with the CLI, or by hand:

```sh
opencode mcp add unity --url http://localhost:8080/mcp
opencode mcp list
```

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "unity": {
        "type": "remote",
        "url": "http://localhost:8080/mcp"
      }
    }
  }
}
```

For a **stdio** server (a command OpenCode starts):

```jsonc
{
  "mcp": {
    "servers": {
      "unity": {
        "type": "local",
        "command": ["<server-binary>", "--mcp"],
        "cwd": ".",
        "environment": { "LOG_LEVEL": "info" }
      }
    }
  }
}
```

Notes:
- Servers connect automatically; use `"disabled": true` (not an `enabled` field) to keep one configured but disconnected.
- Tools are named `<server>_<tool>`; under the default **Code Mode** they appear grouped as `tools.<server>_<tool>(…)`.
- Restrict or hide tools with permission actions, e.g. deny destructive ones:
  ```jsonc
  { "permissions": [ { "action": "unity_*delete*", "resource": "*", "effect": "deny" } ] }
  ```
- `opencode mcp list` shows connection state; `/mcps` in the TUI manages connect/auth.

See the [OpenCode MCP docs](https://opencode.ai/docs/mcp-servers) for the full field reference (timeouts, OAuth, `codemode`, `protocol`, `pool`).

---

## Safety

An Editor connection can write scenes, prefabs, and scripts. Treat it like giving a teammate write access.

- **Commit before you let the agent act.** Review every diff; agents change `.unity`/`.prefab`/`.asset` files.
- **Keep the bridge local.** Unity's pipeline server and the open-source bridges listen on **localhost only**.
- **Approve clients.** Direct MCP connections require explicit approval; approved clients are remembered.
- **Beware remote relays.** AI Game Developer defaults to the ai-game.dev cloud relay — pick the **local** connection if your project must not leave the machine.
- **Gate `eval`.** It reaches Unity's entire API. Keep the security token on; never expose it to an untrusted client.
- **One agent per Editor.** Two agents (or two servers) on one Editor trigger recompiles and route calls to the wrong place.
- **Turn it off for production builds.** The Pipeline runtime component is dev/QA-only.

---

## How this fits the architecture

The integration is a **tool surface**, not an architectural layer. It changes nothing about the design; it makes the design faster to build and verify.

The loop it enables:

1. Agent edits `Game.Core` / `Game.Definitions` / `Game.Runtime` code.
2. Agent runs the **headless** tests: `dotnet test Tests/Core.Tests` — no Unity needed, milliseconds. See [testing.md](testing.md).
3. Agent asks Unity to compile and **read the console** for errors; fixes them.
4. Agent runs **EditMode/PlayMode** tests through the Editor.
5. Agent verifies content with your **validator** (exposed as a `[CliCommand]`), catching duplicate IDs and broken references. See [validation.md](validation.md).
6. Agent commits a change that is known to compile and pass.

Because `Game.Core` has **no Unity reference** (see [assemblies-and-folders.md](../architecture/assemblies-and-folders.md)), most of the loop runs without the Editor at all. The Unity connection is for the parts that genuinely need the engine: scene/prefab state, Play mode, and the Editor's compile.

### Recommended `[CliCommand]` surface

Expose your project's own tools so the agent uses them instead of guessing:

```csharp
[CliCommand("content.validate", "Validate all content; returns error count")]
[CliCommand("content.rebuild-catalog", "Rebuild the ContentCatalog from folders")]
[CliCommand("content.new", "Create a new definition asset (type, id)")]
```

If you use **Tri-Inspector**, its **Tri Project Validator** already exposes `unity command tri validate_project` (plus `tri validate_scenes` and `tri validate_asset --global_id <id>`) when Unity Pipeline is installed — so content validation is available to the agent without writing a command.

These map one-to-one onto the [recipes](../guides/recipes.md), so an agent can "add content" or "add a mechanic" by calling the same tooling you use.

---

## Which should you use?

- **OpenCode / Claude Code / Codex** (can run shell commands) → **Unity CLI** (`unity command`, `unity command script eval`). Fewer tokens, faster, self-describing.
- **An agent that cannot run shells, or a model that does not drive a CLI well** → **MCP server**.
- **Unity 2021/2022** → a third-party MCP server (the CLI needs Unity 6.0+).

Either way, the value is the same: the agent can **observe → act → verify** without a human relaying output.
