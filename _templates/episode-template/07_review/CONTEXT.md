# 07_review - Human Taste-Only Review

One job: pause for human taste review after all technical gates are green.

## Inputs
- Working (this run): `../06_sfx/output/check.md`
- Reference (every run): `../../../.agents/skills/premiere-pro-master-workflow/references/premiere-playbook.md`

Do NOT load: technical mixing, grading, or HyperFrames build docs unless a taste change requires jumping back to a stage.

## Process
1. Confirm `../06_sfx/output/check.md` starts with `pass`.
2. Leave the `.prproj` open and unsaved for user review.
3. Record any taste notes in `output/review-notes.md`.

## Outputs
- `review-notes.md` -> `output/`

## Check
Human reviewer approves taste/pacing and writes (or confirms) `output/check.md` starting with `pass` or `fail: <why>`.
