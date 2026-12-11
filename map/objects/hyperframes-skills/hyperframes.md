---
type: skill-object
universe: live
status: verified
verified_at: 2026-12-12
source: ../../../.agents/skills/hyperframes/SKILL.md
---

# hyperframes

Core HTML-to-Video authoring skill holding the HyperFrames render contract, work loop, and composition patterns.

## Why this shape
Acts as the mandatory entry point for any HTML-rendered video, title card, caption, chart, or overlay before touching CLI or registry blocks.

## Shape & owning files
- `SKILL.md`: Render contract, work loop, video-type requirements.

## Connected to
- Joins: [hyperframes-cli](hyperframes-cli.md), [hyperframes-registry](hyperframes-registry.md), [media-use](media-use.md), [premiere-pro-hyperframes-graphics](../premiere-skills/premiere-pro-hyperframes-graphics.md).

## If you change this
- **Hits:** `05_graphics/CONTEXT.md` and [hyperframes-graphics-loop](../../processes/hyperframes-graphics-loop.md).
- **Does not hit:** `01_intake`–`04_grade` or `08_export` Premiere delivery.

## Surfaces
- Read by: `05_graphics` stage (`5a Plan -> 5b Build`).

## See
- `../../../.agents/skills/hyperframes/SKILL.md`
