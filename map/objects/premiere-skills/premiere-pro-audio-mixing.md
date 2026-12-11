---
type: skill-object
universe: live
status: verified
verified_at: 2026-12-12
source: ../../../.agents/skills/premiere-pro-audio-mixing/SKILL.md
---

# premiere-pro-audio-mixing

Broadcast-grade Premiere Pro dialogue mixing and loudness mastering workflow (`-23 LUFS` match, EQ, Auto-Ducking, `-14 LUFS` export).

## Why this shape
Provides repeatable Essential Sound + Audio Track Mixer + Hard Limiter steps so dialogue clarity and loudness pass measured gates.

## Shape & owning files
- `SKILL.md`: Essential Sound Auto-Match, Parametric EQ (`HPF`, `300 Hz` mud cut), Remix Tool, Submixes, Hard Limiter + Loudness Meter.

## Connected to
- Joins: [premiere-pro-master-workflow](premiere-pro-master-workflow.md) (`03_audio`), [cinematic-sound-design](cinematic-sound-design.md).

## If you change this
- **Hits:** `03_audio/CONTEXT.md`, [audio-and-sfx-mix](../../processes/audio-and-sfx-mix.md).
- **Does not hit:** `05_graphics` visual stems or `04_grade`.

## Surfaces
- Read by: `03_audio` stage.

## See
- `../../../.agents/skills/premiere-pro-audio-mixing/SKILL.md`
