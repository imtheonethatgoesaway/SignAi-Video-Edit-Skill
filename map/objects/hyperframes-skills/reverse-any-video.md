---
type: skill-object
universe: live
status: verified
verified_at: 2026-12-12
source: ../../../.agents/skills/reverse-any-video/SKILL.md
---

# reverse-any-video

Rebuilds any reference video file as an editable HyperFrames project, verified frame-by-frame against the original.

## Why this shape
Handles 1:1 video replication requests separately from style-sampled new episodes or original graphics.

## Shape & owning files
- `SKILL.md`: Frame-by-frame extraction, rebuild loop, visual diff verification.

## Connected to
- Joins: [hyperframes](hyperframes.md), [style-sampling](style-sampling.md).

## If you change this
- **Hits:** Reference-replication workflows feeding `05_graphics`.
- **Does not hit:** Original `02_rough-cut` or `03_audio`.

## Surfaces
- Read by: `05_graphics` when recreating an exact reference video.

## See
- `../../../.agents/skills/reverse-any-video/SKILL.md`
