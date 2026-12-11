---
type: skill-object
universe: live
status: verified
verified_at: 2026-12-12
source: ../../../.agents/skills/premiere-pro-reels-pexels-broll/SKILL.md
---

# premiere-pro-reels-pexels-broll

Premiere Pro MCP workflow turning raw talking-head clips into 9:16 vertical sequences layered with real Pexels stock B-roll.

## Why this shape
Enforces real stock footage sourcing (never AI-generated B-roll) and audio-safe Video 2 cutaway placement via MCP.

## Shape & owning files
- `SKILL.md`: Folder-to-sequence setup, browser subagent Pexels download, `B-rolls` bin import, `V2` cover-fit placement.

## Connected to
- Joins: [premiere-pro-master-workflow](premiere-pro-master-workflow.md) (`clipper`), [premiere-pro-kinetic-podcast-reels](premiere-pro-kinetic-podcast-reels.md).

## If you change this
- **Hits:** `clipper/CONTEXT.md` and [export-and-clipper](../../processes/export-and-clipper.md).
- **Does not hit:** `03_audio` loudness targets or `HyperFrames` rendering.

## Surfaces
- Read by: `clipper` stage.

## See
- `../../../.agents/skills/premiere-pro-reels-pexels-broll/SKILL.md`
