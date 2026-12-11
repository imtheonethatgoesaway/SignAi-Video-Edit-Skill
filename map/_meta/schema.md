# System Map Schema

Closed node types for `map/`:

## 1. `skill-object` (`objects/<cluster>/<slug>.md`)
Frontmatter:
- `type: skill-object`
- `universe: live | leftover | ghost`
- `status: verified | stub | stale`
- `verified_at: YYYY-MM-DD`
- `source: <absolute path to SKILL.md>`

Required sections:
1. Summary (one sentence)
2. Why this shape
3. Shape & owning files
4. Connected to
5. If you change this (`Hits` / `Does not hit`)
6. Surfaces
7. See

## 2. `process` (`processes/<slug>.md`)
Frontmatter:
- `type: process`
- `universe: live | leftover`
- `status: verified | stub`

Required sections:
- Input → Movement → Output
- Numbered steps with citations
- `consumes:` / `produces:`
- `Hits` / `Does not hit`
