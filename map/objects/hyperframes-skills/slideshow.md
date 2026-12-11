---
type: skill-object
universe: live
status: verified
verified_at: 2026-12-12
source: ../../../.agents/skills/slideshow/SKILL.md
---

# slideshow

Builds live-presented HyperFrames decks (`hyperframes present` with fragment reveals, branching hotspots, and presenter notes) instead of rendered video.

## Why this shape
Separates live presentation mode from video-render timelines so deck requests don't pollute rendered-video contracts.

## Shape & owning files
- `SKILL.md`: Slides, fragment reveals, hotspots, presenter mode.

## Connected to
- Joins: [hyperframes](hyperframes.md).

## If you change this
- **Hits:** Live deck workflows (`hyperframes present`).
- **Does not hit:** Premiere Pro video pipeline (`01_intake`–`08_export`).

## Surfaces
- Read by: standalone deck requests.

## See
- `../../../.agents/skills/slideshow/SKILL.md`
