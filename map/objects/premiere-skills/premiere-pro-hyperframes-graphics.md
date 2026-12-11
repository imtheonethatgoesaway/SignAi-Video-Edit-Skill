---
type: skill-object
universe: live
status: verified
verified_at: 2026-12-12
source: ../../../.agents/skills/premiere-pro-hyperframes-graphics/SKILL.md
---

# premiere-pro-hyperframes-graphics

Bridge skill that turns HeyGen HyperFrames renders (alpha MOV, RGBA PNG sequences, MP4) into Premiere Pro `V2–V5` timeline graphics.

## Why this shape
Decouples motion-graphics authoring (HTML/CSS/HyperFrames) from Premiere timeline placement via Premiere Pro MCP.

## Shape & owning files
- `SKILL.md`: `5a Plan -> 5b Build -> QA gate -> 5c Converge` workflow and alpha stem import rules.

## Connected to
- Joins: [premiere-pro-master-workflow](premiere-pro-master-workflow.md) (`05_graphics`), [hyperframes](../hyperframes-skills/hyperframes.md), [premiere-pro-ai-rotoscoping](premiere-pro-ai-rotoscoping.md), [premiere-pro-kinetic-podcast-reels](premiere-pro-kinetic-podcast-reels.md).

## If you change this
- **Hits:** `05_graphics/CONTEXT.md`, [hyperframes-graphics-loop](../../processes/hyperframes-graphics-loop.md), and `06_sfx` (`V2–V5` timestamp handoff).
- **Does not hit:** `03_audio` dialogue LUFS targets or `04_grade` Lumetri color.

## Surfaces
- Read by: `05_graphics` stage.

## See
- `../../../.agents/skills/premiere-pro-hyperframes-graphics/SKILL.md`
