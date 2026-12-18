# Journal — `beahiv`

The task/design log for this repo, newest first. Every task/PR gets an entry recording **Why**,
**What**, **Design decisions**, and **Follow-ups** — see
[Task & Design Summaries](AGENTS.md#task--design-summaries) in [AGENTS.md](AGENTS.md) for the rules.
Write the entry as part of the change, not after the fact.

<!-- New entries go directly below this line. -->

## README: fix LaTeX rendering on GitHub

- **Why** — the "Technical details" equations rendered wrongly on GitHub.
- **What** — [README.md](README.md): `$$…$$` blocks → ```` ```math ```` fences, inline `$…$` →
  `` $`…`$ ``; matrix subscripts as `\text{pointy}`/`\text{flat}`; dropped a duplicated
  "degrees". Formulas re-checked against `coords.py` and unchanged. Docs only.
- **Design decisions** — GitHub runs Markdown over `$`-delimited maths first, so `\\` row breaks
  get collapsed and paired `_` subscripts turn into emphasis; the fenced and backtick forms are
  passed to MathJax untouched.

## README: matrix form of the BNG → axial map

- **Why** — the "Technical details" section had a started-but-empty "Indexing" subsection; the
  user asked for the (X, Y) → (q, r) relation as matrix equations.
- **What** — [README.md](README.md) "Indexing": per-orientation matrices giving $(q_f, r_f)$ from
  $(X - X_0, Y - Y_0)$, plus a step-by-step account of cube rounding and why rounding q, r
  separately is wrong. Docs only.
  Then a de-duplication pass over the README:
  - "Axial coordinates and orientation" no longer repeats the formulas as code; it links to
    "Indexing", which is now the one place they live.
  - "Size and measure" links to "Cell size" rather than restating the size rules; the Bulk
    operations float-id paragraph links to "Why 52 bits"; a `get_parents` example comment no longer
    repeats the prose below it.
  - Stale bits fixed: `side_length=` → `size=` (timing table, pyarrow UDF note, whose quoted
    `TypeError` text was also out of date), the Testing round-trip line (keyword-only `encode`,
    measures), the DuckDB example's missing `import beahiv as bh` and undefined `size`, and the
    "Versatile" bullet (the q/r offsets are constants, not parameters).
  - New "Technical details → Size encoding": the 12-bit size field as a formula, a table of
    exponent ranges/steps, worked examples, and why binary keeps 2x/0.5x valid. The terse "Size."
    paragraph under Cell identifiers now links to it. Examples and claims checked against
    `pack_size`/`unpack_size`.
- **Design decisions** — written as the inverse (q, r from X, Y) as asked, with the forward map
  ($3sM^{-1}$) below it. Matrices factor out $1/(3s)$ so the entries are small integers and $\sqrt3$.
- **Follow-ups** — overlap left alone: the intro, Philosophy, Design goals and "Why not H3?" all
  make the local-not-global case; "polyfill is the only point-in-polygon query" appears in Install
  and the polyfill section, and Design goals' "no point-in-polygon queries" slightly contradicts it.

## Remove the deprecated lat-first functions

- **Why** — `1.0.0b1` is the first PyPI release, so there are no PyPI users to migrate, and the beta
  should test the API that 1.0.0 will freeze.
- **What**:
  - Removed `latlon_to_cell` ([geo.py](src/beahiv/geo.py) and the top-level export),
    `latlon_to_cell_batch` and `cell_to_latlon_batch` ([batch.py](src/beahiv/batch.py)).
  - [tests/test_geo.py](tests/test_geo.py), [tests/test_batch.py](tests/test_batch.py): the three
    deprecation tests now check the `lonlat` functions take and return lon first.
    [tests/test_skill_cli.py](tests/test_skill_cli.py): dropped the `_DEPRECATED` exception.
  - README, AGENTS.md and SKILL.md updated. SKILL.md keeps a line on moving off the old names.

## Package metadata and publish workflow for the PyPI beta

- **Why** — the package had no readme, licence, author or links in its metadata, so its PyPI page
  would have been blank; and a manual run of the publish workflow would have published.
- **What**:
  - [pyproject.toml](pyproject.toml): `readme`, `license`, `authors`, `keywords`, `classifiers` and
    `[project.urls]` (Documentation is the README, Changelog is this file).
  - [.github/workflows/publish.yml](.github/workflows/publish.yml): the publish step only runs on a
    tag push, so `workflow_dispatch` builds without publishing, as its comment says.
- **Design decisions**:
  - The condition is `github.event_name == 'push'`, not a check for a tag ref, because a manual run
    can be started from a tag and would pass that check.
  - Wheel only, no sdist: beahiv is pure Python, so the one `py3-none-any` wheel installs
    everywhere. An sdist was tried and dropped as not worth the extra config.
- **Follow-ups** — the README's relative link to SKILL.md won't work on PyPI, and the publish job
  doesn't run the tests or check the tag against the package version.

## Fix `test_cell_polygons_matches_scalar_cell_polygon`

- **Why** — it failed with `TypeError: pytest.approx() does not support nested data structures`: it
  passed `approx` a list of `(x, y)` tuples. pytest 9.1.1 accepted that but silently compared the
  tuples exactly; 9.2.0 (the `uv.lock` bump) raises.
- **What** — [tests/test_geometry.py](tests/test_geometry.py): compares the vertex lists with plain
  `==`. No library change.
- **Design decisions** — exact rather than a per-coordinate `approx`, because `_hexagons` promises
  `cell_polygon`'s vertices to the bit, and a tolerance would hide a break in that.

## Vectorised `polyfill`; README "Technical details" (OSTN15, equal-area)

- **Why** — follows up the review below: document findings 1 and 2, and fix 4 (`polyfill` at ~20µs a cell).
- **What**:
  - [src/beahiv/polyfill.py](src/beahiv/polyfill.py): `polyfill` takes `_CHUNK_CELLS` (2**18)
    candidates at a time over q, using `axial_to_cartesian_batch`, `shapely.contains_xy`, vectorised
    `shapely.contains`/`intersects`, and `encode_batch` for hits only. Its output is unchanged (same
    ids, same ascending order). Now 0.07–0.6µs per cell for overlap/centre and ~1µs for full.
  - [src/beahiv/geometry.py](src/beahiv/geometry.py): new `_hexagons` builds the polygons, shared
    with `cell_polygons`. Its vertex offsets come from `math` (`_VERTEX_OFFSETS`), not `np.cos`.
  - [tests/test_polyfill.py](tests/test_polyfill.py): the old per-cell loop is kept as
    `_reference_polyfill`. The new code is checked against it for a holed polygon, a
    multipolygon, a diagonal sliver and a union of cells (edges along cell edges), × both
    orientations × both measures × all predicates. A >2-chunk box is checked against a
    numpy-only centre test.
  - README: a new "Technical details" section covers OSTN15 (the impact, `pyproj sync` /
    `PROJ_NETWORK=ON`, how to check with `best_available`) and plane-vs-ground area. The
    equal-area bullets now link to it. The "sub-microsecond" claim is now 1–2µs, there's a
    `polyfill` timing note, and API rows were added for `Orientation` and `NEIGHBOUR_OFFSETS`
    (both were missing). The "Compact 64-bit cell identifiers" design goal now says ids survive
    float64 (JSON, pandas NaN coercion), linking to "Cell identifiers". SKILL.md rule 3 now
    covers OSTN15.
- **Design decisions**:
  - The centre test runs first for every predicate. A centre inside settles "overlap" and is
    necessary for "full", so hexagons are only built for the remaining cells. That also makes
    full ⊆ centre ⊆ overlap hold by construction.
  - Candidates are dropped when their centre is more than s outside the polygon bounds: the axial
    range is a parallelogram about twice the box's area.
  - Vertex offsets come from `math` so the polygons are bit-identical to `cell_polygon`, which
    matters when a polygon edge lies exactly on a cell edge.
  - Tried and dropped: skipping "full"'s exact test for cells more than s from the boundary.
    Prepared `dwithin` cost about as much per point (~0.4–1µs) as the `contains` it would save.
- **Follow-ups**: the WGS84 transformer still falls back silently. `only_best=True` returns `inf`
  rather than raising, so a real guard would check `TransformerGroup(...).best_available` at
  import or first use; not done (only documenting was asked for). Only one candidate shape is
  generated per chunk (q over the full r range), so some numpy work is wasted on very skewed boxes.

## Review: weaknesses in the core indexing (investigation only, no code changed)

- **Why** — I was asked for an outside review of whether the core point → cell indexing is sound.
- **What** — Probed it empirically (scratch scripts, not committed). With 20k random BNG points ×
  both orientations × both measures × sizes 3/7/50/1000m, every point fell inside its own
  `cell_polygon`, with zero scalar/batch mismatches, including at exact hex vertices. All 312
  tests pass. `bng_to_cell` takes ~1µs per call and `lonlat_to_cell` ~2µs.
- **Findings** (none fixed yet):
  - The WGS84 path depends on the environment. `_TO_BNG` uses OSTN15 only when
    `uk_os_OSTN15_NTv2_OSGBtoETRS.tif` is present: it isn't in pyproj's wheel, and on this machine
    it came from the user's PROJ cache. Without it, PROJ silently falls back to Helmert, moving
    points 0.5–4m. That changes the cell for 5% (London) to 11% (Cornwall) of points at 25m, and
    1–3% at 100m. A fix: `only_best=True`, or check the pipeline and raise.
  - Cells are equal-area on the map plane, not on the ground. The Transverse Mercator areal
    scale runs from 0.9992 (central meridian) to 1.0017 (Outer Hebrides), so ground areas
    differ by ~0.25%. README's "identical area, always" overstates this, and so does its
    "sub-microsecond" scalar claim (measured 1–2µs).
  - The id layout has no spatial locality: neighbour id deltas are ±1 and ±524,288 (r is in
    the low bits, q in the high ones), so sorted ids form strips. This matters for range or
    row-group pruning; it's the shelved Morton question.
  - `polyfill` takes ~20µs per output cell, because it calls Shapely once per cell in a Python
    double loop over an axial parallelogram. A 20×20km box at 25m takes 5s.
  - Minor: an `np.float32` scalar dispatches to the batch path and returns a 0-d array. On
    `experimental/rust` (where this review was run), the `xenoform-rs` source is an editable
    sibling path, so that branch can't be installed from a clean checkout.

## Morton ids: plan shelved, unused code removed

- **Why** — the user asked for the planned Morton ids to be finished (the bit-52 follow-up
  below) and for a comment on how useful they are with non-orthogonal (q, r). Measured in DuckDB,
  they gave no real benefit at this project's data scale. The user shelved the plan and had the
  unused internal code removed.
- **What**
  - Deleted `src/beahiv/morton.py` and `tests/test_morton.py`. Nothing used the internal
    `encode_morton`/`decode_morton`, and they were never exported, so the public API is
    unchanged.
  - Removed Morton references: README's "Future enhancements" section (Morton was its only
    item), the "likely a Morton flag" wording for bit 52 in README and the
    [cell_id.py](src/beahiv/cell_id.py) docstring, the `validate_cell_id` "shared with
    `decode_morton`" note, and the `morton.py` mentions in AGENTS.md. Bit 52 stays reserved,
    with no planned use.
  - The bit-52 flag, the batch Morton functions and the faster interleave that this task built
    first (step 1 below) were never committed.
- **Steps that led to shelving the plan**, in order:
  1. **Prototyped the plan.** Bit 52 became `MORTON_FLAG` (`RESERVED_BITS` 12 → 11), and
     `validate_cell_id(..., morton=)` made `decode` and `decode_morton` refuse each other's ids.
     `encode_morton`/`decode_morton` were exported, `batch.encode_morton_batch`/
     `decode_morton_batch` added, and the bit loops replaced with unrolled magic-number
     interleaving. Scalar encode went from 2.3 µs to 0.93 µs and decode from 3.4 µs to 1.9 µs.
     All gates passed.
  2. **Locality in key space, skewed basis.** Used dense synthetic lattices with random discs
     and squares 20–80 cells across. The metric was the number of aligned 4096-id blocks
     touched, relative to the ideal. Disc r=80: row-major plain 54×, Z-order on axial 3.1×,
     Z-order on offset coordinates 2.9×, square-grid Z-order 3.0×. Square ±80: 36×, 2.4×,
     2.1×, 2.2×. The 60° skew only turns blocks into √3:1 rhombi, costing about 5–10%; Z-order
     just needs a linear image of the lattice. Plain ids need the *fewest* ranges for an exact
     range query (one per q column). This made Morton look 10–20× better than plain ids, but
     on dense key space, not on real row groups.
  3. **DuckDB 1.5.5, real pruning.** Used 10M uniform points over 600 × 600 km (~28/km²,
     crime-like), 100 m FLAT cells, and the same rows sorted randomly, by plain `cell_id`, by
     Morton and by Hilbert. Each sort was stored as a DuckDB table (rows read, from
     profiling's `operator_rows_scanned`) and as Parquet with 100k-row groups (rows in groups
     whose min/max stats match, checked by timing). Results are means over 20 random boxes:
     - `x/y BETWEEN`, 5 km / 20 km: random 100%, plain 1.8% / 4.3%, Morton 3.3% / 4.7%,
       Hilbert 2.3% / 3.3%. Parquet query time: random 52 ms, every sorted order 4–6 ms.
     - On a Morton-sorted table: semi-join on `morton` 2.2% / 10% (DuckDB reduces it to one
       min..max). An `OR` of `morton BETWEEN` ranges read 36% / 85%, because DuckDB tables
       don't prune on a disjunction. `UNION ALL` of one query per range read 1.8% / 3.6%.
       Filtering on `cell_id` read 15% / 19%, because plain-id min/max only bounds q.
  4. **Why plain ≈ Morton there.** A 100k-row group covers about 3,600 km², more than the query
     box, so plain order's column-shaped strips are only about 6 km wide. A row-group-statistics
     model with smaller groups (standing in for denser data), 5 km box: 100k rows/group plain
     1.82%, Morton 3.28%, Hilbert 2.25%. 10k: 0.96%, 0.46%, 0.29%. 1k: 0.60%, 0.07%, 0.05%.
     Morton only wins once a row group covers less area than the query box.
- **Design decisions**
  - **Shelved.** At crime-data density with default row groups, the gain comes from sorting by
    *any* spatial key, and plain `cell_id` already is one. Morton ids would add a public API, a
    spent bit and a second id layout for no measurable improvement.
  - **Unused code removed rather than kept "for later".** With the plan shelved, `morton.py` had
    no callers. Keeping it would also have kept the bit-52 plan alive in the docs.
  - **If dense data ever needs it, Hilbert, not Z-order.** Hilbert prunes on x/y about 30% better
    than Z-order at every row-group size. A Z-order row group that spans one of the curve's jumps
    has a wide x/y bounding box. (The claim from step 2, "Hilbert touches the same blocks", only
    holds for aligned blocks of ids, not for real row groups.) Even then, a Morton or Hilbert
    *sort column* written alongside `cell_id` is enough, with no need to change the id format or
    spend bit 52.
- **Follow-ups**
  - The deleted code is recoverable from git (`aab3a14:src/beahiv/morton.py`).
  - GitHub issue #1 (should Morton be the default layout?) was already closed; these findings
    settle it as "no".
  - DuckDB practice regardless of key: write tables/Parquet `ORDER BY` a spatial key, filter on
    the column the data is sorted by (or on raw x/y), and use `UNION ALL` rather than `OR` for
    several ranges.

## `measure` defaults to `EDGE_LENGTH`

- **Why** — the user's call, reversing the "no default" decision in the entry below: requiring
  `measure=` on every call was too verbose for the common case.
- **What**
  - Every public size-taking function's `measure` now defaults to `Measure.EDGE_LENGTH`, in
    `cell_id`, `morton`, `geo`, `batch`, `points` and `polyfill`, scalar and batch alike.
    `size` stays required. Internal `encode_size` keeps `measure` positional and required.
  - Tests: the "requires size and measure" tests become "requires size" plus checks that the
    default equals an explicit `EDGE_LENGTH`. The "refuses a measure that isn't a Measure" tests
    are unchanged.
  - README, SKILL.md and AGENTS.md describe the default. Doc examples drop a redundant
    `measure=...EDGE_LENGTH`.
- **Design decisions** — `resize_cell` keeps `measure=None` (the cell's own), not `EDGE_LENGTH`.
  It already treats `orientation` that way instead of defaulting to `FLAT`, and resizing an
  `EDGE_TO_EDGE` cell shouldn't silently switch lattice.

## `size=` + `measure=` replace `side_length=` / `side_to_side=`

- **Why** — the user preferred `size=X, measure=bh.Measure...` over two mutually exclusive size
  keywords. Keeping `side_length` (journal, "Side-to-side cell sizing") was justified as
  non-breaking, but the keyword-only change broke every caller anyway.
- **What**
  - [measure.py](src/beahiv/measure.py): `SizeMeasure` → `Measure`, members `SIDE_LENGTH` /
    `SIDE_TO_SIDE` → `EDGE_LENGTH` / `EDGE_TO_EDGE` (the user's naming). Still 0 / 1, so the bit
    layout and every existing id are unchanged.
  - Every size-taking public function (`encode`, `encode_morton`, `encode_batch`,
    `lonlat_to_cell`(`_batch`), the deprecated `latlon_to_cell`(`_batch`), `bng_to_cell`(`_batch`),
    `point_to_cell`, `polyfill`, `bbox_fill`) now takes `*, size, measure, orientation=FLAT`, with
    both `size` and `measure` required. `resize_cell` takes `size` plus `measure=None` (meaning the
    cell's own measure), replacing `new_side_length` / `new_side_to_side`.
  - `cell_id.resolve_size(size, measure)` now type-checks `measure` and coerces `size` with
    `index`. The "exactly one" checks are gone, since a missing keyword is Python's own `TypeError`.
  - Tests rewritten with an `ast`-based script (as before), plus hand edits for the
    variable-dispatched calls. The "exactly one size" tests became "requires size and measure"
    and "refuses a measure that isn't a Measure". Added a test for `resize_cell`'s default measure.
  - README ("Size and measure" section, API table, DuckDB `bh_polyfill` now
    `measure=bh.Measure[name]`, re-verified against DuckDB 1.5.5 in safer-streets-tooling's env),
    SKILL.md and AGENTS.md updated to match.
  - Docs only (the user's request): bit 52, the 53rd bit, is now named in the
    [cell_id.py](src/beahiv/cell_id.py) and README bit-layout tables as reserved for future use,
    likely a Morton flag. Bits 53–63 are listed separately as permanently zero.
  - `encode_morton`/`decode_morton` removed from the public API (the user's call): no longer
    exported from `beahiv` or in `__all__`, README API table or SKILL.md. `morton.py` and its
    tests stay, as internal code. README gains a "Future enhancements" section describing Morton
    ids as waiting on bit 52. SKILL.md's troubleshooting line claimed `decode` raises on a Morton
    id; it doesn't (it decodes to a wrong cell), so that claim is gone with the rest.
- **Design decisions**
  - **`measure` has no default** (except in `resize_cell`): a default would make `size=200` the
    implicit-measure call that the keyword-only change was meant to rule out.
  - **Only real `Measure` members are accepted** rather than `Measure(x)`: both enums are 0/1
    IntEnums, so conversion would let `1` or `Orientation.FLAT` select a lattice silently.
  - **The version stays 0.1.0**: it hasn't been tagged or released yet, so this is part of the
    same breaking release.
- **Follow-ups**
  - safer-streets-tooling and the notebook now need `size=`/`measure=` rather than just keyword
    sizes.
  - Morton: set bit 52 in `encode_morton`, have `validate_cell_id`/`decode_batch` refuse (or route)
    flagged ids, then re-export.

## 52-bit cell ids, exact as float64 (issue #9)

- **Why** — An `int64` id that goes through a float64 (pandas adding a `NaN` to an int column, a
  JS `JSON.parse`, a merge or reindex) came back rounded but still well-formed. It decoded to a
  valid cell, up to 185 km away for a 1 km FLAT grid, with no error. Under the 64-bit layout this
  couldn't be detected, because every q/r bit pattern is valid. #15 only caught floats that reached
  beahiv, not ones that had already been turned back into ints.
- **What**
  - [cell_id.py](src/beahiv/cell_id.py): new layout, every id < 2**52 — reserved 12 (bits 52–63),
    measure 1, orientation 1, size 12, q 19, r 19. `FLOAT_EXACT_BITS = 53` is asserted against.
    The size is a binary float in 12 bits: a 3-bit exponent and a 9-bit mantissa, with
    subnormals, so every metre up to 1,023 is exact, with 10 significant bits above that, up to
    65,472 m (`pack_size`/`unpack_size`). `SIDE_LENGTH_MIN = 3` is a geometric side, so
    `SIZE_MIN = (3, 6)` per measure.
    `Q_OFFSET`/`R_OFFSET` are 260,000/160,000, not centred on zero.
  - [morton.py](src/beahiv/morton.py): uses `pack_size`; interleaves 19/19 bits.
  - [batch.py](src/beahiv/batch.py): `encode_batch` packs the size once. `decode_batch` mirrors
    `unpack_size`/`SIZE_MIN` vectorised. Float id input is now *accepted*: integral floats below
    2**53 are exact ids, NaN is missing, and any other float is an invalid row. This replaces #15's
    `TypeError`.
  - [hierarchy.py](src/beahiv/hierarchy.py): docs only. 2x/0.5x of a size is always a size.
  - Tests: `test_cell_id.py` rewritten for the layout (exhaustive size packing, 2x/0.5x closure,
    nearest-size error, size fields below the minimum, float exactness, old-layout ids rejected, the National Grid box at
    the minimum size). New `tests/_sizes.py` draws representable sizes for the random-cell tests.
    Hierarchy fixtures moved from `[2, 4, ...]` to `[12, 24, ...]`.
  - README "Side length" and "Cell identifiers" rewritten, batch float paragraph; SKILL size rule,
    float note, error list, old-ids item; AGENTS bit-budget item and batch-tolerance rule.
- **Design decisions**
  - **Make floats harmless rather than detect them.** The alternative was a check bit: bit 0
    always 1, since every float64 ≥ 2**53 is even. That only turns silent corruption into a loud
    error. Staying below 2**53 means a pandas or JSON round trip just works, and needs no API.
    Strings (hex/base64) were rejected too: the user didn't want to complicate the public API, and
    `int64` keeps the storage, join and Parquet benefits.
  - **52 bits, not 53**, keeping bit 52 spare. With every bit below 2**53 spent, the next flag
    (and #10 just needed one) would have to cost float safety or q/r bits. The cost is a 3 m
    minimum instead of 2 m.
  - **Binary-float size (3/9), after a decimal one.** The user first proposed 3 significant
    *decimal* digits × 10^0..3 (3 m–999 km in 12 bits), and that was built first. It broke
    `get_parents`/`get_children` for 1,200 sizes, because doubling 501 gives 1,002. The user
    ruled that parents/children must work, so the exponent is binary: doubling only increments it.
    Among the 12-bit splits, 3/9 keeps every metre to 1,023 exact. 4/8 and 5/7 waste range on
    sizes thousands of km wide and lose exactness above 511 m and 255 m. The costs: a 65,472 m
    maximum (500 km is gone), and round decimal sizes above about 10 km, such as 14.5 km and
    25 km, aren't exact. Their nearest valid sizes are within 0.2%, and `pack_size`'s error names
    them rather than rounding silently. 13 bits (3/10, 4 m minimum) and 14 bits (3/11, 5 m minimum)
    were also offered.
  - **Sizes below the minimum are rejected outright**, not left to fail q/r's range check only
    away from the origin.
  - **No margin around the National Grid box.** I first fitted the offsets to the box plus 50 km,
    unprompted; the user questioned it. It never constrained anything: even at 3 m the offsets
    leave over 300 km of room beyond every edge, so the test and docs now promise just the box.
  - Bundled into #10's 0.1.0, which already requires regenerating every id (origin move), so
    users migrate once.
- **Follow-ups**
  - Old ids: every old FLAT id (safer-streets-tooling's `beahiv202` grid is FLAT 202 m), every
    old side-to-side id, and every old POINTY id with a side ≥ 512 m is rejected ("reserved
    bits"). Old POINTY side-length ids under 512 m still decode, to the wrong cell. Measured:
    100% of those decode. Spending bit 52 as a "new layout" marker would close most of that gap
    (leaving old POINTY 512–1023 m), at the cost of the spare bit. The user chose to keep the bit free, so regenerating stored
    ids is the migration, not detection.
  - The R port still has the old layout.
  - safer-streets-tooling: its 202 m grid is representable, but any stored ids must be regenerated.

## Batch functions tolerate missing/invalid cell ids

- **Why** — `cell_polygons` on a nullable id column (pandas `Int64` with `<NA>`, via DuckDB)
  raised "reserved bits set". The null wasn't the only problem: `np.asarray` turned the whole
  column into float64, which rounded the valid FLAT ids too, so the error came from a corrupted
  *valid* id. The request was that every batch function tolerate missing/invalid ids.
- **What**
  - [src/beahiv/batch.py](src/beahiv/batch.py): `_as_cell_id_array` coerces ids to int64 with
    nulls as `INVALID_CELL_ID` (`fillna`/`fill_null` before numpy, an object-array path for
    `None`/`NA`/oversized ints, a list path, and float input rejected with `TypeError`).
    `decode_batch` now zeroes rejected rows instead of raising. `_cell_centres` backs
    `cell_centre_batch` (NaN for bad rows, single-grid check over valid rows only) and
    `cell_polygons`. `cell_to_lonlat_batch` masks too, since pyproj turns NaN into `inf`.
    `CellIdsLike` type alias, because `ArrayLike` rejects `list[int | None]`.
  - [src/beahiv/geometry.py](src/beahiv/geometry.py): `cell_polygons`/`centroids` return
    `list[Polygon | None]`/`list[Point | None]`, built with `shapely.polygons`/`shapely.points`.
  - [src/beahiv/hierarchy.py](src/beahiv/hierarchy.py): array `get_parents`/`get_children` skip bad ids.
  - Tests in `test_batch.py`, `test_geometry.py`, `test_hierarchy.py`, `test_arrow.py`. The old
    "batch raises what scalar raises" tests now assert the same ids are *zeroed*.
  - README, SKILL.md, and AGENTS.md (a new batch-tolerance rule; reviewer item 4 reworded).
- **Design decisions**
  - `None`, not an empty `Polygon`, for a bad row. geopandas reads `None` as missing (`isna()`,
    a null in Parquet), and `shapely.to_wkb(None)` is a null, so a DuckDB UDF maps `NULL` in to
    `NULL` out. An empty polygon is a real geometry: `dropna()` keeps it and it writes as
    `POLYGON EMPTY`. The cost is the `| None` in the return type, which typed callers must narrow.
  - The tolerance covers every id scalar `decode` rejects, not only nulls and the sentinel. The
    output row is missing either way. A reserved-bit id is still refused, never decoded, so
    those bits stay free for a future meaning.
  - `decode_batch` keeps its 4-tuple and marks bad rows with all zeros, the same fields that
    `INVALID_CELL_ID` itself decodes to, rather than adding a mask return that would break callers.
  - Float ids raise, which is the opposite of tolerating them. A float64 id above 2**53 has
    already lost bits and would decode to a valid but wrong cell, silently. All-NaN/0 float input
    is allowed, because it holds no id to have damaged.
  - Scalar functions still raise. Mixed grids in one batch still raise, because that is an error
    in the call rather than a gap in the data. The encode-direction guards (`lonlat_to_cell_batch`
    area of use, `encode_batch` q/r range) are unchanged: NaN input was already tolerated, and the
    area-of-use error is what catches swapped lon/lat.
- **Follow-ups** — The pandas path is tested with a duck-typed stand-in (`_NullableColumn`),
  because pandas isn't a dev dependency. The real pandas/DuckDB path was checked by hand with
  `uv run --with pandas --with duckdb`. Polars Series take the `fill_null` path and are untested.

## Rebase `ho-compat` (side-to-side, keyword-only sizes, origin) onto the lon/lat + skill release

- **Why** — `main` gained PR #13 (WGS84 always `(lon, lat)`, `point_to_cell` WGS84 support,
  `@deprecated` lat-first wrappers, the agent skill) while this branch was open.
- **What**
  - Keyword-only `side_length`/`side_to_side`/`orientation` applied to the new `lonlat_to_cell`,
    `lonlat_to_cell_batch` and the deprecated `latlon_to_cell`/`latlon_to_cell_batch` wrappers.
    The wrappers just forward to the `lonlat_*` versions.
  - `point_to_cell`: size, orientation and `lonlat` are all keyword-only. WGS84 points go through
    `lonlat_to_cell[_batch]` with the resolved size arguments.
  - Tests from both sides merged and moved to `lonlat_*` with keyword sizes. The new side-to-side
    tests use the lon-first API.
  - [skill/SKILL.md](src/beahiv/skill/SKILL.md) rewritten for keyword-only sizes, `side_to_side`,
    `SizeMeasure`, the new `CellIndex` fields, the origin move and the new error messages. The
    sync test required `SizeMeasure` to be mentioned.
  - README quickstart outputs recomputed. They were stale even on this branch: with the moved
    origin, Trafalgar Square decodes to `q=706`, not 707. The API table shows keyword-only
    signatures.
- **Design decisions** — Version is 0.1.0, not the branch's 2.0.0: `main` had since renumbered
  to 0.0.x ("(de)bump version"), and under 0.x a breaking change bumps the minor version. It was
  1.0.0 for a while during review; the user set it back to 0.1.0. The pre-renumbering 1.0.1 was
  never tagged or published, so 0.1.0 sorts after every real release (`v0.0.0`–`v0.0.2`).
- **Follow-ups** — As before: safer-streets-tooling and the notebook need keyword sizes and
  `lonlat_to_cell`.

## Size and orientation arguments are keyword-only

- **Why** — with two measures, a bare `bng_to_cell(x, y, 350)` hides which one 350 is. The user
  asked for `f(x, y, *, side_length=None, side_to_side=None, orientation=FLAT)` everywhere.
- **What**
  - Keyword-only size/orientation (and `predicate`) on `encode`, `encode_morton`, `encode_batch`,
    `latlon_to_cell`(`_batch`), `bng_to_cell`(`_batch`), `point_to_cell`, `polyfill`,
    `bbox_fill`, `resize_cell` (`new_side_length`/`new_side_to_side`). Internal `encode_size`
    stays positional — it takes an already-resolved measure, so nothing is implicit.
  - Every call site in `src/`, `tests/` and README code blocks rewritten to keywords with an
    `ast`-based script (not regex), plus the two variable-dispatched calls in `test_arrow.py` /
    `test_geo.py` it couldn't see. New tests that a positional size raises `TypeError`.
  - README DuckDB section: `bh_polyfill` takes the measure as a string equal to the Python keyword
    and forwards `**{measure: size}`; closed-over UDFs name their keyword. Verified against real
    DuckDB (spatial) in safer-streets-tooling's env, including a misspelt measure failing loudly.
- **Design decisions**
  - Included the `encode*` family, not just the geographic entry points: same ambiguity.
  - DuckDB: one UDF with a measure-string argument over one UDF per measure — SQL stays explicit
    and a bad measure is a Python `TypeError`, not a silent side length.
- **Follow-ups**
  - Breaking for every positional caller -- hence a breaking version bump (0.1.0 after the rebase onto main).
  - safer-streets-tooling and the exploratory notebook still call positionally.

## Side-to-side cell sizing, and a named grid origin (`ho-compat` branch)

- **Why** — two requests: (1) let a cell's size be the distance between two parallel sides rather
  than only the side length, recorded in the index itself; (2) the grid origin was an implicit
  `(0, 0)` baked into the conversion formulas — name it in one place, since it may need to change.
- **What**
  - New [measure.py](src/beahiv/measure.py): `SizeMeasure` (`SIDE_LENGTH=0`, `SIDE_TO_SIDE=1`),
    exported from `beahiv`.
  - [cell_id.py](src/beahiv/cell_id.py): bit 61 becomes the measure bit (`MEASURE_BITS/SHIFT/MASK`),
    `RESERVED_BITS` 3 → 2. `resolve_size(side_length, side_to_side)` enforces exactly one;
    `encode_size(q, r, size, measure, orientation)` (size and its measure kept adjacent) is the resolved form internal callers use.
    `CellIndex` fields are now `(q, r, size, measure, orientation)` -- measure next to the size it
    qualifies, matching `encode_size`, and required (no default: a cell's measure is never implied)
    -- with a `side_length` *property* giving the geometric side.
  - Every size-taking public function gains keyword-only `side_to_side=` (`resize_cell`:
    `new_side_to_side=`) and `side_length` becomes optional: `encode`, `encode_morton`,
    `latlon_to_cell`, `bng_to_cell`, `point_to_cell`, `polyfill`, `bbox_fill`, `resize_cell`,
    and in `batch.py` `encode_batch`, `latlon_to_cell_batch`, `bng_to_cell_batch`.
  - [coords.py](src/beahiv/coords.py): `ORIGIN_X`/`ORIGIN_Y` (both `0.0`), applied in
    `axial_to_cartesian`/`cartesian_to_axial` and imported by their batch mirrors; plus
    `side_length_of(size, measure)`.
  - `hierarchy.py`/`neighbours.py` carry `idx.measure` through; `distance` and
    `cell_centre_batch` (so `cell_polygons`/`centroids`) reject mixed measures.
  - `decode_batch` now returns 5 arrays: `(q, r, size, measure, orientation)`, matching `CellIndex`.
  - Tests: new [tests/test_coords.py](tests/test_coords.py) (origin + inverse, scalar and batch);
    side-to-side round trip / bit / geometry (edge-midpoint distance and area measured from
    outside) / batch-parity / exactly-one-size tests across modules; hierarchy's random cells now
    draw both measures so every existing hierarchy property covers side-to-side too.
  - README (quickstart, new "Side length or side-to-side" section, origin in the axial formulas,
    bit layout, API table) and AGENTS.md (module table, two new Developer Rules, bit-budget list).
- **Design decisions**
  - **Keep `side_length`, add `side_to_side` beside it** (the user's call), rather than renaming
    to a neutral `size`: non-breaking for every existing positional/keyword call, which fits the
    1.1.0 bump. `side_to_side` is keyword-only so it can't be confused positionally.
  - **Measure 0 = side length**, so every id minted before this decodes bit-for-bit unchanged, and
    the reserved bits still sit at the top (ids now < 2**62, still signed-int64 safe).
  - **`CellIndex.side_length` became a geometric property rather than the stored field.** Every
    geometry call site (`cell_polygon`, `_cell_centre`, the hierarchy tests' centroid checks) then
    needed no change and is right for both measures, and downstream reads (`idx.side_length ==
    200` in safer-streets-tooling) still hold for side-length cells. Cost: `CellIndex` construction
    changes shape (new required `measure` in 4th position); nothing downstream constructs one.
  - **Same `SIDE_LENGTH_MAX` cap on either measure**, applied to the stored size. The constants
    kept their `SIDE_LENGTH_*` names (renaming them would churn tests and the reviewer checklist
    for no behavioural gain); a comment says they now mean "size".
  - **The origin is a code constant, not an id field** — there are only two free bits and an
    origin needs far more; ids are simply only comparable between builds agreeing on it (stated in
    the constant's comment, README and AGENTS.md). Hierarchy relations stay exact under any origin
    because all grids share it. Mutation-checked: with the origin moved to (1000, 2000) the whole
    suite still passes, i.e. nothing bypasses the four conversion functions.
  - Size errors are `TypeError` (a missing/conflicting argument, as Python itself would raise);
    range errors stay `ValueError`, their messages now saying "size" not "side_length".
- **Follow-ups**
  - `decode_batch`'s 4 → 5-tuple return is a (minor, non-exported) break for anyone unpacking it.
  - The untracked R port (`R/cell_id.R`) still has the old 3-reserved-bit layout: it will reject
    side-to-side ids as "reserved bits set" until it gains the measure bit.
  - The origin has since been set to `(875/sqrt(3), 700/3)` (~(505.2, 233.3)), so every id is
    re-mapped relative to 1.x -- 1.x ids must not be mixed with 2.0 ones. `test_cell_id`'s
    full-GB-extent test should be re-read against the new origin's q/r headroom.

## Agent skill (`skill/SKILL.md`) and `beahiv-skill install|remove`

- **Why** — Agents working in downstream projects (safer-streets-core, -tooling, notebooks) kept
  meeting the same pitfalls: axis order, CRS, mixing grids, `INVALID_CELL_ID`. AGENTS.md covers
  developing beahiv, not using it.
- **What**
  - [src/beahiv/skill/SKILL.md](src/beahiv/skill/SKILL.md): a Claude Code skill with frontmatter, the rules
    that matter, recipes (DataFrame/GeoDataFrame → cells, aggregate to hexes, polyfill with zero
    fill, neighbours, resizing, centres, DuckDB) and a guide to error messages.
  - [src/beahiv/skill_cli.py](src/beahiv/skill_cli.py): `beahiv-skill install|remove ROOT` console
    script (`[project.scripts]`), also runnable as `python -m beahiv.skill_cli`. `ROOT` is an
    agent config directory (`.claude`, `.agents`, `~/.claude`), and the skill lives in
    `ROOT/skills/beahiv/`. `install` leaves already-current files alone. `remove` deletes only the
    shipped files, then the directory if that empties it. For both, a locally edited file aborts
    the whole command, having changed nothing, unless `--force` is passed.
  - [tests/test_skill_cli.py](tests/test_skill_cli.py): install, no-op, refuse and force; remove,
    including leaving foreign files; argument validation; frontmatter; and a sync check that every
    non-deprecated public callable in `__all__` is mentioned in the skill.
  - README "Agent skill" section; AGENTS.md module table, layout, a rule, and the reviewer docs
    item. The pyproject comment still naming `latlon_to_cell` is fixed.
- **Design decisions**
  - Shipped inside the package and installed by a console script, not a repo-level script, so
    the skill always matches the installed library version and works from any downstream
    project without cloning beahiv.
  - `ROOT` is required and positional (`beahiv-skill install .claude`) rather than defaulting to
    `.claude`, so the target agent is always explicit and `.agents` and similar work the same way.
    The module is `skill_cli.py` because `beahiv/skill.py` would clash with the `skill/` data
    directory.
  - Both commands refuse to touch a differing file without `--force`, because it may hold local
    edits. They check before changing anything, so a refused command never leaves a half-updated
    skill.
  - `.gitattributes` pins `src/beahiv/skill/**` to LF. Windows CI checked it out as CRLF, which
    broke the frontmatter test and would have shipped CRLF in a Windows-built wheel.
    `test_skill_is_lf_only` guards this.
  - The recipes use geopandas/pandas, which beahiv doesn't depend on. They are documentation for
    callers, not code run here, so the no-geopandas rule for `src/`/`tests/` is untouched.
- **Follow-ups** — The pandas/geopandas recipes aren't executed by any test, because neither is
  installed here. Only the beahiv calls in them were checked by hand.

## WGS84 is always (lon, lat): `lonlat_to_cell`, `cell_to_lonlat_batch`, `lonlat=`

- **Why** — Axis order was inconsistent: `centroid`/`point_to_cell` used `Point(lon, lat)`, but
  `latlon_to_cell(lat, lon)`, `latlon_to_cell_batch(lats, lons)` and `cell_to_latlon_batch` (→
  `(lat, lon)`) put lat first. The package now uses x-then-y throughout.
- **What**
  - [src/beahiv/geo.py](src/beahiv/geo.py): `lonlat_to_cell(lon, lat, ...)` (same overloads/dispatch).
    `latlon_to_cell` is now a `@warnings.deprecated` wrapper. `_check_in_area_of_use` and `_cell_centre`'s flag
    are lon-first too.
  - [src/beahiv/batch.py](src/beahiv/batch.py): `lonlat_to_cell_batch(lons, lats)`,
    `cell_to_lonlat_batch` → `(lon, lat)`. The old names are kept as deprecated wrappers in their
    old order.
  - [src/beahiv/geometry.py](src/beahiv/geometry.py): `centroid`/`centroids` take `lonlat=`. The
    `latlon=` keyword is removed outright, with no alias.
  - [src/beahiv/points.py](src/beahiv/points.py): the flag is `lonlat=`, with no alias, because it
    was never released as `latlon`.
  - `lonlat_to_cell` exported alongside `latlon_to_cell`. Tests moved to the new names, plus a
    deprecation test per wrapper. README gains an "Axis order" section, and AGENTS.md a rule for it.
- **Design decisions**
  - Renamed rather than reordered under the old names, so the name states the order. Kept
    deprecated wrappers so existing callers get a warning rather than a break.
  - Deprecation uses `warnings.deprecated` (PEP 702, Python 3.13+) rather than `warnings.warn`, as
    requested in PR #13 review. It warns at runtime, and `ty` flags callers. Decorating the
    implementation is enough for an overloaded function: `ty` flags every overload. `ty` treats
    the warning as a failure, so the deprecation tests and the `__init__` re-export carry
    `ty: ignore[deprecated]`, and the tests call the deprecated functions through their module so
    the import line isn't flagged.
  - At first `centroid`/`centroids` accepted both `lonlat=` and a deprecated `latlon=` keyword.
    Review (PR #13) found two flags for one 27700/4326 choice confusing, so `latlon=` is removed.
    Keyword callers get a `TypeError`, which can't be mistaken for a wrong answer.
  - `lonlat` is keyword-only on `centroid`, `centroids` and `point_to_cell`. A bare `True` in a
    call doesn't say which CRS it means. No caller in this repo or the sibling repos passed it
    positionally.
  - A stale lat-first call to a *new* name can't silently mis-encode. GB's lat (49.75–61.01) and
    lon (−9.01–2.01) ranges don't overlap, so the swap fails the area-of-use check.
- **Follow-ups**
  - Remove `latlon_to_cell`, `latlon_to_cell_batch` and `cell_to_latlon_batch` together in a later
    release.
  - `safer-streets-tooling`'s `beahiv_grid.py` docstring still names `latlon_to_cell`.

## `point_to_cell` accepts WGS84 lon/lat

- **Why** — `point_to_cell` only accepted EPSG:27700, and raised on a container declaring EPSG:4326,
  even though a geopandas container's CRS says exactly how to read its points and WGS84 is the
  common case. This reverses the AGENTS.md rule that `points.py` only validates and never reprojects.
- **What**
  - [src/beahiv/points.py](src/beahiv/points.py): new `lonlat: bool | None = None` parameter.
    `_check_crs` is replaced by `_resolve_lonlat`. A declared EPSG:27700 is read as BNG, a declared
    EPSG:4326 as `Point(lon, lat)`, any other declared CRS raises, and so does a `lonlat` that
    contradicts the declared CRS. Geometry with no CRS follows the flag and defaults to BNG.
    WGS84 points go to `lonlat_to_cell`/`lonlat_to_cell_batch`. The stale "only two modules may
    import shapely" line in the module docstring is gone.
  - [tests/test_points.py](tests/test_points.py): WGS84 tests, including a round trip through
    `centroid(lonlat=True)` and the swapped-axis rejection. A `_Container` stand-in (no geopandas)
    tests the CRS-dispatch branches, which were previously untested.
  - README "Shapely and geopandas" section, API table row, and AGENTS.md updated.
- **Design decisions**
  - Projection is delegated to `geo`/`batch`, so `pyproj` is still imported only there. WGS84 input
    also inherits the area-of-use guard, which catches `Point(lat, lon)` written the wrong way round.
  - `lonlat` is named to match `centroid(lonlat=True)`, and `Point(lon, lat)` is the order that
    returns, so the two round-trip. (Briefly `latlon`, before the axis-order entry above renamed it.)
  - `None` as the default lets the declared CRS decide. An explicit value acts as an assertion,
    and contradicting the CRS raises rather than one silently winning.
- **Follow-ups** — Other CRSs (e.g. EPSG:3857, or OGC:CRS84, whose `to_epsg()` is `None`) still raise.
  Supporting them would need a general transformer in `geo`/`batch`.

## Array `get_parents`/`get_children` return the deduplicated union; `get_parent`/`get_child` scalar-only

- **Why** — Array input used to return a same-shape object array holding one tuple per id.
  Neighbouring cells share most of their parents and children, so callers had to flatten the
  tuples and drop the duplicates themselves before they had a usable covering.
- **What**
  - [src/beahiv/hierarchy.py](src/beahiv/hierarchy.py): the array branch of `get_parents`/`get_children`
    now returns one flat, sorted `int64` array of every overlapping cell, each once, whatever the
    input shape.
  - `get_parent`/`get_child` are now scalar-only: the same-centroid lookups answer a question
    about one cell, and `get_parent`'s array form was mostly `None` anyway, since most cells have
    no same-centroid parent. An array passed to either now raises TypeError from `decode`.
  - Tests and README updated to match.
- **Design decisions** — `int64`, not object: ids sit below 2**61 (see `cell_id`), and `batch.py`
  already returns them as `int64`. The input shape is dropped because a union has no per-input
  shape to keep. Sorted order comes free from `np.unique`.
- **Follow-ups** — None.

## Drop the Shapely import allowlist, keep the spatial-predicate rule

- **Why** — AGENTS.md rule 6 named `polyfill.py`, `points.py` and `geometry.py` as the only modules
  allowed to *import* Shapely. That allowlist was never the actual design goal. The goal (README
  "Why not H3?") is that indexing, hierarchy and neighbour lookups stay pure `(q, r)` arithmetic
  and run no point-in-polygon query — the import ban was a proxy for it, and a leaky one, because
  importing Shapely to *construct* a `Polygon` has nothing to do with *querying* one. The proxy
  had already been widened twice for exactly that reason (`points.py` when `point_to_cell` landed,
  `geometry.py` when `cell_polygon` started returning a real `Polygon` — that entry says outright
  that the import half "was incidental"), and each widening was preceded by a round of contorting
  code to satisfy a rule nobody meant. The previous entry is the third instance: `centroid` had to
  return Shapely, `geo.py` was not on the list, so the numeric core was split out as
  `geo._cell_centre` to keep the import out of `geo.py`. Removed rather than widened again.
- **What**
  - `AGENTS.md` rule 6 rewritten: the prohibition is now on spatial predicates
    (`.contains()`/`.intersects()` outside `polyfill.py`), explicitly *not* on imports, with a note
    on why the allowlist existed so it doesn't get reintroduced as a "tightening". The geopandas
    ban is unchanged — nothing may import geopandas anywhere, tests included.
  - `AGENTS.md` CRS bullet: the `geo._cell_centre` split is now attributed to the pyproj rule
    alone, which is the only constraint still holding it in place.
  - [src/beahiv/geo.py](src/beahiv/geo.py): `_cell_centre`'s docstring corrected to match.
- **Design decisions**
  - **No code moved.** The rule change makes `geo.centroid` *possible*, not obviously better:
    `centroid`/`centroids` sit next to `cell_polygon`/`cell_polygons` in `geometry.py`, which is
    where "the geometry of a cell" belongs, and consolidating them into `geo.py` would split that
    pair to save one private helper. `_cell_centre` stays until the CRS rule is the one being
    revisited — noted in both AGENTS.md and the docstring so the option isn't lost.
  - **The geopandas ban was left alone.** It rests on a different argument (geopandas is not a
    dependency at all, and `points.py` duck-types rather than importing it), so relaxing the
    Shapely rule says nothing about it.
- **Follow-ups**
  - The CRS/pyproj rule is now the only thing keeping `_cell_centre` private and separate. If
    that's revisited, `centroid` collapses into `geo.py` and the helper goes.

## `centroid` returns a Shapely `Point`; batch encoders return signed `int64`

- **Why** — two public return types were inconsistent with the rest of the library. The batch
  encoders returned `uint64`, which is the one 64-bit integer type consumers *can't* use: numpy
  promotes it to `float64` against any signed integer, so comparing a batch id against a scalar
  one silently lost precision at these magnitudes, and pandas/Arrow/BIGINT all want the signed
  type. `cell_id.py`'s module docstring had promised exactly this since the layout was designed
  ("the reserved bits ... put every cell id below 2**61 -- comfortably inside a *signed* 64-bit
  integer, so consumers can store ids in a plain int64/BIGINT column") — the batch path just
  never honoured it. Separately, `centroid` returned a coordinate *tuple* while `cell_polygon`
  returned a real geometry object, so the two halves of "what is this cell, geometrically" came
  back in different kinds.
- **What**
  - [src/beahiv/batch.py](src/beahiv/batch.py): `encode_batch` builds and returns `int64`,
    `decode_batch` reads `int64`, and both `*_to_cell_batch` allocate their `INVALID_CELL_ID` fill
    as `int64`. The `np.uint64(...)` wrappers around every shift/mask constant are gone (plain
    Python ints work against an `int64` array), as is the now-unused `UINT64_MASK` import.
  - `geo.centroid` → `geo._cell_centre`: private, scalar-only, tuple-returning, and now **x/y
    ordered in both CRSs** (so `(lon, lat)` for WGS84, dropping the swap the old code did).
  - [src/beahiv/geometry.py](src/beahiv/geometry.py): new public `centroid(cell_id, latlon=False)
    -> Point` and `centroids(cell_ids, latlon=False) -> list[Point]`, exported from
    `beahiv/__init__.py` (`centroids` is new to `__all__`).
  - Tests: `test_batch_encoders_return_signed_int64` and `test_decode_batch_still_accepts_uint64_ids`;
    `test_centroid_points_are_x_y_ordered_so_lon_comes_first`, `test_centroids_matches_scalar_centroid`,
    `test_centroid_rejects_array_input_by_name`. Existing `centroid` call sites updated across
    `test_geo.py`, `test_batch.py`, `test_geometry.py`, `test_polyfill.py`.
  - `README.md` (quickstart output re-captured, bulk-operations section, API table) and `AGENTS.md`
    (module table, repo layout, dispatch-typing rule, Shapely and pyproj boundary rules).
- **Design decisions**
  - **`Point(lon, lat)` for `latlon=True`, deliberately the opposite of the old `(lat, lon)`
    tuple.** A `Point` carries no CRS and no named axes, so axis order is the *only* thing telling
    a consumer which value is which — and every downstream convention (shapely, geopandas,
    GeoJSON) reads x as longitude. Keeping `(lat, lon)` would have produced a Point that is
    silently backwards in any `GeoSeries(..., crs=4326)`. This is a real break for existing
    `centroid(id, latlon=True)` callers and is called out in the docstring and the README.
  - **A scalar/plural name pair, not overloaded dispatch.** `centroid`/`centroids` mirrors
    `cell_polygon`/`cell_polygons`. A `Point` and a `list[Point]` aren't one overloaded return the
    way a scalar and an array are, and AGENTS.md's `@overload` + `ArrayLike` rule exists to keep
    return types unambiguous — which a `Point | list[Point]` union would defeat. Nothing is lost
    for bulk callers: `batch.cell_centre_batch`/`cell_to_latlon_batch` are already public and are
    the direct route to coordinate columns, and are what `centroids` wraps.
  - **`centroid` rejects array input by name** rather than failing inside shapely, since
    `centroid(array)` was valid until this change. The guard is a rank check
    (`getattr(cell_id, "ndim", 0) != 0`), *not* `isinstance(cell_id, SupportsIndex)`: `ndarray`
    defines `__index__` and so satisfies that protocol, but only honours it at size 1 — the
    protocol check let one-element arrays straight through.
  - **The numeric core stayed in `geo.py` as `_cell_centre`.** `centroid` returns Shapely so it
    has to live in `geometry.py`, but AGENTS.md restricts `pyproj` to `geo.py`/`batch.py`. Having
    `geometry.py` delegate the projection satisfies both rules and avoids a third copy of the
    WGS84 `Transformer`. `geo.py` does not import `geometry.py`, so there's no cycle.
  - **`decode_batch` needed no sign check of its own.** A negative `int64` has bit 63 set, which
    is a reserved bit, and the arithmetic right-shift preserves it — so the existing reserved-bits
    rejection already catches it. `encode_batch` did need an explicit `q_enc < 0` check: the old
    code relied on an out-of-range coordinate *wrapping* under `uint64` to something `> Q_MASK`.
  - **Signing the ids gives up nothing.** The reserved bits sit at the most significant end by
    design, so no id reaches bit 63, and ids stored as `uint64` before this change still decode
    unchanged (there's a test).
  - **`decode_batch` catches numpy's `OverflowError` and re-raises `ValueError`.** Caught in
    review: an id at or above `2**63` doesn't fit the `int64` the batch path now converts to, and
    for *list* input numpy raises `OverflowError: Python int too large to convert to C long`
    during `asarray` — before any bit check runs. The scalar path rejects the same id with a
    `ValueError`, and rejection parity is a standing rule, so the conversion is wrapped. An
    already-`uint64` array needs no special case: it wraps to a negative, and bit 63 is a reserved
    bit, so the existing check catches it. The parity test only covered the `uint64`-array form,
    which is why it stayed green — it now covers the plain-list form too.
  - **`centroids` rejects scalar input by name**, mirroring `centroid`'s array guard. Also caught
    in review. This is the likelier of the two mistakes for anyone migrating off `centroid(array)`,
    and the one a type checker cannot help with: a scalar is a valid `ArrayLike`, so `ty` sees
    nothing wrong (the test notes the asymmetry — the array-into-`centroid` case needs a
    `ty: ignore`, this one must not have one). Without the guard it died on `'float' object is not
    iterable`.
- **Follow-ups**
  - `batch.cell_centre_batch` and `cell_to_latlon_batch` still return `(x, y)` / `(lat, lon)`
    tuple-of-arrays. `cell_to_latlon_batch` is now the one place left returning lat-first, which
    `centroids` has to swap; worth considering aligning it on x/y order, but that's a separate
    public break.
  - `cell_polygons` has the same scalar-input wart `centroids` just had — `cell_polygons(cell_id)`
    fails with `IndexError: too many indices for array`. Pre-existing, so left alone rather than
    quietly changing an existing function's error type in a PR about something else, but the pair
    now behave differently and it's a one-line fix.
  - "Better support for wkb to make UDFs easier/faster" was on the same scratch list as the two
    fixes above. Not addressed in the library, but the README's DuckDB section was corrected and
    its UDFs vectorised (below), which is most of what that asked for in practice.
  - README's DuckDB section, checked by running it against a real DuckDB + spatial + geopandas:
    - `UBIGINT` → `BIGINT` in the Arrow UDF example — stale as of this change, and contradicting
      the same README's own "fits a signed 64-bit integer" paragraph 130 lines earlier. DuckDB
      casts it rather than erroring, so nothing broke; it was just wrong. Three further `uint64`
      mentions elsewhere in the README fixed for the same reason.
    - `bh_cell_polygon` switched to `type="arrow"` over `cell_polygons`: ~2x on a 15k-cell polyfill
      (3.01s → 1.55s, alternated and warmed), with the single-grid-per-call caveat documented.
      `bh_polyfill` stays per-row — it takes one boundary polygon and returns a list, so there is
      nothing to vectorise.
    - Documented the `type="arrow"` trap: *every* declared parameter arrives as a `ChunkedArray`,
      including a constant like `side_length`, which then fails `encode_batch`'s range check with
      `TypeError: '<=' not supported between instances of 'int' and 'ChunkedArray'`. Scalar
      arguments must be closed over, not declared. `bh_point_to_cell` had no parameter list at all
      and was silently per-row; it now declares `[DOUBLE, DOUBLE]` and binds the grid.
    - Dropped a dead `f` prefix on the parameterised query string — it had no placeholders and the
      query correctly uses `?` binding, so the prefix did nothing except invite the next reader to
      interpolate a value into SQL.
    - Recorded that `ST_GeomFromWKB` can't be skipped by declaring a UDF's return type as
      `GEOMETRY`: DuckDB raises `Conversion Error: Unimplemented type for cast (BLOB -> GEOMETRY)`.
  - Unrelated README correctness fix found while in there: the cell-id section claimed reserved
    bits "are masked off on decode rather than validated". They are the opposite — `decode` raises
    on them, which is what keeps them free to be assigned a meaning later. Pre-existing error.

## Cell id arrays are `int64`, never `uint64`

- **Why** — no function should return cell ids as `np.uint64`, under any circumstances. `uint64`
  combined with a Python int or an `int64` array promotes to `float64` in numpy, silently losing
  the low bits of an id, and has no native counterpart in a signed `BIGINT` column.
- **What**
  - [batch.py](src/beahiv/batch.py): `encode_batch` builds ids in `int64`; the `INVALID_CELL_ID`-
    filled buffers in `latlon_to_cell_batch`/`bng_to_cell_batch` are `int64`, so the empty and
    all-NaN paths (which never reach `encode_batch`) match. This flows through to
    `latlon_to_cell`/`bng_to_cell` (numpy and Arrow → `pa.int64()`) and `point_to_cell`.
    Dropped the now-unneeded `UINT64_MASK` import.
  - Tests: [test_batch.py](tests/test_batch.py) checks the dtype of every array-returning path, and
    both edges of the q/r range in `encode_batch`; [test_arrow.py](tests/test_arrow.py) and
    [test_points.py](tests/test_points.py) now assert `int64`.
  - [README.md](README.md): dtype mentions, DuckDB UDF example return type `UBIGINT` → `BIGINT`,
    and fixed the stale claim that reserved bits are "masked off on decode" (it rejects them).
- **Design decisions**
  - **No masking needed.** The reserved bits keep every id below `2**61`, so the `int64`
    arithmetic can't overflow and the old `& UINT64_MASK` was a no-op.
  - **`encode_batch` now checks the lower bound of q/r explicitly.** Under `uint64`, a negative
    `q + Q_OFFSET` wrapped round to a huge value and the upper-bound check caught it. In `int64` it
    stays negative, so it needs its own check.
  - **`decode_batch` still reads its input as `uint64` internally.** That only affects the input,
    never what it returns. It still accepts `uint64` arrays from older data, and an id with bit 63
    set is rejected by the reserved-bits check instead of raising OverflowError.
- **Follow-ups** — scalar functions were already plain `int`, and the hierarchy array forms are
  object arrays of `int`, so neither needed a change.

## Hierarchy lookups accept array-like cell ids too

- **Why** — the README and the scalar-only implementation implied the parent/child helpers were single-id only, even though the rest of the library already supports lists/arrays transparently. Bulk work on a collection of cell ids is the normal shape for this codebase, and the hierarchy helpers were the odd ones out.
- **What**
  - [src/beahiv/hierarchy.py](src/beahiv/hierarchy.py): added array-like dispatch for `get_parent`, `get_parents`, `get_child`, and `get_children`, returning a same-shape `numpy` object array with `None`/tuple entries for scalar-less cases.
  - [tests/test_hierarchy.py](tests/test_hierarchy.py): added regression coverage for `np.ndarray` and list inputs.
  - [README.md](README.md): documented the array-like behaviour alongside the bulk-operation section and API table.
- **Design decisions**
  - **Keep the scalar semantics unchanged.** The scalar branch still returns plain Python `int`/`None` and tuples exactly as before; only the array-like branch adds batch handling.
  - **Same-shape object arrays, not nested lists.** The tuple-valued functions naturally produce Python tuple objects per position, which keeps the output faithful to the scalar signature without inventing a new batch-only return type.

## The scalar API takes numpy integer ids, not just `int`

- **Why** — `k_ring(np.int64(cell_id), 1)` raised `OverflowError: Python int too large to convert
  to C long`. Every id coming out of the vectorised API is an `np.uint64` (`decode_batch`, a
  pandas column, a DuckDB/Parquet BIGINT), so feeding one back into a scalar call is the obvious
  thing to do and it failed — in `encode`, where `cell_id & UINT64_MASK` can't run against a numpy
  operand because the mask doesn't fit an int64. `get_neighbours`, `get_parent(s)`, `get_child`
  and `get_children` failed the same way; `decode`/`decode_morton` "worked" but returned a
  `CellIndex` whose fields were numpy scalars, which is what carried the problem downstream.
- **What**
  - [cell_id.py](src/beahiv/cell_id.py): `encode` coerces `q`/`r`/`side_length` and
    `validate_cell_id` coerces `cell_id`, all via `operator.index`. Params widened from `int` to
    `SupportsIndex`; return types unchanged (always plain `int`). Module docstring explains why.
  - `validate_cell_id` now returns `(cell_id, side_length)` — coercion happens there, so `decode`
    and `decode_morton` need the coerced id back to read q/r out of.
  - [morton.py](src/beahiv/morton.py): same treatment for `encode_morton`/`decode_morton`.
  - Cell-id params widened to `SupportsIndex` in [neighbours.py](src/beahiv/neighbours.py),
    [hierarchy.py](src/beahiv/hierarchy.py), [geometry.py](src/beahiv/geometry.py),
    [polyfill.py](src/beahiv/polyfill.py) — `ty` rejected `k_ring(np.int64(...), 1)` at the call
    site even once it ran, which is half the bug.
  - [geometry.py](src/beahiv/geometry.py): `cell_polygons` takes `ArrayLike` rather than
    `Sequence[int]`, so the plural isn't narrower than the singular about the same ids.
  - Tests in `test_cell_id.py`, `test_morton.py`, `test_neighbours.py`, `test_hierarchy.py`; all
    four fail on the pre-fix `src/`. README gains a note under "Bulk operations".
- **Design decisions**
  - **`operator.index`, not `int()`.** It's the coercion protocol for things that *are* integers,
    so it accepts numpy scalars while still rejecting a float or a numeric string — `int()` would
    silently accept `100.7` as a side_length. It's also faster (~13ns vs ~18ns per call); `encode`
    goes 406ns → 452ns, still comfortably inside the sub-microsecond scalar target.
  - **Coerce at the two entry points, not everywhere.** `encode` and `validate_cell_id` are the
    only doors into the bit layout, so pinning values there leaves `neighbours`/`hierarchy`/
    `polyfill` doing plain-Python arithmetic with no numpy awareness of their own.
  - **Fixing `& UINT64_MASK` alone wasn't enough**, even though it's the line that raised (and is
    provably a no-op — a validated id is always < 2**61). Dropping it would have made `encode`
    *return* an `np.int64`, and `decode` had a quieter version of the same bug in the other
    direction: under `np.uint64`, the `q_enc - Q_OFFSET` for any negative q wraps to ~1.8e19 with
    only a RuntimeWarning. Coercion fixes both; a mask change fixes neither properly.
  - **`SupportsIndex` rather than a `CellIdLike` alias or a `int | np.integer` union.** No new
    vocabulary, no numpy import in modules that don't have one, and unlike the union it stays
    honest about accepting anything with `__index__`.
- **Follow-ups** — `centroid` still dispatches on `isinstance(cell_id, int)`, so a single
  `np.uint64` id takes the *batch* path and comes back as `np.float64` scalars rather than
  floats. The values are right and the scalar path deliberately avoids importing numpy to test
  for it (see AGENTS.md), so this was left alone.

## pre-commit runs the fourth quality gate; AGENTS.md stops denying it exists

- **Why** — [.pre-commit-config.yaml](.pre-commit-config.yaml) ran `uv-lock`/`ruff check`/`ruff
  format`/`ty` but not `pytest`, so three of the four gates in "Quality Gates" were enforced on
  commit and the fourth wasn't — a commit could pass every hook with a failing suite, and only CI
  would catch it. Separately, AGENTS.md's Toolchain section still said "There is no pre-commit
  configured", which stopped being true at some point and was actively misleading.
- **What**
  - [.pre-commit-config.yaml](.pre-commit-config.yaml): added a `repo: local` `pytest` hook
    (`language: system`, `entry: uv run pytest`).
  - [AGENTS.md](AGENTS.md): Toolchain section now names the config, lists what it runs, and warns
    that the `ruff` hooks write to the tree (`--fix` plus a reformat), so a commit can contain
    content that was never staged.
- **Design decisions**
  - **`always_run: true` rather than `types: [python]`.** Scoping to Python files would skip the
    suite for exactly the commit most able to break it silently — a `pyproject.toml` dependency
    bump. Verified by staging a README-only change: `ruff`/`uv-lock` skip, `pytest` runs.
  - **On commit, not pre-push.** The suite is ~0.8s, so deferring it buys nothing.
  - **`repo: local`/`language: system`, not a hosted hook.** pytest has to run in this project's
    own environment to import `beahiv`; an isolated hook environment wouldn't have it.
- **Follow-ups** — the `ruff check --fix` hook rewrites staged files on commit. Left as-is (it's the
  conventional setup and CI still runs the non-writing `ruff check`), but it does mean the committed
  content can differ from what was reviewed; now called out in AGENTS.md rather than silently true.

## `decode` gets a rejection contract to match `encode`'s

- **Why** — `encode` validated everything; `decode` validated only that the id fit in uint64, so it
  accepted ids `encode` could never have produced and returned plausible-looking nonsense for them.
  The reachable case: `latlon_to_cell`/`bng_to_cell`/`point_to_cell` emit `INVALID_CELL_ID` for
  missing input, and `decode(INVALID_CELL_ID)` returned `CellIndex(q=-1048576, r=-2097152,
  side_length=0)` rather than failing — so a batch decoded without filtering the sentinels out
  yielded silent garbage at those rows.
- **What**
  - [cell_id.py](src/beahiv/cell_id.py): new `validate_cell_id(cell_id) -> int` — rejects a
    non-uint64 id, `INVALID_CELL_ID`, a non-zero reserved field, and a `side_length` outside
    `[1, SIDE_LENGTH_MAX]`; returns the validated side_length, since it has already extracted it.
    `decode` now calls it. Fixed `CellIndex.encode`'s return annotation, which said `CellIndex`
    while returning `int` (the module's one outstanding `ty` error; the method has no callers, so
    it had never been exercised).
  - [morton.py](src/beahiv/morton.py): `decode_morton` calls the same helper — orientation,
    side_length and reserved sit in identical positions in both layouts, so the two decoders reject
    exactly the same ids.
  - [batch.py](src/beahiv/batch.py): `decode_batch` mirrors it vectorised (two array comparisons for
    the whole batch, not a per-row call), and names `INVALID_CELL_ID` in the error when the batch
    contains any, that being the overwhelmingly likely cause.
  - [__init__.py](src/beahiv/__init__.py): exported `INVALID_CELL_ID` — callers now have to filter
    on it, so it can't stay a private detail of `cell_id`.
  - Tests: reserved-bit and side_length rejection plus the sentinel in `test_cell_id.py`; the
    scalar/batch rejection-parity and empty-array cases in `test_batch.py`; the same rejection set
    for `decode_morton` in `test_morton.py`.
  - README.md (batch section, API table) and AGENTS.md (invariant 4) document the decode side.
- **Design decisions**
  - **`decode(INVALID_CELL_ID)` raises rather than returning a distinguishable "null" `CellIndex`.**
    Consistent with every other malformed id, and a sentinel is a *row-level* concern: the caller
    already knows which rows were missing and can filter before decoding. The cost is that a
    round trip through `latlon_to_cell` on data with gaps now needs an explicit filter, which the
    README shows.
  - **Rejecting a non-zero reserved field is the point of reserving it.** The bits are earmarked for
    flagging Morton encoding; a decoder that ignored unknown bits could never start honouring such a
    flag without breaking ids already in the wild. Recorded in AGENTS.md so it isn't "relaxed" later.
  - **`validate_cell_id` returns the side_length** instead of being a bare check, so the callers
    don't re-extract the field it just read. It's public (no leading underscore) because
    `decode_morton` is in another module and the check is a genuine part of the id contract.

## AGENTS.md: state the secrets rule as "never in the context window"

- **Why** — the existing rule was phrased as "DO NOT READ `.env` FILES", which names one file type
  and one verb. The actual requirement is that no secret *value* reaches the prompt or context
  window by any route, and a rule stated as a filename invites the obvious workarounds (`printenv`,
  a script that prints the value, `git show` of a commit containing one).
- **What** — [AGENTS.md](AGENTS.md) "Developer Rules": first bullet rewritten around the value
  rather than the file, with sub-bullets for the secret stores not to read, the indirect reads that
  count as reading, the prohibition on *writing* a secret into a command line/fixture/commit
  message/journal entry, and the unchanged "name the variable, don't quote it" escape hatch for
  debugging credential problems. Adds that a secret which does reach the context must be treated as
  compromised and rotated, since discarding the output doesn't undo the transcript.

## Overlapping parents/children — singular/plural split, no `include_partial` flag

- **Why** — the same-centroid-only lookup answers a question almost no caller asks: most cells have
  no 2x cell sharing their centroid, so `get_parent` mostly failed. The cells at 2x/0.5x
  `side_length` that *overlap* a given cell always exist, and are what a caller resizing by a factor
  of two actually wants. Both behaviours are worth having, so the question was how to select
  between them: an `include_partial: bool` flag was tried first and rejected (see below).
- **What**
  - [hierarchy.py](src/beahiv/hierarchy.py): four scalar functions, no flags.
    `get_parent(cell_id) -> int | None` and `get_child(cell_id) -> int` are the same-centroid
    partner; `get_parents`/`get_children` return every cell at the target `side_length` overlapping
    the input — 1 parent when `q`/`r` are both even and 2 otherwise (never empty), always 7 children
    (`k_ring(get_child(cell_id), 1)`). The vectorised `get_parents` is gone; so is the commented-out
    vectorised block at the foot of the module, which described the removed API and had come to
    share a name with a live function.
  - [__init__.py](src/beahiv/__init__.py): exports all four.
  - `tests/test_hierarchy.py`: rewritten. Parity/`None` and even-`side_length` contracts, centroid
    equality via `coords.axial_to_cartesian`, `get_parent`/`get_child` round trip, and the cap
    rejections; then geometric tests for the plural pair — each result set is *exactly* the
    brute-forced set of target-`side_length` cells with real overlap, its union covers the cell, and
    the children's union overspills it by 75% of its area.
  - README.md ("Parent/child at 2x/0.5x `side_length`", API table, `resize_cell` cross-ref) and
    AGENTS.md (module table, repository layout) rewritten to match.
- **Design decisions**
  - **Split rather than an `include_partial` flag.** The flag changed what the return *meant*, not a
    detail of it — cardinality differed (0-or-1 vs 1-or-2; 1 vs 7), so callers branched on the
    result anyway, and no caller would ever pass a variable there. Singular/plural already carries
    the distinction, so the names do the work the flag was doing.
  - **`get_parent` returns `None` rather than raising**, unlike the version before it: having no
    same-centroid parent is the common case (3 of 4 parities), not an error. `get_child` still
    returns a bare `int` — it always exists when `side_length` is even.
  - **An odd `side_length` raises while odd `q`/`r` doesn't.** Not an inconsistency: side lengths
    are integer metres, so an odd one means the 0.5x grid doesn't exist at all and there is nothing
    to be inside, whereas odd `q`/`r` means a grid that does exist just doesn't line up. Documented
    in both the module docstring and README, since the asymmetry invites exactly that objection.
  - **Overlap is measured against a fraction of the cell's area, not against zero.** Two cells
    sharing an edge intersect in a ~1e-29-of-area sliver under shapely's floating-point arithmetic,
    which reads as a spurious third parent in ~8% of cells. `tests/test_hierarchy.py` uses
    `OVERLAP_TOL = 1e-12` relative to the cell's own area, with the reason recorded at the constant.
- **Follow-ups**
  - `src/beahiv/cell_id.py` (unrelated WIP in the same working tree) has a `ty` error on
    `CellIndex.encode`'s declared return type; left alone.

## `resize_cell` — polyfill-based covering at a new size; drop `get_children`

- **Why** — `get_children`, the vectorised same-centroid child lookup added in the previous entry,
  was judged not useful: it only ever returns the *one* fine cell whose centroid happens to exactly
  coincide with the parent's, which is a narrow arithmetic curiosity, not a way to find "the cells
  that cover this one at a different size" -- the thing callers actually want when resizing. The
  scalar `get_child` stays as a cheap single-cell same-centroid check, but its bulk form is dropped.
  In its place: a `polyfill` variant seeded by an existing cell's own polygon rather than an
  arbitrary one, which works for *any* new `side_length` (not just an even one) and in *either*
  direction (finer or coarser) via ordinary point-in-polygon coverage instead of exact centroid
  matching.
- **What**
  - [hierarchy.py](src/beahiv/hierarchy.py): removed `get_children` and the now-single-use
    `_single_side_length_and_orientation` helper's sharing rationale (inlined back into
    `get_parents`, its only remaining caller). `get_parent`/`get_child`/`get_parents` unchanged.
  - [polyfill.py](src/beahiv/polyfill.py): new `resize_cell(cell_id, new_side_length,
    orientation=None, predicate="overlap")` — decodes `cell_id`, defaults `orientation` to the
    decoded cell's own when not given, and calls `polyfill(cell_polygon(cell_id), new_side_length,
    orientation, predicate)`. Same pattern as `bbox_fill`: no new geometry logic, delegates entirely
    to the existing `polyfill`.
  - [__init__.py](src/beahiv/__init__.py): dropped `get_children`, exported `resize_cell`.
  - `tests/test_hierarchy.py`: removed the `get_children` tests.
  - `tests/test_polyfill.py`: equivalence test against `polyfill(cell_polygon(cell_id), ...)`
    directly; a finer-resize test confirming a sampled grid of points inside the original hexagon
    are all covered by the returned finer cells; a coarser-resize test (`new_side_length` larger
    than the original, explicitly requested as a supported case); side_length/orientation
    passthrough; invalid-predicate rejection.
  - README.md/AGENTS.md: replaced the vectorised-`get_children` documentation with `resize_cell`,
    documented alongside `bbox_fill`.
- **Design decisions**
  - **`resize_cell` permits `new_side_length` larger than the original, not just smaller.** Explicit
    requirement: it's what makes this a real replacement for the "parent" half of the concept
    `get_children` failed to cover, not just a "children" replacement. Nothing about `polyfill` or
    `cell_polygon` assumes one is bigger than the other, so this needed no extra code, only a test
    confirming it.
  - **`resize_cell`'s `orientation` defaults to `cell_id`'s own but can be overridden.** The common
    case is resizing within the same grid family, so defaulting to the source cell's own
    orientation avoids most callers needing to think about it -- but the covering-based approach
    (unlike the same-centroid arithmetic it replaces) has no inherent reason to require the same
    orientation, so a caller who does want a different-orientation covering isn't blocked from it.
- **Follow-ups** — none.

## `bbox_fill` — polyfill convenience wrapper for an axis-aligned bounding box

- **Why** — the common case of filling a plain rectangle (not an arbitrary polygon) with hex cells
  required building a throwaway Shapely `Polygon` first just to call `polyfill`.
- **What**
  - [polyfill.py](src/beahiv/polyfill.py): new `bbox_fill(minx, miny, maxx, maxy, side_length,
    orientation, predicate)`, delegating entirely to the existing `polyfill(shapely.box(...), ...)`
    — no new geometry logic, same predicate semantics/validation/edge cases.
  - [__init__.py](src/beahiv/__init__.py): exported `bbox_fill`.
  - `tests/test_polyfill.py`: parametrized equivalence test against `polyfill` of the same square
    across all three predicates and both orientations; side_length/orientation passthrough;
    invalid-predicate rejection; a degenerate (zero-area) box case.
  - README.md/AGENTS.md: documented alongside `polyfill`.
- **Design decisions**
  - **Delegates to `polyfill` via `shapely.box`, rather than a hand-rolled rectangle-hexagon
    intersection test.** A bounding box needs no point-in-polygon query in principle (axis-aligned
    rectangle containment/intersection is just interval arithmetic), but reimplementing "overlap"
    correctly without Shapely means a proper separating-axis test against a hexagon's 3 unique
    edge normals — real geometry code with its own bug surface, for a case Shapely already handles
    exactly and cheaply (`prepared.prep` on a 4-vertex box is trivial). Reuse won over a
    dependency-free reimplementation here.
  - **`bbox_fill` stayed in `polyfill.py`, not a new Shapely-free module.** It still imports
    Shapely (via `polyfill`), so it belongs with the one module already carrying that dependency,
    not alongside the core arithmetic-only modules `polyfill.py` itself is kept separate from.
  - Degenerate box note (see the test): `shapely.box(0, 0, 0, 0)` is a valid zero-area `Polygon`,
    not Shapely's `is_empty` — so `predicate="overlap"` can still return the one cell touching
    that point, while `"full"`/`"center"` correctly return nothing. Not a bug, just worth spelling
    out since it looks surprising from the outside.

## Same-centroid parent/child lookups — `get_parent`/`get_child`

- **Why** — README/AGENTS.md previously stated, as a deliberate design position, that hex grids
  have no parent/child relationship for any integer scale factor. An earlier cut of this change
  added a bit-flagged "hierarchical" cell mode (a reserved id bit, power-of-2-restricted
  `side_length`, a 4-children-per-parent scheme) — but that was more machinery than the underlying
  fact needs: `axial_to_cartesian(q, r, side_length, ...)` is linear in `(q, r)`, so whether a
  same-centroid cell exists at `2x`/`0.5x` `side_length` is a plain integer-parity question with no
  encoding changes required at all. The flag, the power-of-2 restriction, and the bit-layout change
  were dropped in favour of two plain lookup functions.
- **What**
  - New [hierarchy.py](src/beahiv/hierarchy.py): `get_parent(cell_id)` returns the cell at
    `2 * side_length` sharing this cell's exact centroid — exists iff `q` and `r` are both even
    (`(Q, R) = (q // 2, r // 2)`, an exact integer solution, not a rounding/nearest-cell lookup).
    `get_child(cell_id)` returns the cell at `side_length / 2` sharing the centroid — exists iff
    `side_length` is even (`(2q, 2r)`, always an exact integer). Both raise `ValueError` when no
    such cell exists, matching the rest of this codebase's style (`encode`, `distance`) over
    returning `None`.
  - [__init__.py](src/beahiv/__init__.py): exported `get_parent`, `get_child`.
  - `tests/test_hierarchy.py`: parity-of-q/r rejection for `get_parent`, even-side_length rejection
    for `get_child`, centroid equality (via `coords.axial_to_cartesian`) for both directions,
    `get_child(get_parent(cell)) == cell` when both are defined, and the `SIDE_LENGTH_MAX` boundary.
  - README.md: replaced the old blanket "no parent/child relationship, ever" bullet with a
    "Same-centroid parent/child" section describing exactly what does and doesn't exist; added
    `get_parent`/`get_child` to the API reference table. AGENTS.md: new module-table row and
    repository-layout line.
  - No change anywhere else: `cell_id.py`'s bit layout, `CellIndex`, `encode`/`decode`, `batch.py`,
    `neighbours.py`, and `geo.py` are all back to their pre-hierarchical-mode state — there is
    nothing for any of them to carry through, since a cell's `(q, r, side_length, orientation)`
    alone already determines whether a same-centroid partner exists.
- **Design decisions**
  - **No id-level flag or restriction at all.** The bit-flagged design would have required every
    caller to opt in with `hierarchical=True` at encode time before `get_parent`/`get_child` could
    be used on a cell, and restricted `side_length` to a power of 2 even for callers who never
    touch these functions. Since the same-centroid question is fully decidable from a plain
    `CellIndex` already, that restriction bought nothing and was dropped.
  - **`get_parent`/`get_child` raise rather than return `None`.** Matches `encode` (out-of-range
    `q`/`r`/`side_length`) and `distance` (mismatched `side_length`/`orientation`) — this codebase's
    existing convention for "this input doesn't satisfy a precondition", not a new one.
  - **No 4-children scheme.** The bit-flagged design's `get_children` returned 4 cells per parent —
    one exact-centroid child plus 3 neighbours each only half-covered by the parent's hexagon. That
    is a real, verified geometric fact, but it's a *tiling* concept, not a same-centroid one, and
    conflating the two made the simpler question harder to use. `get_child` returns exactly the one
    cell that actually shares the centroid.
- **Follow-ups**
  - ~~No vectorised `get_parent`/`get_child` in `batch.py` — scalar only.~~ Done — see the
    `get_parents`/`get_children` entry above.
  - `bbox_fill` (see the entry below) is unaffected by any of this — it doesn't touch
    `hierarchy.py`.

## Remove geopandas as a dependency entirely — test only the plain-Shapely surface

- **Why** — a plain `uv sync` pulled in geopandas (and transitively pandas, pyogrio) purely to run
  `tests/test_points.py`'s duck-typing checks, even for changes nowhere near `points.py`. This is
  the exact risk flagged as a follow-up when geopandas was first added ("CI installs are heavier
  across the three-OS matrix... if it bites, the geopandas-specific tests could move behind an
  `importorskip`"). Two intermediate approaches were tried and dropped: an `importorskip`'d
  dependency-group still needed installing to actually run those tests anywhere, and a
  `_FakeGeoSeries`/`_FakeGeoDataFrame` stand-in (implementing `.crs`/`.geometry`/`__array__`) added
  real weight to the test file for a container interface no test in the suite is required to cover.
  Settled on simply not testing the `.crs`/`.geometry` container-duck-typing branches at all —
  `point_to_cell` accepts plain `Point`s and lists/ndarrays of them independently of that path, and
  that's the surface this suite now covers.
- **What**
  - `pyproject.toml`: no geopandas anywhere, dev group or otherwise.
  - [tests/test_points.py](tests/test_points.py): dropped every test that needed a `.crs`/`.geometry`
    container — `test_accepts_geoseries_geodataframe_geometryarray_ndarray_and_list` (replaced with
    a slimmer `test_accepts_list_and_ndarray_of_points`), `test_non_default_index_does_not_shift_results`,
    `test_rejects_a_declared_crs_that_is_not_bng`, `test_reprojecting_to_bng_first_is_accepted`, and
    `test_crs_guard_accepts_bng_declared_without_an_epsg_code`. Every remaining test now builds
    input from a plain `list[Point]`/`np.ndarray` via a local `_points()` helper (replacing the old
    `_geoseries()`). Two cases (`test_missing_and_empty_points_become_invalid_cell_id`, the masked-
    path test) pass an explicit `np.array(..., dtype=object)` rather than a raw `list[Point | None]`
    — `ty` doesn't accept a list containing `None` alongside `Point` against `ArrayLike`'s nested-
    sequence branch, only its `_SupportsArray` branch (which an object ndarray satisfies directly).
  - [.github/workflows/lint-test.yml](.github/workflows/lint-test.yml): back to a plain `uv sync`.
  - `AGENTS.md`: reviewer checklist item 6 updated — geopandas isn't imported anywhere including
    `points.py`'s tests, and the container-duck-typing branches are explicitly noted as uncovered
    by this suite (not silently assumed correct).
- **Follow-ups** — `points.py`'s `.crs`/`.geometry` duck-typing (the actual `_check_crs` raising
  path, `GeoDataFrame`-style `.geometry` extraction, index-independence) has no test coverage at
  all now. Deliberately accepted rather than deferred — flagging here so it isn't mistaken for an
  oversight if that logic ever breaks.

## `cell_polygon`/`cell_polygons` return Shapely `Polygon` objects, not vertex tuples

- **Why** — callers needing an actual `Polygon` (`polyfill.py`, tests) had to wrap the output
  themselves with `Polygon(cell_polygon(cell_id))`. Worse, a raw `list[tuple[float, float]]` has
  no guarantee of forming a valid, closed ring — a `Polygon` enforces that structure; the tuple
  list was just deferring that guarantee to every call site.
- **What**
  - [geometry.py](src/beahiv/geometry.py): `cell_polygon` returns `shapely.Polygon` instead of
    `list[tuple[float, float]]`; `cell_polygons` returns `list[Polygon]`. Both now import `shapely`.
  - [polyfill.py](src/beahiv/polyfill.py): dropped the now-redundant `Polygon(cell_polygon(...))`
    wrapping — `cell_polygon` already returns a `Polygon`. Removed the now-unused `Polygon` import.
  - `tests/test_geometry.py`/`tests/test_polyfill.py`: updated for the new return type; added a
    local `_vertices()` helper in `test_geometry.py` that unwraps a `Polygon` back to a plain
    vertex list (via `.exterior.coords`, dropping the closing repeated vertex) before handing it to
    the Shapely-free helpers in `tests/_geom_helpers.py`, which are unchanged and still operate on
    plain tuples.
  - `AGENTS.md`/`README.md`: updated the Shapely-import boundary — `geometry.py` is now a third
    module (with `polyfill.py`/`points.py`) allowed to import Shapely, since it needs `Polygon` to
    construct its return value. It still runs no spatial predicate itself, so the "core indexing
    code does no point-in-polygon query" rule (the actual design goal) is unchanged; only the
    narrower "no Shapely import at all" reading of it was reversed.
- **Design decisions**
  - **`geometry.py` may now import Shapely, but still may not query it.** The previous rule
    conflated two separate things: not doing spatial joins/predicates outside `polyfill.py`, and
    not importing Shapely at all outside `polyfill.py`/`points.py`. Only the first is an actual
    design goal (see README's "Why not H3?" / dependency-light rationale); the second was
    incidental and is what changed here.
  - **`tests/_geom_helpers.py` stays Shapely-free.** Its job is independent verification math
    (shoelace area, ray-casting point-in-polygon) that doesn't lean on Shapely's own
    `.area`/`.contains` to check `cell_polygon`'s output — that's unrelated to whether `cell_polygon`
    itself returns a `Polygon`, so callers unwrap to plain tuples before calling in.

## Implement `cell_polygons`, the vectorised sibling of `cell_polygon`

- **Why** — `geometry.py` shipped a `cell_polygons(cell_ids)` stub (docstring only, no body) as a
  placeholder for a bulk polygon lookup; nothing called it yet.
- **What**
  - [geometry.py](src/beahiv/geometry.py): implemented `cell_polygons`. Decodes/centres the whole
    batch via `batch.cell_centre_batch` (one call, not a Python loop over `cell_polygon`), then
    builds all six vertices per cell with a single vectorised `cos`/`sin` pass over the one
    orientation's angle set. Empty input returns `[]` before touching `cell_centre_batch` (which
    itself raises `IndexError` on an empty array — not something worth working around inside it).
  - `__init__.py`: exported `cell_polygons` alongside `cell_polygon`.
  - `README.md`/`AGENTS.md`: documented the new function and its restriction.
  - `tests/test_geometry.py`: parity test against `cell_polygon` per id (mirrors `test_batch.py`'s
    `*_matches_scalar` pattern), plus empty-input, mixed-orientation, and mixed-side_length cases.
- **Design decisions**
  - **Same-side_length/orientation restriction as `cell_centre_batch`, not a per-cell mixed-grid
    version.** A single angle set and radius only apply to one grid at a time; supporting mixed
    grids would mean re-deriving `axial_to_cartesian` per-element in numpy (formula duplication
    `batch.py` already carries) for a use case nothing calls. Reusing `cell_centre_batch` keeps
    the vectorised centre formula in one place instead of a second copy in `geometry.py`.
  - **Delegates to `batch.cell_centre_batch` rather than looping over `cell_polygon`.** Per the
    "Scalar and batch implementations are intentionally separate code" rule, but the loop-over-
    scalar shortcut here would specifically defeat the point of a vectorised version — `geo.py`'s
    `centroid` already establishes the precedent of a non-`batch.py` module delegating to
    `batch.py` for its array branch.

## Cap `side_length` at 100km, reserve the freed bits at the MSB end

- **Why** — the 20-bit literal-metres field allowed `1..1,048,575`, so a 100km and a 99.999km
  grid were both valid. Those are distinct non-nesting lattices that no operation can combine
  (`distance` raises across side lengths, `k_ring` can't span them), for a difference no analysis
  could see. The ceiling was also larger than Great Britain.
- **What**
  - [cell_id.py](src/beahiv/cell_id.py): `SIDE_LENGTH_BITS` 20 → 17 and `SIDE_LENGTH_MAX` →
    `100_000`; new `RESERVED_BITS`/`RESERVED_SHIFT`/`RESERVED_MASK` occupying bits 63-61.
    `ORIENTATION_SHIFT` moves 63 → 60; q/r shifts and widths are untouched.
  - [morton.py](src/beahiv/morton.py): validated against `SIDE_LENGTH_MASK` where `cell_id.py`
    used `SIDE_LENGTH_MAX` — the two were equal before, so the drift was invisible. Now the cap.
  - [batch.py](src/beahiv/batch.py): `encode_batch` never validated `side_length` at all, so the
    array paths accepted what the scalar path rejected. One scalar check per call, not per row.
  - Tests: reserved bits never set, ids fit a signed int64, the cap holds below the field width,
    and batch/scalar reject the same side lengths. `test_arrow.py` asserted FLAT ids exceed
    `2**63` — true only while orientation was bit 63; it now checks the orientation bit by shift
    and asserts ids stay under `2**63`.
- **Design decisions**
  - **Reserved bits at the MSB end, not spent on q/r.** Puts every id below `2**61`, so ids fit a
    *signed* int64 — consumers get a plain `BIGINT` column instead of an unsigned type or a hex
    string. Spending them on q/r would buy nothing: 21/22 already covers GB down to a 0.445m side
    length (bound by FLAT's `q`, needing `700000/1.5` cells against a capacity of 1,048,575),
    which is well under the 1m floor.
  - **The cap is a range check, not a field width.** 100,000 sits below the 17-bit
    `SIDE_LENGTH_MASK` of 131,071, so nothing masks an oversized value off — it would overflow
    into the orientation bit. That's why every encode path checks, and why an `assert` ties
    `SIDE_LENGTH_MAX <= SIDE_LENGTH_MASK`.
  - **Reserved bits are masked off on decode, not validated.** No encode can set them, and a
    check would cost `decode_batch` a whole extra pass over the array.
- **Follow-ups**
  - **Every FLAT cell id changes value** (orientation moved from bit 63 to 60); POINTY ids are
    unchanged for any side length within the new cap. `safer-streets-tooling` keeps `SIDE_LENGTH
    = 202` and needs no code change, but persisted `crime_counts_beahiv_202` / `beahiv_202_*`
    tables hold stale ids and must be rebuilt. Its tests recompute expectations from beahiv's own
    encoder rather than hard-coding ids, so they pass after a rebuild.
  - Now that ids fit int64, `beahiv_counts` storing `spatial_id` as zero-padded hex could become a
    `BIGINT` column. Not done here — it's a downstream schema change, and the H3 tables use the
    same hex convention for a consistent `spatial_id` type across grids.
  - A significant-figures ladder (3 digits + a power-of-ten exponent, so 1234m and 99,999m are
    rejected outright rather than merely capped) was prototyped and backed out in favour of this
    smaller change. It cost ~25-35ns per encode via a 2800-entry lookup table, or 39-167ns
    computed arithmetically, against a ~250ns baseline encode.

## `point_to_cell` — encode Shapely/geopandas point geometry

- **Why** — point data arrives from geopandas as a geometry column, not as separate x/y sequences.
  Splitting it to call `bng_to_cell` is both awkward and slower than reading the coordinates once.
- **What**
  - New [points.py](src/beahiv/points.py) with `point_to_cell(points, side_length, orientation)`,
    exported from `__init__.py`. Takes a single `Point` (→ `int`) or a
    `GeoDataFrame`/`GeoSeries`/`GeometryArray`/object ndarray/list (→ `uint64` ndarray).
  - Input must already be EPSG:27700. `_check_crs` raises when a geopandas container declares
    anything else; undeclared geometry is taken at its word.
  - geopandas added to the dev group so [tests/test_points.py](tests/test_points.py) exercises the
    duck-typed branches for real — same rationale as pyarrow for `test_arrow.py`.
  - README gets a "Shapely and geopandas" section (including a subsection on why the EPSG:27700
    assumption exists) and an API-table row; AGENTS.md gains a rule pinning the no-reprojection
    decision, and `points.py` is named as the second module allowed to import Shapely.
- **Design decisions**
  - **Not an overload of `bng_to_cell`.** A geometry form is `(geom, side_length)` against the
    existing `(x, y, side_length)`, so the second positional argument would mean two different
    things — `bng_to_cell(p, 100)` binds `100` to `y`. Fixing that needs either a keyword-only
    `side_length` (breaks every positional call) or `*args`, which discards the `@overload` +
    `ArrayLike` typing the reviewer checklist requires. A separate function has neither problem.
  - **One dispatching function, not `point_to_cell` + `points_to_cell`.** Scalar-or-array on a
    single argument is the convention every other entry point here follows, and two public names a
    letter apart for near-identical behaviour is exactly the duplication the `cell_centre` removal
    below was about.
  - **No reprojection — EPSG:27700 in, or an error.** A working version that reprojected from the
    container's `.crs` (and from an explicit `crs=` for bare geometry) was built and then reverted,
    because the premise doesn't hold at the level the function operates on: Shapely geometry has no
    CRS. There is no `.crs` on a `Point`, and the GEOS SRID slot (`shapely.get_srid`) is always `0`
    since geopandas never populates it — so a `crs=` argument is the caller asserting something the
    data cannot confirm, and the geopandas-container case doesn't justify the machinery on its own.
    `.to_crs(27700)` is one call, and `latlon_to_cell` already covers WGS84 with an area-of-use
    check the reprojecting version had to route through WGS84 to inherit.
  - **The CRS *guard* survives the revert**, because it validates rather than infers, needs no
    `pyproj` (duck-typed `crs.to_epsg()`), and prevents a silent wrong answer: WGS84 degrees read as
    metres land every point within a few metres of the grid origin and encode to a valid, completely
    wrong cell — the same failure class as `geo._check_in_area_of_use`.
  - **Returns numpy, never a `Series`.** `gdf["cell_id"] = point_to_cell(gdf, 202)` is then
    positional and can't realign against a non-default index. Matches the `batch.py` decoders.
  - **Non-point geometries raise.** `shapely.get_x` returns NaN for a polygon, so without the
    `get_type_id` check a polygon column would encode to all-`INVALID_CELL_ID` silently.
  - **`get_x`/`get_y`, never `get_coordinates`** — the latter drops empty geometries entirely,
    returning fewer rows than there were points and misaligning everything after the first empty.
  - **Fast path when nothing is missing.** `get_x` raises on an empty point, so gaps force a masked
    gather-and-scatter; that costs ~2x a straight read (26ms vs 13ms per 500k), ~20% of the whole
    call, and a column with no gaps is the normal case. Both branches are covered by
    `test_masked_path_agrees_with_the_all_present_fast_path`.
- **Follow-ups**
  - The scalar form is for completeness, not speed: ~5.7us against 0.94us for
    `bng_to_cell(x, y, ...)`, essentially all of it Shapely attribute access (`p.x`/`p.y` 2.7us,
    `is_empty` 1.3us). Documented in the docstring rather than optimised.
  - If reprojection is ever wanted back, the reverted design is recorded above: route non-BNG
    through WGS84 into `latlon_to_cell` (inheriting the area-of-use guard), cache
    `Transformer.from_crs` (~19ms to build), and note that a BNG → WGS84 → BNG round trip moves a
    point ~1mm, flipping the cell for 0.0005–0.007% of points sitting that close to a hex edge.
  - geopandas in the dev group pulls in pandas and pyogrio, so CI installs are heavier across the
    three-OS matrix. Acceptable for now; if it bites, the geopandas-specific tests could move
    behind an `importorskip`.

## Remove `cell_centre` — `centroid` already covers it

- **Why** — `beahiv.cell_centre(cell_id)` and `beahiv.centroid(cell_id)` returned exactly the same
  EPSG:27700 `(x, y)`; the public API had two names for one operation.
- **What**
  - `geometry.cell_centre` deleted, and dropped from `beahiv/__init__.py`'s imports and `__all__`.
    `geometry.py` is now just `cell_polygon` (which never called `cell_centre` — it already
    inlined `decode` + `axial_to_cartesian`).
  - `geo.centroid`'s scalar branch inlines the same two lines instead of delegating; `geo.py` no
    longer imports `geometry`.
  - `polyfill`'s `"center"` predicate calls `axial_to_cartesian(q, r, ...)` on the loop variables
    it already has, rather than encoding a cell id and decoding it straight back out.
  - Tests updated to use `centroid`. `test_centroid_defaults_to_bng` was
    `centroid(cell_id) == cell_centre(cell_id)`, which would now be a tautology — it instead
    reprojects the default `(x, y)` and checks it against the `latlon=True` result.
  - `README.md` API table row removed; `AGENTS.md` module table and repo-layout comment updated.
- **Design decisions**
  - Kept `centroid` (not `cell_centre`) because it's the one that also does WGS84 and array/pyarrow
    dispatch; `cell_centre` was the strict subset.
  - `polyfill` was *not* pointed at `geo.centroid` — that would drag a `pyproj`-importing module
    into the one module that's meant to stay at arm's length from the core indexing path, to
    recompute a centre from q/r it was holding anyway.
- **Follow-ups**
  - `batch.cell_centre_batch` keeps its name (it still backs `centroid`'s array branch), so the
    scalar name it mirrored no longer exists. Renaming it to `centroid_batch` would be a separate
    public break — not done here.

## pyarrow round-trip for `latlon_to_cell`/`bng_to_cell`; NaN handling on the BNG path

- **Why** — encoding a whole crime dataset inside a DuckDB vectorised (`type="arrow"`) UDF, where
  the caller had to unwrap pyarrow to numpy on the way in and re-wrap on the way out. Arrow input
  already worked (numpy consumes it via the buffer protocol); the return type and nulls did not.
  Separately, `bng_to_cell` had no NaN handling at all, unlike `latlon_to_cell_batch` — a nullable
  column raised `ValueError: q or r out of representable range` from `encode_batch`.
- **What**
  - `batch.bng_to_cell_batch` — the BNG counterpart of `latlon_to_cell_batch`, NaN → `INVALID_CELL_ID`.
    `geo.bng_to_cell`'s array branch now delegates to it instead of inlining
    `cartesian_to_axial_batch` + `encode_batch`, so both public entry points have a matching
    `*_batch` and the NaN semantics live in one place.
  - `geo._is_arrow` / `geo._match_arrow` — a pyarrow array in gives a `uint64` pyarrow array back,
    for both `latlon_to_cell` and `bng_to_cell`. Numpy and scalar returns are unchanged.
  - `pyproject.toml`: an `arrow` extra (`pyarrow>=17`), and `pyarrow` in the dev group so the
    round-trip is actually exercised.
  - `tests/test_arrow.py` (new) and three `bng_to_cell_batch` tests in `test_batch.py`
    (scalar parity, NaN, bit-budget rejection). README: a "pyarrow" subsection under Bulk
    operations, the extra in Install, and the two API-reference rows.
- **Design decisions**
  - *Lazy, unguarded `import pyarrow` inside the wrap, not a module-level `try: import`.* A caller
    can only hand us a pyarrow object if pyarrow is already imported in their process, so the import
    can never fail where it runs — pyarrow stays out of the runtime requirements entirely. The extra
    pins a version and advertises the capability; it is not what makes the feature work.
  - *Dispatch on the argument, never on whether pyarrow is importable.* With a module-level guarded
    import, `bng_to_cell(chunked_array, ...)` would return `ndarray` without the extra and
    `pa.Array` with it — the same call returning different types depending on how the package was
    installed. Keying on the input makes that impossible, and means no second CI configuration is
    needed to keep the non-Arrow path honest.
  - *No area-of-use check on the BNG path.* The lat/lon guard exists because PROJ extrapolates
    silently outside EPSG:27700's box; there is no projection here, so a far-off coordinate is just
    a far-off cell, and one far enough to matter is caught by `encode_batch`'s q/r range check.
- **Follow-ups**
  - `centroid` (and the `batch.py` decoders) still take Arrow input but always return numpy — the
    round-trip is only on the two `*_to_cell` functions. Returning a struct/tuple of Arrow arrays
    is a bigger design question, deferred until something needs it.
  - The scalar path raises a bare `ValueError` from `int(nan)` for a NaN coordinate rather than
    returning `INVALID_CELL_ID`, so scalar and batch disagree on what a missing coordinate means.
    Left as-is: `latlon_to_cell` has the same asymmetry (its scalar guard raises "outside area of
    use" for NaN), and changing it is an API decision, not a bug fix.

## README: side length validity, non-hierarchy clarification; Morton default issue

- **Why** — README didn't document what values `side_length` actually accepts, nor make clear
  that the lack of a fixed resolution table means no parent/child hierarchy at all — including
  the tempting-but-wrong assumption that an integer multiple (e.g. 300m vs 100m) would nest.
- **What**
  - Added a "Side length" subsection under Core concepts: valid range `[1, SIDE_LENGTH_MAX]`
    (1,048,575), what `encode`/`encode_morton` reject and why, and two unenforced edges verified
    by hand — a float `side_length` fails inside `encode` with a bare `TypeError` (Python won't
    `<<` a float) rather than a clean `ValueError`, and cells never nest across `side_length`
    values, not even at integer ratios (verified empirically: tiling a 300m cell's footprint with
    100m cells gives 5 fully-inside vs 11 straddling the boundary, out of 16 total — a regular
    hexagon has no exact same-orientation subdivision into smaller regular hexagons, unlike a
    square's quadtree split).
  - Filed [safer-streets/beahiv#1](https://github.com/safer-streets/beahiv/issues/1): should the
    default `encode`/`decode` layout be Morton-coded instead of plain concatenation? Benchmarked
    scalar `encode`/`decode` vs `encode_morton`/`decode_morton` (`timeit`, 200k iters): Morton is
    11.9x slower to encode (244ns → 2.9us) and 4.5x slower to decode (837ns → 3.8us), because
    `_interleave`/`_deinterleave` are pure-Python bit-by-bit loops. Also noted there: no
    vectorised (`batch.py`) Morton path exists yet at all.
- **Follow-ups** — resolution of issue #1 is pending; if Morton becomes default (or even just a
  commonly-recommended opt-in), `encode_morton_batch`/`decode_morton_batch` need writing first.

## Consolidate dev tooling into `[dependency-groups]`

- **Why** — `uv add --dev pre-commit` had created a `[dependency-groups].dev` alongside the
  existing `dev` extra; plain `uv sync` includes the group (default) but not the extra, and
  exact-syncs, so it silently uninstalled pytest/ruff/ty from the venv.
- **What** — moved pytest/ruff/ty into `[dependency-groups].dev` and deleted the
  `[project.optional-dependencies]` dev extra; install command is now plain `uv sync`
  (README, AGENTS.md toolchain table, CI workflow all updated).
- **Design decisions** — dependency group over extra: it's the PEP 735 convention for dev
  tooling, `uv sync` needs no flags, and dev tools are no longer published to consumers as an
  installable `beahiv[dev]` extra.

## CI workflow: strip safer-streets-tooling leftovers

- **Why** — `lint-test.yml` was copied from `safer-streets-tooling` and still checked out
  `safer-streets-core`, which is not a dependency of this repo.
- **What** — removed the `safer-streets-core` checkout and the sibling-directory arrangement
  that existed only to support it (`path:`/`working-directory: safer-streets-tooling`); fixed
  `uv sync --group dev` → `--extra dev` (dev is an optional extra here, not a dependency
  group); aligned the lint/test steps with the AGENTS.md quality gates (added
  `ruff format --check`, scoped ruff/ty to `src/ tests/`); dropped the `SAFER_STREETS_DATA_DIR`
  env var and the `htmlcov/` coverage upload (nothing here generates coverage). Updated
  AGENTS.md's "no CI configured" note.

## Pre-initial-commit review fixes

- **Why** — review pass before the first commit found stale docs and small consistency gaps.
- **What**
  - `README.md`: quickstart `decode`/`centroid` output re-captured against the current FLAT
    default (was stale POINTY-era output); install/test commands aligned with AGENTS.md
    (`uv sync --extra dev`, `uv run pytest`); dropped the free-floating `Version: 0.1` line
    (pyproject is the single source of truth).
  - `__init__.py`: docstring acronym expansion aligned with README/AGENTS.md.
  - `batch.decode_batch`: replaced hardcoded `(1 << 20) - 1` with `SIDE_LENGTH_MASK` and `0b1`
    with `ORIENTATION_MASK`; same `ORIENTATION_MASK` fix in `morton.decode_morton` — these
    literals would have silently drifted if the bit layout ever changed.
  - Added `src/beahiv/py.typed` so downstream type checkers see the annotations.
  - `.gitignore`: added `.ruff_cache/`, `dist/`, `.claude/settings.local.json`.
- **Follow-ups**
  - `centroid` dispatches scalars via `isinstance(cell_id, int)`, so a `np.uint64` scalar
    (e.g. one element of a batch result) takes the batch path and returns 0-d arrays; callers
    currently cast with `int(...)`. Decide whether to accept `np.integer` or document the cast.
  - No LICENSE file and no packaging metadata (`license`, `readme`, `authors`, `urls` in
    pyproject) — needed before any PyPI release.
  - README doesn't state that parent/child hierarchy is deliberately out of scope (free-form
    `side_length` means no fixed resolution set, so no exact nesting) — worth a sentence, since
    it's the first thing an H3 user will look for.

## Initial implementation (backfilled)

- **Why** — a local, equal-area alternative to H3 for analysis confined to Great Britain, native
  to EPSG:27700 (see README "Why not H3?").
- **What** — full initial library: `orientation`, `coords`, `cell_id`, `morton`, `geo`,
  `geometry`, `neighbours`, `batch`, `polyfill`, plus one test module per source module and
  Shapely-free geometry helpers in `tests/_geom_helpers.py`.
- **Design decisions**
  - 64-bit id layout 1/20/21/22 (orientation/side_length/q/r): side_length stored as literal
    metres rather than a resolution-table index; q/r offset-biased so decode is plain
    arithmetic. 21/22 bits covers the full GB extent at a 1m side length (tested).
  - FLAT is the default orientation throughout.
  - Scalar and batch paths are deliberately separate implementations (sub-microsecond scalar
    target rules out numpy on the scalar path); parity is enforced by `*_matches_scalar` tests,
    not by code sharing.
  - `shapely` is a core dependency despite only `polyfill` using it — eager top-level export of
    `polyfill` was chosen over a lazy/optional import so `beahiv.polyfill(...)` just works.
  - lat/lon validated against EPSG:27700's area of use before projecting, because PROJ
    extrapolates rather than erroring outside it.
- **Follow-ups** — no CI or pre-commit yet; quality gates (`ruff check`, `ruff format --check`,
  `ty check`, `pytest`) run manually per AGENTS.md.

