# clipper - 9:16 Short-Form Re-Entry

One job: extract 9:16 vertical clips from a finished long-form episode and route them into their own reel pipeline (re-entering at `01_intake`).

## Inputs
- Working (this run): `../08_export/output/export-receipt.md` and `../02_rough-cut/output/transcript.json`
- Reference (as needed): `../../../.agents/skills/premiere-pro-reels-pexels-broll/SKILL.md`, `../../../.agents/skills/premiere-pro-kinetic-podcast-reels/SKILL.md`, `../../../.agents/skills/premiere-pro-multicam-podcast-editing/SKILL.md`

Do NOT load: long-form grading or full master workflow unless re-entering at `01_intake`.

## Process
1. Identify high-retention moments from `transcript.json` using `video-storytelling-scriptwriting` hook rules.
2. Stamp a new episode folder from `_templates/episode-template/` with `format: reel` and re-enter at `01_intake`.
3. Log spawned reel slugs in `output/clipped-reels.md`.

## Outputs
- `clipped-reels.md` -> `output/`

## Check
Each spawned reel episode exists in `episodes/` with `format: reel` and valid `01_intake/` input. Write `output/check.md` starting with `pass` or `fail: <why>`.
