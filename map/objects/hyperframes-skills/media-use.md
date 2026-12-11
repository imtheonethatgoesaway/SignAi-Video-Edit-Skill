---
type: skill-object
universe: live
status: verified
verified_at: 2026-12-12
source: ../../../.agents/skills/media-use/SKILL.md
---

# media-use

Media sourcing, generation, cutouts, color looks, and audio mixing for HyperFrames compositions (music, SFX, images, icons, voiceover, avatars, transcripts).

## Why this shape
Centralizes asset preparation and stylization inside HyperFrames without bloating the core render contract.

## Shape & owning files
- `SKILL.md`: Asset sourcing/generation, cutouts, color looks for dark/flat footage, placed-audio mixing.

## Connected to
- Joins: [hyperframes](hyperframes.md), [figma](figma.md).

## If you change this
- **Hits:** Asset prep in `05_graphics` (`5b Build`).
- **Does not hit:** Premiere Pro's `01_intake` camera footage or `03_audio` dialogue LUFS.

## Surfaces
- Read by: `05_graphics` when sourcing/preparing media inside HyperFrames.

## See
- `../../../.agents/skills/media-use/SKILL.md`
