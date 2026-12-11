---
type: skill-object
universe: leftover
status: verified
verified_at: 2026-12-12
source: ../../../.agents/skills/davinci-resolve-youtube-editing/SKILL.md
---

# davinci-resolve-youtube-editing

End-to-end DaVinci Resolve YouTube editing workflow (Media Pool, Fairlight EQ, Deliver 4K export).

## Why this shape
Preserved for projects where the App Selector overrides `Premiere · default` to `Resolve`.

## Shape & owning files
- `SKILL.md`: Media Pool, A/B-roll assembly, Dynamic Zoom, primary color, Fairlight EQ, Deliver page.

## Connected to
- Joins: [premiere-pro-master-workflow](premiere-pro-master-workflow.md) (`App Selector: Resolve`).

## If you change this
- **Hits:** Episodes with `app: resolve` in `CONTEXT.md`.
- **Does not hit:** Default `app: premiere` episodes or Premiere MCP playbooks.

## Surfaces
- Read by: `app: resolve` overrides only (`leftover` universe).

## See
- `../../../.agents/skills/davinci-resolve-youtube-editing/SKILL.md`
