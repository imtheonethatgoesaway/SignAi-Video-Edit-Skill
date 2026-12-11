---
type: process
universe: live
status: verified
---

# hyperframes-graphics-loop

**Input → Movement → Output:** Word-aligned `transcript.json` + `finished-script.md` → `5a Plan -> 5b Build -> QA gate -> 5c Converge` (`1 review round` max) → alpha MOV / RGBA PNG / MP4 stems placed on Premiere `V2–V5`.

## Steps
1. **5a Plan:** Map visual cues to `transcript.json` timestamps (`graphics-plan.md`).
2. **5b Build:** Check [hyperframes-registry](../objects/hyperframes-skills/hyperframes-registry.md) first, build in [hyperframes](../objects/hyperframes-skills/hyperframes.md) + [hyperframes-cli](../objects/hyperframes-skills/hyperframes-cli.md) (optionally with [media-use](../objects/hyperframes-skills/media-use.md), [figma](../objects/hyperframes-skills/figma.md), or [premiere-pro-ai-rotoscoping](../objects/premiere-skills/premiere-pro-ai-rotoscoping.md)).
3. **Import & QA gate:** Place stems on `V2–V5` via [premiere-pro-hyperframes-graphics](../objects/premiere-skills/premiere-pro-hyperframes-graphics.md).
4. **5c Converge:** One fresh-eyes review round max; write `placed-graphics.md` for `06_sfx`.

## Consumes / Produces
- `consumes:` [premiere-pro-hyperframes-graphics](../objects/premiere-skills/premiere-pro-hyperframes-graphics.md), [hyperframes](../objects/hyperframes-skills/hyperframes.md), [hyperframes-cli](../objects/hyperframes-skills/hyperframes-cli.md), [hyperframes-registry](../objects/hyperframes-skills/hyperframes-registry.md)
- `produces:` `05_graphics/output/graphics-plan.md`, `placed-graphics.md`, `check.md`

## If you change this
- **Hits:** `05_graphics/CONTEXT.md` and `06_sfx/CONTEXT.md` (`placed-graphics.md` timestamps).
- **Does not hit:** `01_intake`, `03_audio` dialogue EQ, or `04_grade`.
