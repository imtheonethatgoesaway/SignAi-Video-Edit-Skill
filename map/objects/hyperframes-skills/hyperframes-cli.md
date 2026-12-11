---
type: skill-object
universe: live
status: verified
verified_at: 2026-12-12
source: ../../../.agents/skills/hyperframes-cli/SKILL.md
---

# hyperframes-cli

HyperFrames CLI reference for scaffolding, frame checks, timeline edits, previewing, rendering, sharing, and failure recovery.

## Why this shape
Separates CLI flags, JSON schema, and render-recovery commands from creative composition rules.

## Shape & owning files
- `SKILL.md`: `hyperframes` CLI commands (`scaffold`, `check`, `preview`, `render`, `share`) and JSON recovery.

## Connected to
- Joins: [hyperframes](hyperframes.md), [premiere-pro-hyperframes-graphics](../premiere-skills/premiere-pro-hyperframes-graphics.md).

## If you change this
- **Hits:** `5b Build` and `QA gate` frame-check commands in [hyperframes-graphics-loop](../../processes/hyperframes-graphics-loop.md).
- **Does not hit:** Premiere Pro timeline editing or audio mixing.

## Surfaces
- Read by: `05_graphics` stage when running CLI commands.

## See
- `../../../.agents/skills/hyperframes-cli/SKILL.md`
