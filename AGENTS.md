# Video Studio — ICM Workspace

Interpretable Context Methodology workspace for Adobe Premiere Pro + HeyGen HyperFrames video production, plus a System Map of all installed editing & motion-graphics skills.

## Routing

| Task | Go to |
|---|---|
| Understand the production pipeline & episode lifecycle | [CONTEXT.md](CONTEXT.md) |
| Start a new video / episode | Copy `_templates/episode-template/` to `episodes/<slug>/`, then run `uv run python -I _tools/index.py episodes` |
| Resume or check status of an episode | [episodes/_index.md](episodes/_index.md) |
| Read global look specs & Premiere playbook | [_shared/CONTEXT.md](_shared/CONTEXT.md) |
| Understand or edit Premiere / HyperFrames skills | [map/AGENTS.md](map/AGENTS.md) |
| Check what a skill/spec edit hits | [map/effects/CONTEXT.md](map/effects/CONTEXT.md) |
| Validate workspace links & graphs | `uv run python -I _tools/links.py` |

## Rules
- **Method and instance live apart:** Never edit `_templates/episode-template/` for a single video.
- **One home per fact:** Skill specs live in `.agents/skills/`. This workspace routes to them; it never duplicates them.
- **Check gates:** Every stage ends at a `check.md` (or human taste check in `07_review/`). Do not advance on `fail:`.
