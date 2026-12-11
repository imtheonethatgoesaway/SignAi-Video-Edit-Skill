# 06_sfx - Placed-Graphics SFX & Optional Music Bed

One job: generate SFX directly from placed graphics (`V2–V5` timestamps) and optionally lay a `-20 dB` music bed.

## Inputs
- Working (this run): `../05_graphics/output/placed-graphics.md` and `../05_graphics/output/check.md`
- Reference (every run): `../../../.agents/skills/cinematic-sound-design/SKILL.md`
- Reference (every run): `../../../.agents/skills/premiere-pro-master-workflow/references/the-look.md` (§2)

Do NOT load: rough-cut, color grading, or HyperFrames build skills.

## Process
1. Confirm `../05_graphics/output/check.md` starts with `pass`.
2. Place risers, hits, and subtle foley synced to `placed-graphics.md` (`V2–V5` timestamps).
3. **PASS (opt-in only):** If music bed is requested, lay flat `-20 dB` music bed with dialogue headroom preserved.

## Outputs
- `sfx-cue-sheet.md` -> `output/`

## Check
Every `V2–V5` graphic cue has matching SFX or intentional silence, and master mix stays within `-6 dBFS` ceiling. Write `output/check.md` starting with `pass` or `fail: <why>`.
