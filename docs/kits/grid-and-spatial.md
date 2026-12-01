# Kit — Grid & spatial

The space model. For 2D grid games this is the foundation everything else sits on.

## Why

The core architecture has no notion of space. Grid math is engine-agnostic, so it lives in **`Game.Core`** — pure C#, deterministic, testable headless. Unity's `Tilemap` is the **authoring surface and view**, never the sim's source of truth.

> Seeded from a prior project's console-fork battle grid (**Mechanomancer**): its algorithms (A*, range flood-fill, Bresenham LOS) are proven, and this kit keeps them — with fixes. See the **"Do not copy"** notes.

## Architecture

**Layers:** `Game.Core` + `Game.Definitions` + `Game.Runtime`.

### `Game.Core` — the algebra (no Unity, no I/O)

```csharp
public readonly struct Coord : IEquatable<Coord>   // value type, proper hash
{
    public readonly int X, Y;
    public Coord(int x, int y) { X = x; Y = y; }
    public int ManhattanTo(Coord o);
    public int ChebyshevTo(Coord o);
    public static Coord operator +(Coord a, Coord b);
}

public enum Direction { N, E, S, W, NE, NW, SE, SW }
public readonly struct TerrainId { public readonly string Value; public TerrainId(string value) => Value = value; }

public static class Neighbours
{
    public static readonly (int dx, int dy)[] Four;
    public static readonly (int dx, int dy)[] Eight;
    public static bool InBounds(Coord c, int width, int height);   // (uint)X < width && (uint)Y < height
    public static Coord Step(Coord c, Direction d);                // c + the direction's (dx, dy)
}

public interface IGridSpace          // the minimal seam everything spatial depends on (terrain + blocking)
{
    int Width { get; }
    int Height { get; }
    bool InBounds(Coord c);
    bool IsWalkable(Coord c);
    bool IsBlocked(Coord c);
}

public interface ITerrain            // static layer, from content
{
    bool IsWalkable(Coord c);
    int  MoveCost(Coord c);          // integer; Straight=10, Diagonal=14
    bool BlocksSight(Coord c);
}

public interface INavGrid : IGridSpace, ITerrain { }   // what navigation needs

public interface IOccupancy          // occupancy layer, opaque occupant id — NO factions
{
    bool TryGetOccupant(Coord c, out UnitId occupant);
    void Place(Coord c, UnitId unit);
    void Move(Coord from, Coord to);
    void Remove(Coord c);
}

public readonly struct PathResult
{
    public readonly bool Found;
    public readonly IReadOnlyList<Coord> Cells;
    public PathResult(bool found, IReadOnlyList<Coord> cells) { Found = found; Cells = cells; }
}

public interface IShape { IEnumerable<Coord> Cells(Coord origin, Direction facing); }
// Diamond, Square, Line, Cone, Blast

public sealed class GridMap : INavGrid                // terrain + blocking (Core, headless-testable)
{
    public GridMap(int width, int height, TerrainId[] tiles);
    // Width · Height · InBounds · IsWalkable · IsBlocked · MoveCost · BlocksSight
}

public sealed class OccupancyGrid : IOccupancy        // who is where (Core)
{
    public bool TryGetOccupant(Coord c, out UnitId unit);
    public void Place(Coord c, UnitId unit);
    public void Move(Coord from, Coord to);
    public void Remove(Coord c);
}
```

`GridMap` and `OccupancyGrid` are **Core state**; the Runtime `TilemapReader` builds them at load and hands them to [`UnitRegistry`](units.md), which owns both. Who occupies a cell is separate from the terrain — navigation that must path around units takes the `IOccupancy` alongside the grid.

`MapNavigation` (static) provides the algorithms:
- `FindPath(INavGrid grid, Coord from, Coord to, IOccupancy occupancy = null)` — A*, 8-neighbour, integer costs from `ITerrain.MoveCost`, deterministic neighbour order; pass `occupancy` to path around units, or `null` to ignore them.
- `TilesInRange(INavGrid grid, Coord origin, int range, bool flying, IOccupancy occupancy = null)` — BFS flood-fill; `flying` traverses through blockers but still excludes them from the result.
- `HasLineOfSight(INavGrid grid, Coord from, Coord to)` — Bresenham against `ITerrain.BlocksSight` (note: asymmetric; offer symmetric shadowcasting where needed).

