# ddenser

Train a model that increases the density of point clouds.

## Goal

Learn point cloud upsampling from scratch (PyTorch). Given a sparse cloud, output a dense cloud that recovers fine detail — surfaces, edges, thin structures.

ddenser is self-contained: model, training, data pipeline, inference — all in one project.

## Data pipeline

Training data is built from LOTA captures, downsampled into (sparse, dense) pairs:

```
LOTA capture → dense .ply → voxel downsample → sparse .ply
                  │                                │
                  └──────────► training pair ◄─────┘
```

### Capture

- Capture scenes with LOTA. Both rooms and individual objects are in scope.
- Variety matters more than count: different scales (mug → room), different surface types (smooth, textured, thin structures like chair legs / plant leaves).
- Drop all captures into a single folder, e.g. `data/dense/`.

### Downsample

The voxel-downsampling logic is **vendored** from `~/Development/plyDownsampler` (an existing numpy + plyfile tool). Copy the core functions in — `read_ply`, `voxel_downsample`, `downsample_to_target`, `write_ply_binary` — and refactor for ddenser's needs:

- **Batch over a folder.** Walk `data/dense/`, downsample each `.ply`, write the sparse counterpart to `data/sparse/` with a matching filename.
- **Ratio-based, not target-count-based.** Train pairs need a consistent sparse:dense ratio (e.g. 4× or 16× decimation), not a fixed point count, since scenes vary in size.
- **Preserve RGB** (the source already does this).
- **Pairing convention.** `data/dense/scene_001.ply` ↔ `data/sparse/scene_001.ply`, same filename in both folders.

The original `plyDownsampler` CLI is unaffected — ddenser owns its own copy.

### Why voxel downsampling

Voxel downsampling is deterministic and produces spatially uniform sparse clouds. Since inference will run on LOTA output (already uniform-ish), the training distribution matches the inference distribution. Reproducible pairs also make debugging easier than random subsampling.

## Layout

The venv lives at the project root (`python3 -m venv .`), so source code goes in `src/` (or a package directory) — `bin/`, `lib/`, `include/` are reserved by venv and gitignored.

## Future

- TUI front-end for the capture → downsample → train → infer loop.
