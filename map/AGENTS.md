# Skills System Map

Walkable map of all installed Premiere Pro, video-editing, and HeyGen HyperFrames skills. The skill folders themselves remain the source of truth; this map never copies their content.

## Routing
- How to walk, universes & rules: [CONTEXT.md](CONTEXT.md)
- Schema & node types: [_meta/schema.md](_meta/schema.md)
- Premiere & editing skills: [objects/premiere-skills/_index.md](objects/premiere-skills/_index.md)
- HyperFrames skills: [objects/hyperframes-skills/_index.md](objects/hyperframes-skills/_index.md)
- Core repeating processes: [processes/_index.md](processes/_index.md)
- Change-impact index ("what breaks if I edit X?"): [effects/CONTEXT.md](effects/CONTEXT.md)

## Name Collisions (Read First)
- **Master pipeline vs. specialist skills:** `premiere-pro-master-workflow` is the orchestrating 8-stage manual (`READ 1: the-look.md` → `READ 2: premiere-playbook.md`). Specialist skills (`premiere-pro-audio-mixing`, `premiere-pro-lumetri-color-grading`, etc.) are loaded only at their matching stage.
- **HyperFrames plugin vs. Premiere bridge:** `hyperframes` (in `plugins/hyperframes/skills/`) is the HTML-to-Video engine; `premiere-pro-hyperframes-graphics` (in `config/skills/`) is the Premiere Pro import/compositing bridge (`5a Plan -> 5b Build -> QA gate -> 5c Converge`).
- **Premiere vs. Resolve:** `Premiere · default` is `live`. `davinci-resolve-youtube-editing` is `leftover` (only active when explicitly overriding the app selector to `Resolve`).
