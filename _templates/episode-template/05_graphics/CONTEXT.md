# 05_graphics - HyperFrames Graphics & Captions

One job: run `5a Plan -> 5b Build -> QA gate -> 5c Converge` (max 1 fresh-eyes review round) using HeyGen HyperFrames and import stems into Premiere Pro.

## Inputs
- Working (this run): `../02_rough-cut/output/transcript.json`, `../02_rough-cut/output/finished-script.md`, `../04_grade/output/check.md`
- Reference (every run): `../../../.agents/skills/premiere-pro-hyperframes-graphics/SKILL.md`
- Reference (every run): `../../../.agents/skills/hyperframes/SKILL.md`
- Reference (as needed): `hyperframes-cli`, `hyperframes-registry`, `media-use`, `figma`, `premiere-pro-ai-rotoscoping`

Do NOT load: audio mixing, color grading, or rough-cut assembly skills.

## Process
1. Confirm `../04_grade/output/check.md` starts with `pass`.
2. **5a Plan:** Write storyboard/cue list in `output/graphics-plan.md` synced to `transcript.json` timestamps.
3. **5b Build:** Build and render HyperFrames stems (alpha MOV / RGBA PNG / MP4) and import to Premiere `V2–V5`.
4. **QA gate + 5c Converge:** Check frame alignment and legibility (`1 review round` max); log placed `V2–V5` timestamps in `output/placed-graphics.md`.

## Outputs
- `graphics-plan.md` -> `output/`
- `placed-graphics.md` -> `output/`

## Check
QA gate green: stems aligned to transcript, no clipping/overlap, `1 review round` max. Write `output/check.md` starting with `pass` or `fail: <why>`.
