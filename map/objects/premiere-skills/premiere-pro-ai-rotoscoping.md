---
type: skill-object
universe: live
status: verified
verified_at: 2026-12-12
source: ../../../.agents/skills/premiere-pro-ai-rotoscoping/SKILL.md
---

# premiere-pro-ai-rotoscoping

Local GPU AI rotoscoping (Robust Video Matting + ffmpeg ProRes 4444 alpha MOVs) for behind-subject HyperFrames compositing without a green screen.

## Why this shape
Extracts talking-head foregrounds locally so HyperFrames backdrops, frames, and text can sit behind the speaker on 6-track Premiere timelines.

## Shape & owning files
- `SKILL.md`: RVM (`rvm_mobilenetv3_fp32.onnx`) extraction, ProRes 4444 alpha encoding, 6-track Premiere layering.

## Connected to
- Joins: [premiere-pro-hyperframes-graphics](premiere-pro-hyperframes-graphics.md) (`05_graphics`), [premiere-pro-kinetic-podcast-reels](premiere-pro-kinetic-podcast-reels.md).

## If you change this
- **Hits:** `05_graphics` compositing track order (`V2–V5`).
- **Does not hit:** `01_intake`, `03_audio`, or `04_grade`.

## Surfaces
- Read by: `05_graphics` and `clipper` when behind-subject layering is used.

## See
- `../../../.agents/skills/premiere-pro-ai-rotoscoping/SKILL.md`
