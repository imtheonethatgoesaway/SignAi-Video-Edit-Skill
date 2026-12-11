# Video Studio Pipeline & Record Library

This workspace combines two ICM forms:
1. **Record library + Pipeline (`episodes/`):** Each video is an episode folder stamped from `_templates/episode-template/` with a sequential 8-stage pipeline (`01_intake` → `08_export`) plus `clipper/`.
2. **System Map (`map/`):** A walkable graph of all installed Premiere Pro and HyperFrames skills.

## Episode Lifecycle

`intake` → `rough-cut` → `audio` → `grade` → `graphics` → `sfx` → `review` → `exported` → `clipped`

Status lives in each episode's `CONTEXT.md` frontmatter (`status:`). Rebuild `episodes/_index.md` with:
```bash
uv run python -I _tools/index.py episodes
```

## Canonical Stage Order

| Stage | Job | Gate |
|---|---|---|
| `01_intake` | Immutable copy of raw footage | Checksum / file-count parity |
| `02_rough-cut` | WhisperX word-aligned cut + **proof gate** | Real trimmable clips, never a flat render |
| `03_audio` | Dialogue polish & loudness | `-17 LUFS` / `-6 dBFS` (`-14 LUFS` export) |
| `04_grade` | Camera-only Lumetri grade *(skip for TikTok/raw & screen rec)* | Scopes balanced |
| `05_graphics` | HyperFrames `plan -> build -> QA gate -> converge` | `1 review round` max |
| `06_sfx` | Placed-graphics SFX + optional `-20 dB` music bed | Headroom verified |
| `07_review` | Human taste-only review | `.prproj` left open & unsaved |
| `08_export` | Locked platform export + `Final` Downloads copy | Verified output file |
| `clipper` | 9:16 short-form re-entry from long-form | Re-enters at `01_intake` |
