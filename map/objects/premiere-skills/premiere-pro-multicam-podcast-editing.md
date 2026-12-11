---
type: skill-object
universe: live
status: verified
verified_at: 2026-12-12
source: ../../../.agents/skills/premiere-pro-multicam-podcast-editing/SKILL.md
---

# premiere-pro-multicam-podcast-editing

End-to-end Premiere Pro multi-camera podcast and interview editing workflow (sync, live angle switching, split-screen, and 9:16 Auto Reframe).

## Why this shape
Keeps multi-cam source nesting and angle-switching mechanics isolated so single-cam edits never pay the context cost.

## Shape & owning files
- `SKILL.md`: Multi-Camera Source Sequence sync, 1/2/3 live switching, Rolling Edits, nested split-file fixes, Auto Reframe.

## Connected to
- Joins: [premiere-pro-master-workflow](premiere-pro-master-workflow.md) (`02_rough-cut`), [premiere-pro-lumetri-color-grading](premiere-pro-lumetri-color-grading.md).

## If you change this
- **Hits:** `02_rough-cut` and `04_grade` for `format: podcast` episodes.
- **Does not hit:** Single-camera `format: reel` B-roll workflows.

## Surfaces
- Read by: `02_rough-cut` (`format: podcast`).

## See
- `../../../.agents/skills/premiere-pro-multicam-podcast-editing/SKILL.md`
