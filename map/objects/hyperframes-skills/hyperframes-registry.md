---
type: skill-object
universe: live
status: verified
verified_at: 2026-12-12
source: ../../../.agents/skills/hyperframes-registry/SKILL.md
---

# hyperframes-registry

Catalog of ~450 ready-made editable HyperFrames blocks (transitions, overlays, titles, kinetic type, captions, charts, map overlays, 3D, camera moves).

## Why this shape
Prevents hand-building common motion-graphics primitives from scratch (`hyperframes add` / catalog lookup).

## Shape & owning files
- `SKILL.md`: Registry search/install workflow and block categories.

## Connected to
- Joins: [hyperframes](hyperframes.md), [hyperframes-cli](hyperframes-cli.md).

## If you change this
- **Hits:** `5b Build` component selection in `05_graphics`.
- **Does not hit:** `03_audio`, `04_grade`, or Premiere MCP timeline placement.

## Surfaces
- Read by: `05_graphics` stage before writing custom CSS/JS effects.

## See
- `../../../.agents/skills/hyperframes-registry/SKILL.md`
