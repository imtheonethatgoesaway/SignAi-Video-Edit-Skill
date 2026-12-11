# 03_audio - Dialogue Polish & Loudness

One job: polish dialogue and hit measured loudness targets (`-17 LUFS -> -6 dBFS`, or `-14 LUFS` / `-1.0 dBTP` at export if platform-locked).

## Inputs
- Working (this run): `../02_rough-cut/output/check.md`
- Reference (every run): `../../../.agents/skills/premiere-pro-master-workflow/references/the-look.md`
- Reference (every run): `../../../.agents/skills/premiere-pro-audio-mixing/SKILL.md`

Do NOT load: rough-cut scriptwriting, color grading, or HyperFrames graphics skills.

## Process
1. Confirm `../02_rough-cut/output/check.md` starts with `pass`.
2. Auto-Match multi-speaker dialogue, apply Parametric EQ (HPF + 300 Hz mud cut + Vocal Enhancer), and route submixes/Hard Limiter.
3. Measure integrated LUFS and true peak; log measurements in `output/audio-report.md`.

## Outputs
- `audio-report.md` -> `output/`

## Check
Measured loudness hits `-17 LUFS` / `-6 dBFS` ceiling. Write `output/check.md` starting with `pass` or `fail: <why>`.
