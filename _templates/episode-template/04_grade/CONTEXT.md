# 04_grade - Camera-Only Lumetri Color Grade

One job: balance exposure, white balance, and shot-matching on camera footage. Skip for `TikTok/raw` & `screen rec`.

## Inputs
- Working (this run): `../03_audio/output/check.md` and `../CONTEXT.md` (`format:`)
- Reference (every run): `../../../.agents/skills/premiere-pro-lumetri-color-grading/SKILL.md`
- Reference (every run): `../../../.agents/skills/premiere-pro-master-workflow/references/the-look.md`

Do NOT load: audio mixing, HyperFrames graphics, or rough-cut skills.

## Process
1. Confirm `../03_audio/output/check.md` starts with `pass`. If episode is `TikTok/raw` or `screen rec`, skip grading and write `output/check.md` as `pass (skipped: raw/screen-rec)`.
2. Balance Luma Waveform, RGB Parade, and Vectorscope skin-tone line; match multi-cam angles via Comparison View.
3. Apply Adjustment Layer global look + subtle film grain if specified.

## Outputs
- `grade-notes.md` -> `output/`

## Check
Lumetri scopes balanced and camera shots matched. Write `output/check.md` starting with `pass` or `fail: <why>`.