### `Game.Definitions` — the content

- `TerrainDefinition` (SO): id, walkable, move cost, blocks sight, art.
- `MapDefinition` (SO): width, height, tile array of terrain ids — **a level is an asset**.
- `ShapeDefinition` (SO): wraps an `IShape` so abilities reference shapes.

### `Game.Runtime` — the bridge

- `TilemapReader` — reads the Unity `Tilemap` layers at `scope.Enter()` and builds a Core `GridMap` (+ `OccupancyGrid`). The only type that touches `UnityEngine.Tilemaps`.
- `TilemapView` — one-way: grid change events → a Unity `Tilemap`.

The **state** (`GridMap`, `OccupancyGrid`) is in `Game.Core`, so tests and headless previews construct it directly; only the reader and view are Unity-side.

## Authoring: Tilemap → grid

Paint in a Unity **Tilemap** (stacked layers, e.g. `Ground` / `Wall` / `Overlay`) — it already supports everything a designer needs. A thin **`Game.Runtime` adapter reads the Tilemap at `scope.Enter()`** and builds the Core `GridMap` + `OccupancyGrid` in memory.

- **Always current** — the designer just presses Play; no bake button.
- **No asset writes**, no import loops, no git churn.
- **Ships with the scene** — the Tilemap serialises into the build.
- **Core stays clean** — only the adapter touches `UnityEngine.Tilemaps`.

Keep an **optional build/CI bake** (Tilemap → `MapDefinition`) **only for headless** runs (console sim, `dotnet test`), which have no Tilemap. The game itself never needs it.

## Composition

- **Targeting** gains spatial implementations (`NearestEnemy`, `InRange(shape)` anchor).
- **AoE lives in the effect, not `ITargeting`** — an area effect walks the shape's cells from the anchor (`IShape.Cells`); the canonical targeting primitive stays single-target.
- **Effects** act on space through a spatial context extension (`ISpatialContext : IEffectContext`) adding `MoveTo(coord)` and `Knockback(dir, n)`; the base `ctx.Push` stays in [appendix/core-types.md](../appendix/core-types.md).
- **Pathfinding** is a pure query; movement is a system that consumes a path and advances a unit (see [turn-and-phase.md](turn-and-phase.md)).
- **Units** ([units.md](units.md)) occupy the grid; the occupancy layer is the bridge.
- **Save** serializes the `OccupancyGrid` + terrain diffs as an `ISaveable` section (key `"occupancy"`), owned by the map/encounter scope's `MapState` service alongside `"units"` — not the whole map (the map is content).

## Determinism

- Integer cell math, integer move costs — **no floats**.
- Deterministic neighbour iteration and path tie-breaking (same input → same path).

## Not

- **Not continuous space** — no navmesh, no colliders. That's a different shape.
- **Not Unity's Tilemap as state** — it is authoring + view; the Core grid is the truth.
- **Not per-tile MonoBehaviours** — one `GridMap`, one view.
- **Not faction-aware** — occupancy holds an opaque `UnitId`; teams live in game code.

## Do not copy (from the seeded implementation)

- Occupancy must **not** bake team/faction into the cell.
- **No hardcoded grid-size caches** (a `6×6` neighbour cache silently returns empty neighbours for other sizes).
- **No `Console`/I/O inside Core** — return a `PathResult`, not `null` + a log.
- **No `float` distances** in the sim (use integer cost).
- **No id like `x*10000+y`** — it collides; use a proper hash.

## Test list

- Grid: bounds, indexers, occupancy place/move/remove; `Neighbours.Step` offsets each direction.
- Path: straight, diagonal, around a blocker, unreachable, blocked-but-interactable → path adjacent, corner-to-corner, never revisits a tile.
- Range: `0`, `1`, `2`, blocked excluded, `flying` reaches behind blockers, corner origin, no duplicates, origin excluded.
- LOS: clear (h/v/diagonal), blocked, adjacent, grazing.
- Shapes: each shape's cell set for a given origin/facing.
- Determinism: same grid + start/end → identical path.
