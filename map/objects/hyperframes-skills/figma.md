---
type: skill-object
universe: live
status: verified
verified_at: 2026-12-12
source: ../../../.agents/skills/figma/SKILL.md
---

# figma

Imports Figma designs, brand tokens, components, and storyboard frames into HyperFrames as reconstructed motion.

## Why this shape
Treats Figma frames as animation states rather than static slides when a project supplies brand/UI designs.

## Shape & owning files
- `SKILL.md`: Figma token/asset extraction, state-based motion reconstruction, shaders, connectors.

## Connected to
- Joins: [hyperframes](hyperframes.md), [media-use](media-use.md).

## If you change this
- **Hits:** `05_graphics` when Figma designs are supplied as inputs.
- **Does not hit:** Episodes without Figma inputs.

## Surfaces
- Read by: `05_graphics` when Figma assets are in scope.

## See
- `../../../.agents/skills/figma/SKILL.md`
