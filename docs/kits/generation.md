# Kit — Procedural generation

Maps, encounters, and loot from a seed. Where the grid, RNG, and spawners meet.

## Why

Roguelike and sim grid games generate content. This kit is two things: **weighted tables** (pick from a list by weight) and **generator pipelines** (an ordered sequence of steps that produces a map).

## Architecture

**Layers:** `Game.Core` + `Game.Definitions` (no Runtime bridge — the map output feeds the grid's Runtime adapter).

### `Game.Core`

```csharp
public sealed class WeightedTable<T>
{
    public void Add(T entry, int weight);
    public T Roll(ref Rng rng);            // deterministic
}

public interface IGenerationStep { void Run(GenerationContext ctx); }

public sealed class GenerationPipeline      // ordered steps (Core-only)
{
    public GenerationPipeline(IReadOnlyList<IGenerationStep> steps);   // the GeneratorDefinition SO projects into steps
    public GenerationContext Run(ulong seed);   // uses the MapGen RNG stream
}

public sealed class GenerationContext       // what steps mutate
{
    public GridDraft Grid;                  // grid-and-spatial output, in progress
    public List<SpawnPlacement> Spawns;     // → spawners-and-waves
    public BiomeId Biome;
    public Rng Rng;
}

public sealed class GridDraft               // the map being built
{
    public int Width, Height;
    public GridMap ToGridMap();              // finalise into the Core grid (the handoff)
    // mutable terrain/occupancy that steps fill in
}

public readonly struct SpawnPlacement       // → spawners-and-waves
{
    public readonly UnitDefinitionRef Unit;  // units.md
    public readonly Coord At;
    public SpawnPlacement(UnitDefinitionRef unit, Coord at) { Unit = unit; At = at; }
}

public readonly struct BiomeId { public readonly string Value; public BiomeId(string value) => Value = value; }
```

**Steps** are small classes: `RoomsAndCorridors`, `CellularAutomata`, `BSP`, `PrefabRooms`, `Decorate`, `PlaceExits`. A new *algorithm* is one class; a new *level style* is an asset.

### `Game.Definitions`

- `GeneratorDefinition` (SO): the ordered steps + parameters. It exposes `IGenerationStep[] Steps` (the `Game.Definitions` → `Game.Core` projection the pipeline takes), plus the generator parameters (size, room count, biome).
- `BiomeDefinition` (SO): tile set, entity set, parameters.
- `LootTableDefinition` / `EncounterTableDefinition` (SO): a `WeightedTable<T>` as content.

## Composition

- **Output** is a grid ([grid-and-spatial.md](grid-and-spatial.md)) + spawn placements ([spawners-and-waves.md](spawners-and-waves.md)).
- **RNG** comes from the dedicated `MapGen` stream ([random.md](random.md)).
- **Prefabs/tiles** resolve through the content catalog ([content-loading.md](../architecture/content-loading.md)).
- **Save** stores the seed (+ optionally the result) as an `ISaveable` section (key `"generation"`) — regeneration from seed reproduces the run.

## Determinism

Whole-pipeline determinism: same seed → same map. Steps iterate in a defined order and draw only from the `MapGen` stream ([random.md](random.md)) — never `Dictionary` order or wall-clock time.

## Validation & retry

A generated map must be **valid** (connected; a path from start to exit). Validate, and on failure **retry with a derived sub-seed** — deterministic and bounded (max N attempts, then fall back to a hand-authored map).

## Authoring & preview

Configure the pipeline as a `[TableList]` of steps (no graph editor), and give it a **"Generate preview"** button that renders a sample map and its validation result. See [designer-preview.md](../tooling/designer-preview.md).

## Not

- **Not a specific algorithm** — rooms-and-corridors is one implementation among several.
- **Not a visual node graph** — editor tooling stays lean.
- **Not non-deterministic** — same seed → same map, always.

## Test list

- `WeightedTable.Roll` respects weights (distribution over N rolls).
- Same seed → identical map; different seed → different.
- Validation rejects disconnected maps; retry produces a valid one within the cap.
- Pipeline steps run in order and mutate the context as expected.
- Regenerating from a saved seed reproduces the map.
