---
name: premiere-pro-hyperframes-graphics
description: >-
  Default graphics and motion-graphics workflow for Adobe Premiere Pro using HeyGen HyperFrames.
  Use when designing, animating, rendering, or importing titles, lower thirds, kinetic typography,
  behind-subject frames/words, animated captions, callouts, charts, UI cards, transitions, or
  editorial backdrops as transparent alpha MOVs, RGBA PNG sequences, or MP4s via Premiere Pro MCP.
---

# Premiere Pro HyperFrames Graphics Workflow

Use **HeyGen HyperFrames** as the default graphics and motion-graphics engine for Adobe Premiere Pro edits instead of hand-building Essential Graphics MOGRTs, static PNG scripts, or repetitive `Crop` / `Transform` keyframe stacks. HyperFrames authors deterministic HTML/CSS/GSAP motion graphics, renders clean alpha-channel `.mov` stems (or `.mp4` backdrops), and hands off directly into Premiere Pro via MCP.

> **Read First:** Always read `/hyperframes`, `/hyperframes-cli`, and `/hyperframes-registry` before authoring or running HyperFrames CLI commands. Keep `C:\Users\Admin\.gemini\config\plugins\hyperframes` strictly read-only. See [Alpha Export & Premiere MCP Ingest Reference](./references/alpha-export-and-mcp-ingest.md) for launcher commands, HTML templates, and troubleshooting.
>
> **Pipeline Position (`05 · GRAPHICS + CAPTIONS` — `plan -> build -> converge`):**
> - **`5a Plan`:** Storyboard every graphic beat before scaffolding; reuse the single transcript from Step `02 · Rough cut` when present rather than re-transcribing.
> - **`5b Build`:** Author, render (`--format mov` / `--format mp4`), and place on Premiere tracks (`linkAudio: false`).
> - **`QA gate`:** Pass `lint`, `check --json`, `snapshot`, and `list_sequence_tracks` checks.
> - **`5c Converge`:** Fresh-eyes review; fix defects in at most **`1 review round`** (bump `_v2.mov`), then pass placed graphic timestamps to **Step `06 · SFX` (`automatic, from placed graphics`)**.

---

## Stage 1 — Lock Premiere Sequence Specs & Timing

1. **Verify Premiere MCP Connection:** Call `verify_premiere_connection` (`launchIfNeeded: false`). If `retry: false` and `userActionRequired: true`, display `nextStep` verbatim and stop until the user opens **Window > Extensions > MCP Bridge**.
2. **Inspect Target Sequence:** Call `list_sequences` and `list_sequence_tracks` to record:
   - Exact canvas dimensions (`1080×1920` vertical or `1920×1080` landscape).
   - Exact sequence frame rate (`timebase` -> pass to HyperFrames `--fps` and `data-fps`).
   - Occupied video/audio tracks and cue timestamps (`startTime`, `duration`) so graphics align frame-accurately.
3. **Sync Speech Timing (When Needed):** For word-synced captions, kinetic callouts, or beat-locked reveals, reuse the Step `02` **WhisperX** word-aligned JSON (or run local `whisperx <media> --model small --device cpu --compute_type int8 --output_format json --output_dir assets` via `D:\uv\bin\whisperx.exe`) to generate `wav2vec2` forced-aligned word timestamps in `assets/<stem>.json`.

---

## Stage 2 — Scaffold & Registry-First Authoring

Run every HyperFrames CLI command via the installed plugin launcher from a project graphics subfolder (e.g., `<ProjectRoot>\HyperFrames\<pack>`), never from inside the plugin folder:

```powershell
node "C:\Users\Admin\.gemini\config\plugins\hyperframes\skills\hyperframes\scripts\plugin-cli.mjs" <command>
```

1. **Pre-Flight Environment Check:** Run `doctor --json`. Confirm Chrome and FFmpeg/FFprobe report `ok`; surface any missing prerequisite hint immediately.
2. **Initialize Project:** Run `init <dir> --skip-skills --skill=hyperframes` inside `<ProjectRoot>\HyperFrames\<pack>`.
3. **Search the Registry Before Hand-Coding:** Query the ~450-item catalog before building any named visual, transition, lower third, caption style, chart, or card:
   - `catalog --query "<effect or style>" --json`
   - `add <name> --json`
4. **Match Brand & Fonts:** Only bundled fonts resolve by name (`Inter`, `Montserrat`, `Outfit`, `Oswald`, `Playfair Display`, `JetBrains Mono`, etc.). Any custom brand font (e.g., `CoolVetica`, `Kunstler Script`) must live in `assets/fonts/` and be declared with `@font-face`.

---

## Stage 3 — Alpha-Safe & Multi-Layer Composition Rules

Follow the HyperFrames render contract (`class="clip"`, `data-start`, `data-duration`, `window.__timelines["<id>"]`, `gsap.fromTo`, no CSS `transform` on GSAP-animated elements, asset paths `assets/...` with no leading `/`).

