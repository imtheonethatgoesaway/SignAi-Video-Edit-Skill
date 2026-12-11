---
type: skill-object
universe: live
status: verified
verified_at: 2026-12-12
source: ../../../.agents/skills/premiere-pro-master-workflow/SKILL.md
---

# premiere-pro-master-workflow

Canonical 8-stage end-to-end video production manual (`READ 1: The Look` → `READ 2: App Playbook`, `Premiere · default`).

## Why this shape
Separates app-agnostic style/numbers (`the-look.md`) from Premiere-specific execution (`premiere-playbook.md`) so the pipeline stays consistent across formats and apps.

## Shape & owning files
- `SKILL.md`: 8-step table (`01`–`08` + `proof gate`, `Final`, `Clipper`) and integrated craft sections (`1–12`).
- `references/the-look.md`: style, LUFS/dBFS numbers, export specs (`READ 1`).
- `references/premiere-playbook.md`: Premiere MCP / UI execution (`READ 2`).

## Connected to
- Owns: `01_intake` through `08_export` and `clipper` stage sequencing.
- Joins: all specialist Premiere skills and [hyperframes](../hyperframes-skills/hyperframes.md) via [premiere-pro-hyperframes-graphics](premiere-pro-hyperframes-graphics.md).

## If you change this
- **Hits:** Every stage `CONTEXT.md` in `_templates/episode-template/`, [rough-cut-and-proof-gate](../../processes/rough-cut-and-proof-gate.md), [audio-and-sfx-mix](../../processes/audio-and-sfx-mix.md), [export-and-clipper](../../processes/export-and-clipper.md).
- **Does not hit:** Standalone HyperFrames HTML rendering internals (`hyperframes-cli`).

## Surfaces
- Read by: all episode pipeline stages (`_shared/CONTEXT.md`).

## See
- `../../../.agents/skills/premiere-pro-master-workflow/SKILL.md`
