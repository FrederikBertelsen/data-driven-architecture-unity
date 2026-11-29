# Logging

The runtime logging surface is a **~30-line static wrapper** over `Debug.Log` — one of the thin glue layers (see [principles.md §4](../principles.md#4-use-commodity-tools-for-commodity-problems)). It has no config asset and no runtime framework.

What this page does **not** do is build the framework the [anti-patterns page](../guides/anti-patterns.md) refuses: a runtime logger + config asset + config editor. The two extras below are optional and are **not** runtime infrastructure:

- the **filter set** is ~30 lines, added only if you hit a filtering case the Console genuinely cannot express;
- the **console window** is editor **dev tooling** — the same category as the content studio. It never runs in a build and never touches gameplay code.

Use `Debug.Log` behind the wrapper, and let Unity's Console do the filtering.

## The wrapper

```csharp
public static class Log
{
    public static void Info(string cat, string msg)  => Debug.Log($"[{cat}] {msg}");
    public static void Warn(string cat, string msg)  => Debug.LogWarning($"[{cat}] {msg}");
    public static void Error(string cat, string msg) => Debug.LogError($"[{cat}] {msg}");
}
```

Usage:

```csharp
Log.Info("Battle", $"Unit {id} moved to {pos}");
Log.Warn("Save", "Save file missing; starting new game");
```

## Categories via the prefix

Categories are the `[Battle]`, `[Save]`, `[Dialog]` prefixes. Unity's Console **search box** filters on these substrings, and its **type toggles** filter Error/Warning/Log.

That covers the vast majority of filtering needs with zero infrastructure.

## Stripping logs from builds

Remove debug output from release builds at zero cost:

```csharp
[Conditional("UNITY_EDITOR")]
public static void Info(string cat, string msg) => Debug.Log($"[{cat}] {msg}");
```

`[Conditional]` removes the call site entirely when the symbol is not defined. Use `UNITY_EDITOR`. To also keep logs in development builds, add a second attribute — `ConditionalAttribute` is `AllowMultiple`, and the call is emitted if **any** listed symbol is defined:

```csharp
[Conditional("UNITY_EDITOR")]
[Conditional("DEVELOPMENT_BUILD")]
public static void Info(string cat, string msg) => Debug.Log($"[{cat}] {msg}");
```

`[Conditional]` takes a single bare symbol per attribute — `[Conditional("A || B")]` does **not** compile.

Keep `Warn`/`Error` unconditioned so real problems still surface.

## When the Console is not enough

Unity's Console cannot express things like *"warnings from `[Battle]` **or** `[Save]`"* — it has a single substring box and type toggles, no OR and no categories.

If you actually hit that need, extend the wrapper with a **filter set** (about 30 lines). This **replaces** the simple wrapper above:

```csharp
public enum LogLevel { Info, Warn, Error }

public static class Log
{
    private static LogLevel _min = LogLevel.Info;
    private static readonly HashSet<string> _only = new();   // empty = all categories

    public static void SetFilter(LogLevel min, params string[] categories)
    {
        _min = min; _only.Clear();
        foreach (var c in categories) _only.Add(c);
    }

    public static void Info(string cat, string msg)  => Emit(cat, LogLevel.Info, msg);
    public static void Warn(string cat, string msg)  => Emit(cat, LogLevel.Warn, msg);
    public static void Error(string cat, string msg) => Emit(cat, LogLevel.Error, msg);

    private static void Emit(string cat, LogLevel level, string msg)
    {
        if (level < _min) return;
        if (_only.Count > 0 && !_only.Contains(cat)) return;
        Debug.Log($"[{cat}] {msg}");
    }
}
```

Call `SetFilter` from a menu item, a debug overlay, or startup config — not from the Console window (you cannot run code there).

## A custom console window (optional)

If you want full control over filtering, build a console window as **dev tooling**:

1. Implement `ILogHandler` to capture every log:

```csharp
// LogEntry is your own struct: { LogType Type; string Message; }
public sealed class CaptureHandler : ILogHandler
{
    public readonly List<LogEntry> Entries = new();
    public void LogFormat(LogType type, Object ctx, string fmt, params object[] args) { /* store */ }
    public void LogException(Exception ex, Object ctx) { /* store */ }
}

Debug.unityLogger.logHandler = new CaptureHandler();
```

2. Draw an `EditorWindow` with a checkbox per category, a level filter, and a list.

**Check off-the-shelf first:** Editor Console Pro and similar assets already do per-category filtering, regex search, and per-object filtering. Buy before you build.

The runtime logger only **emits**; the console only **consumes**. The window never affects gameplay code.

## Log files

Persist logs to disk for crash reports and playtests:

- Implement a second `ILogHandler` (or a listener) that appends to a file under `Application.persistentDataPath`.
- Rotate or cap file size; keep the last N sessions.
- Include a timestamp, category, and level per line.
- Strip file logging in release builds unless the player opts into diagnostics.

```csharp
public sealed class FileLogHandler : ILogHandler
{
    private readonly StreamWriter _writer;
    public FileLogHandler(string path) => _writer = new StreamWriter(path, append: true) { AutoFlush = true };
    public void LogFormat(LogType type, Object ctx, string fmt, params object[] args)
        => _writer.WriteLine($"{DateTime.Now:HH:mm:ss} [{type}] {string.Format(fmt, args)}");
    public void LogException(Exception ex, Object ctx) => _writer.WriteLine(ex);
}
```

## Anti-patterns

- **A logging framework** — logger + config asset + custom editor for `Debug.Log`.
- **Editor-coupled runtime logging** — file/capture handlers are fine; they must not reference `UnityEditor` in runtime assemblies.
- **Hardcoding enum options in an editor** — drift; derive from the enum.
- **Reading config from a ScriptableObject at runtime for logging** — a static `SetFilter` is simpler.
