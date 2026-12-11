---
type: skill-object
universe: live
status: verified
verified_at: 2026-12-12
source: ../../../.agents/skills/remotion-to-hyperframes/SKILL.md
---

# remotion-to-hyperframes

Ports existing video code or renders (Remotion, Motion Canvas, Lottie, Three.js, p5.js, Manim, After Effects, Blender) into HyperFrames with frame-by-frame verification.

## Why this shape
Isolates migration/porting mechanics from greenfield HyperFrames authoring.

## Shape & owning files
- `SKILL.md`: Porting workflow and frame-by-frame parity checks.

## Connected to
- Joins: [hyperframes](hyperframes.md), [hyperframes-cli](hyperframes-cli.md).

## If you change this
- **Hits:** Migration/porting tasks into `05_graphics`.
- **Does not hit:** Native Premiere editing (`02_rough-cut`, `03_audio`, `04_grade`).

## Surfaces
- Read by: `05_graphics` when porting external animation code.

## See
- `../../../.agents/skills/remotion-to-hyperframes/SKILL.md`
