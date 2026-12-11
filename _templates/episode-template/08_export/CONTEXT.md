# 08_export - Locked Platform Export & Final Delivery

One job: export at locked platform specs, verify the exported file, and deliver a copy to `Downloads`.

## Inputs
- Working (this run): `../07_review/output/check.md`
- Reference (every run): `../../../.agents/skills/premiere-pro-master-workflow/references/the-look.md` (§6)
- Reference (every run): `../../../.agents/skills/premiere-pro-master-workflow/references/premiere-playbook.md` (`Final`)

Do NOT load: rough-cut, color, or HyperFrames build skills.

## Process
1. Confirm `../07_review/output/check.md` starts with `pass`.
2. Export in Premiere Pro using locked platform specs (`1920x1080` / `3840x2160` or `1080x1920`, matched FPS, `-14 LUFS` / `-1.0 dBTP` if platform-locked).
3. Run `Final` verification: confirm file plays cleanly, duration/resolution match, and save a copy to `Downloads`.

## Outputs
- `export-receipt.md` -> `output/`

## Check
Exported file verified (resolution, FPS, audio, no black frames) and copied to `Downloads`. Write `output/check.md` starting with `pass` or `fail: <why>`.
