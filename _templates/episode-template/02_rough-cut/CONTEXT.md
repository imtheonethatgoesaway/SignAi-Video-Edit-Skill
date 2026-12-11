# 02_rough-cut - WhisperX Transcription, Rough Cut & Proof Gate

One job: transcribe once via WhisperX, assemble the story rough cut, and verify the proof gate (real, trimmable clips).

## Inputs
- Working (this run): `../01_intake/output/intake-manifest.md` and `../01_intake/output/check.md`
- Reference (every run): `../../../.agents/skills/premiere-pro-master-workflow/references/premiere-playbook.md` (§02 & `proof gate`)
- Reference (as needed): `../../../.agents/skills/narrative-story-editing/SKILL.md`, `../../../.agents/skills/youtube-retention-editing/SKILL.md`, `../../../.agents/skills/premiere-pro-speed-editing/SKILL.md`

Do NOT load: color grading, audio mastering, or HyperFrames graphics skills.

## Process
1. Confirm `../01_intake/output/check.md` starts with `pass`.
2. Transcribe once via WhisperX (`--device cpu --compute_type int8 --output_format json`) to produce word-aligned JSON.
3. Build EDL + finished script and assemble real, trimmable clips in Premiere Pro (never a flat render).

## Outputs
- `transcript.json` -> `output/`
- `edl.md` -> `output/`
- `finished-script.md` -> `output/`

## Check
Proof gate: verify every timeline cut is measured and built from real, trimmable clips (no flat render). Write `output/check.md` starting with `pass` or `fail: <why>`.
