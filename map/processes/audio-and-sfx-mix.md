---
type: process
universe: live
status: verified
---

# audio-and-sfx-mix

**Input → Movement → Output:** Trimmed rough-cut dialogue + `placed-graphics.md` (`V2–V5` timestamps) → measured dialogue polish (`03_audio`) + graphic-synced SFX & optional `-20 dB` music (`06_sfx`) → mastered mix within `-6 dBFS` ceiling.

## Steps
1. **03_audio:** Polish dialogue with [premiere-pro-audio-mixing](../objects/premiere-skills/premiere-pro-audio-mixing.md) to `-17 LUFS -> -6 dBFS`.
2. **06_sfx:** Sync risers, hits, and foley to `placed-graphics.md` via [cinematic-sound-design](../objects/premiere-skills/cinematic-sound-design.md).
3. **PASS (opt-in):** Lay `-20 dB` music bed only if requested.

## Consumes / Produces
- `consumes:` [premiere-pro-audio-mixing](../objects/premiere-skills/premiere-pro-audio-mixing.md), [cinematic-sound-design](../objects/premiere-skills/cinematic-sound-design.md), [premiere-pro-master-workflow](../objects/premiere-skills/premiere-pro-master-workflow.md)
- `produces:` `03_audio/output/audio-report.md`, `06_sfx/output/sfx-cue-sheet.md`, `check.md`

## If you change this
- **Hits:** `03_audio/CONTEXT.md`, `06_sfx/CONTEXT.md`, and `08_export` loudness compliance (`-14 LUFS` / `-1.0 dBTP`).
- **Does not hit:** `04_grade` or `05_graphics` visual layout.
