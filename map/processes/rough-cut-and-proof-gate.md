---
type: process
universe: live
status: verified
---

# rough-cut-and-proof-gate

**Input → Movement → Output:** Immutable raw footage (`01_intake`) → single-pass WhisperX transcription + narrative rough cut + proof gate → trimmable Premiere timeline + `transcript.json` + `edl.md`.

## Steps
1. Verify `01_intake/output/check.md` is `pass` ([premiere-pro-master-workflow](../objects/premiere-skills/premiere-pro-master-workflow.md) §01–02).
2. Run WhisperX once (`--device cpu --compute_type int8 --output_format json`) to generate word-aligned `transcript.json`.
3. Assemble story beats using [narrative-story-editing](../objects/premiere-skills/narrative-story-editing.md) and [youtube-retention-editing](../objects/premiere-skills/youtube-retention-editing.md) (or [premiere-pro-multicam-podcast-editing](../objects/premiere-skills/premiere-pro-multicam-podcast-editing.md) for multicam).
4. Enforce **proof gate**: confirm every cut is a real, trimmable clip (never a flat render).

## Consumes / Produces
- `consumes:` [premiere-pro-master-workflow](../objects/premiere-skills/premiere-pro-master-workflow.md), [narrative-story-editing](../objects/premiere-skills/narrative-story-editing.md), [youtube-retention-editing](../objects/premiere-skills/youtube-retention-editing.md), [premiere-pro-speed-editing](../objects/premiere-skills/premiere-pro-speed-editing.md)
- `produces:` `02_rough-cut/output/transcript.json`, `edl.md`, `finished-script.md`, `check.md`

## If you change this
- **Hits:** `02_rough-cut/CONTEXT.md`, `05_graphics` (consumes `transcript.json`), `clipper` (consumes `transcript.json`).
- **Does not hit:** `04_grade` color pipeline.