1. **Keep Overlay Roots Transparent:** For lower thirds, callouts, captions, UI cards, and behind-subject layers, keep `html`, `body`, and `#root` completely transparent (`background: transparent`) so the underlying Premiere footage/speaker stays visible. Put solid colors or gradients only inside an opaque full-frame backdrop layer (`v1_backdrops.html`).
2. **Separate Multi-Track Stems for Rotoscoped/Keyed Sandwiches:** When graphics wrap both behind and in front of a keyed/rotoscoped speaker (`V3`), author all graphics in **one synced HyperFrames project** using separate sub-compositions per Premiere track role so timing previews together and each layer renders independently with `-c compositions/<layer>.html`:
   - `compositions/v1_backdrops.html` -> `V1` (opaque backdrops / tinted panels)
   - `compositions/v2_behind_subject.html` -> `V2` (transparent alpha: `5px` editorial frames, oversized behind-subject split text)
   - `compositions/v4_captions.html` -> `V4` (transparent alpha: foreground box reveals, word-synced captions)
   - `compositions/v5_hero_callouts.html` -> `V5` (transparent alpha: script hero words, UI callouts)
3. **Respect Safe Areas:** Keep primary motion/graphics within the **90% action-safe** zone and captions/key text within the **80% title-safe** zone (`y <= 1248`, at least `672px` from the bottom on `1080×1920` Reels/Shorts). Never draw guide boxes into the render.
4. **Parametrize Reusable Packs:** Declare `data-composition-variables` on `<html>` (copy, accent color, logo `src`) so variations can be batch-rendered with `--variables` or `--batch rows.json`.

---

## Stage 4 — Validate & Visually Inspect Before Rendering

1. **Lint & Check:** Run `lint` and `check --json`. Fix every error and weigh every warning (e.g., `sweep_static`, contrast, or layout overflow warnings).
2. **Visual Frame Inspection:** Run `snapshot` (`--at`, `--range`, or `--composition compositions/<layer>.html`) and inspect the generated PNGs under `.hyperframes/artifacts/snapshots/` to verify alpha framing, font loading, spacing, and safe margins.
3. **Optional Live Review:** Run `preview --background` (check HTTP 200) and share the Studio URL (`http://localhost:<port>/#project/<name>`) when the user wants interactive review before encoding.

---

## Stage 5 — Premiere-Ready Rendering

Match `--fps` and composition dimensions (`data-width` × `data-height`) strictly to the target Premiere Pro sequence:

- **Transparent Overlays / Captions / Behind-Subject Stems (`V2`, `V4`, `V5`, or standard `V3+` overlays):**
  ```powershell
  render -c compositions/v2_behind_subject.html --format mov --fps <seqFps> --quality delivery -o renders/v2_behind_subject_v1.mov
  ```
  *(Use `--format png-sequence` as an RGBA fallback for frame-by-frame compositing if needed.)*
- **Opaque Full-Frame Backdrops / Title Cards (`V1` or standalone cards):**
  ```powershell
  render -c compositions/v1_backdrops.html --format mp4 --fps <seqFps> --quality delivery -o renders/v1_backdrops_v1.mp4
  ```
- **Parametrized Graphic Packs:** Use `render --batch rows.json --format mov --fps <seqFps> --quality delivery -o "renders/{name}_v1.mov"`.
- **Verify Outputs:** Confirm every rendered file is non-empty and matches sequence resolution, FPS, and expected duration (via `ffprobe` when installed).

---

## Stage 6 — Audio-Safe MCP Ingest & Versioned Iteration

1. **Organize in a `Graphics` Bin:** Check `list_project_items` (`includeBins: true`). Create `"Graphics"` with `create_bin` if missing, then import rendered `.mov` / `.mp4` files via `import_media` (`binName: "Graphics"`).
2. **Place Audio-Safe Clips:** Call `add_to_timeline` on the target video track (`trackIndex: 2` / `Video 3` for standard A-roll+B-roll edits, or exact sandwich tracks `V1`/`V2`/`V4`/`V5` for rotoscoped edits) with **`linkAudio: false`** and `insertMode: "overwrite"` so `Audio 1` dialogue is never overwritten.
3. **Never Overwrite Open Files in Place:** Premiere Pro locks imported `.mov`/`.mp4`/`.png` files on disk while the project is open. On every HyperFrames revision, bump the version suffix (`_v2.mov`, `_v3.mov`), import the new version, and replace the timeline clip.
4. **Verify & Hand Off:** Run `list_sequence_tracks` and `get_clip_properties` to confirm exact track placement, timing, and `100%` scale. Leave the project open without auto-saving `.prproj` so the user can review and press `Ctrl+S`.

---

### Companion Skills
- [Premiere Pro Master Workflow](../premiere-pro-master-workflow/SKILL.md) — End-to-end production pipeline.
- [Premiere Pro Kinetic Podcast Reels](../premiere-pro-kinetic-podcast-reels/SKILL.md) — Two-tone 9:16 editorial reels powered by HyperFrames stems.
- [Premiere Pro AI Rotoscoping](../premiere-pro-ai-rotoscoping/SKILL.md) — Local GPU RVM cutouts layered between HyperFrames stems.
- [Premiere Pro Reels & Pexels B-Roll](../premiere-pro-reels-pexels-broll/SKILL.md) — Real Pexels stock B-roll (`V2`) paired with HyperFrames graphics (`V3+`).
- [Premiere Pro Speed Editing](../premiere-pro-speed-editing/SKILL.md) — Shortcuts, Reusables projects, and proxy workflows.
