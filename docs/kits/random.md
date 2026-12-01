# Kit — Random

Seeded, stream-separated randomness. Same seed + inputs → same run.

## Why

Roguelikes and sims need reproducibility: replays, reproducible bug reports, consistent save/load, deterministic tests. Unity's `Random` and `System.Random` can't give you that (their algorithms aren't stable across versions/platforms, and they're global).

## Three rules

1. **Own the algorithm.** A small fixed PRNG in `Game.Core` (PCG32 / xorshift128 / SplitMix64) — never `UnityEngine.Random` or `System.Random` in the sim.
2. **Save the state, not just the seed.** A mid-run save must resume the *exact* sequence → persist the generator state.
3. **Separate streams.** One master seed → independent per-system streams. Otherwise one added roll in combat shifts every later roll in loot, maps, etc.

## Architecture

**Layers:** `Game.Core` only (no `Game.Definitions` or Runtime — this kit is an algorithm, not content).

### `Game.Core`

```csharp
public struct Rng            // fixed algorithm, integer-first
{
    public RngState State;
    public uint NextUInt();
    public int  NextInt(int minInclusive, int maxExclusive);
    public bool NextChance(int perMille);       // 1000 = always, matches the stat convention
    public void Shuffle<T>(IList<T> list);       // deterministic Fisher–Yates
}

public struct RngState { public ulong A, B; }    // serializable

public sealed class RngStreams
{
    public RngStreams(ulong masterSeed);         // derives each stream via SplitMix64(seed, channel)
    public ref Rng Get(RngChannel channel);
    public RngState[] Capture();                 // → save
    public void Restore(RngState[] states);      // ← load
}

public enum RngChannel { Combat, Loot, MapGen, Encounters, AI }   // sim streams only; presentation RNG is separate
```

**Where it lives:** the algorithm and `RngStreams` are `Game.Core`; a Root service holds the master seed and stream states and writes them into the **save**.

## Composition

- **Generation** ([generation.md](generation.md)), **loot rolls**, **encounter selection**, **AI tie-breaks**, **crit/resist rolls** — each pulls from its named stream.
- **Save** stores the master seed + every stream's `RngState` as an `ISaveable` section (key `"rng"`).

## Determinism hazards (the checklist)

- **No floats in sim logic** — integer/per-mille (matches stats + grid costs).
- **No unordered iteration** — `Dictionary`/`HashSet` order isn't stable; iterate sorted/ordered collections in the sim.
- **No wall-clock time** — ever, in the sim.
- **No `GetHashCode()`** for anything affecting outcomes.
- **Presentation RNG is free** — VFX jitter, idle animation may use Unity's RNG; it never touches the sim.

## Not

- **Not `System.Random` / `UnityEngine.Random` in the sim** (unstable, global).
- **Not one global generator** (stream separation).
- **Not seeded from wall-clock** except optionally at new-run start — and then **recorded**.

## Test list

- Same seed → identical sequence; different seed → different.
- `NextInt` bounds (inclusive min, exclusive max), `NextChance` distribution, and `Shuffle` permutation.
- Stream independence: rolling on `Loot` doesn't change `Combat`'s next value.
- Save/restore: capture state, roll, restore, roll → matches the uninterrupted sequence.
