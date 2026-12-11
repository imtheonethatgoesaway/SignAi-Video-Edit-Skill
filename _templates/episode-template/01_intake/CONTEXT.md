# 01_intake - Immutable Footage Intake

One job: copy raw camera/screen-recording footage into immutable storage without modifying originals.

## Inputs
- Working (this run): raw source path provided by user
- Reference (every run): `../../../.agents/skills/premiere-pro-master-workflow/references/premiere-playbook.md` (§01)

Do NOT load: other stages, `the-look.md`, HyperFrames skills, audio/grade skills.

## Process
1. If raw source path is missing or empty, stop and ask for it.
2. Copy (never move or overwrite) raw footage into `output/01_Footage/` (or `<ProjectRoot>\01_Footage\` per Playbook §01).
3. Record file count and source path in `output/intake-manifest.md`.

## Outputs
- `01_Footage/` -> `output/`
- `intake-manifest.md` -> `output/`

## Check
Script or agent verifies file count and byte sizes match source, then writes `output/check.md` with first line `pass` or `fail: <why>`.
