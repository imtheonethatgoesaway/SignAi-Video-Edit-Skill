---
type: skill-object
universe: live
status: verified
verified_at: 2026-12-12
source: ../../../.agents/skills/style-sampling/SKILL.md
---

# style-sampling

Generates a new episode in an established explainer style (Collage, Finance, Animated Science, 3D Brand, 3D True Crime) on a new topic.

## Why this shape
Separates proven style presets from 1:1 video cloning (`reverse-any-video`) and low-level `hyperframes` primitives.

## Shape & owning files
- `SKILL.md`: Style presets and episode-generation flow.

## Connected to
- Joins: [hyperframes](hyperframes.md), [reverse-any-video](reverse-any-video.md).

## If you change this
- **Hits:** Explainer episode builds in `05_graphics` (`format: explainer`).
- **Does not hit:** Talking-head `01_intake` or `04_grade`.

## Surfaces
- Read by: `05_graphics` for `format: explainer` episodes.

## See
- `../../../.agents/skills/style-sampling/SKILL.md`
