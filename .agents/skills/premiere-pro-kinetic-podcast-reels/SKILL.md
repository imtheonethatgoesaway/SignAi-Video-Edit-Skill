---
name: premiere-pro-kinetic-podcast-reels
description: >-
  Stylized 9:16 viral podcast reel editing workflow combining HeyGen HyperFrames motion graphics
  with Adobe Premiere Pro compositing. Use this skill when designing or building graphic-heavy,
  editorial podcast reels—generating alternating two-tone backdrops, behind-subject 5px frames,
  split-layer wrap text, kinetic box reveals, transcript-synced captions, and hero script callouts
  in HeyGen HyperFrames as transparent alpha MOV stems, then compositing in Premiere Pro with
  Ultra Key / RVM subject extraction, Noise + Long Shadow + Vivid Light grunge polish, and Simple
  Parametric EQ music carving.
---

# Premiere Pro Kinetic Podcast Reels Workflow

A stylized, high-depth 9:16 podcast reel workflow combining **HeyGen HyperFrames** (default graphics engine) with **Adobe Premiere Pro** subject keying/compositing, tactile film polish, and vocal EQ carving.

## 1. Lock a Two-Tone Editorial System & Font Pairing

- **Color System:** Pick one primary brand color + clean neutral (e.g., **Deep Maroon `#800000`** + **White**) and alternate backdrops across scenes (optionally dropping in a tinted movie/web-series clip on `V1` for visual contrast).
- **Font Pairing:** Pair a crisp geometric sans-serif (e.g., **CoolVetica Regular**) for supporting captions with an expressive script font (e.g., **Kunstler Script**) for oversized featured words. Place non-bundled fonts in HyperFrames `assets/fonts/` and declare `@font-face` in `<style>`.
- **Invert cleanly:** Declare brand variables (`data-composition-variables`) in HyperFrames so box fills, text colors, and `5px` frame lines invert consistently across maroon vs. white scenes.

## 2. Extract & Soften the Subject (`Ultra Key` / RVM + Track Depth)

1. Place your green-screen (`Ultra Key`) or AI-rotoscoped (`seg_XX_roto.mov`) speaker clip on **`V3`** above the `V1` backdrop and `V2` behind-subject HyperFrames stem.
2. For green screen, apply **`Ultra Key`**, sample the green background with the **Eyedropper**, and adjust **Matte Cleanup** parameters slightly to soften edges so the cutout blends naturally.
3. Layer `V2` HyperFrames frames/text **below** `V3` and `V4`/`V5` HyperFrames captions/callouts **above** `V3` for instant foreground/background depth.

## 3. Author Synced Layer Stems in HeyGen HyperFrames (`V1`, `V2`, `V4`, `V5`)

Author all editorial graphics inside **one synced HyperFrames project** (using `/hyperframes`, `/hyperframes-cli`, `/hyperframes-registry`, and `premiere-pro-hyperframes-graphics`) so timing previews together and each Premiere track renders cleanly via `-c compositions/<layer>.html`:

- **`V1` Backdrops (`compositions/v1_backdrops.html` -> `--format mp4`):** Alternating `#800000` Deep Maroon and `#FFFFFF` / `#F6F3ED` Off-White backgrounds with subtle studio radial shading.
- **`V2` Behind-Subject Graphics (`compositions/v2_behind_subject.html` -> `--format mov` alpha, transparent `#root`):** Single-layer `5px` 4-sided editorial frames (with CSS/mask horizontal text-band knockouts) and oversized split-layer text wraps moving smoothly via GSAP (`fromTo`, `power3.out` / `power4.out`).
- **`V4` Foreground Captions & Box Reveals (`compositions/v4_captions.html` -> `--format mov` alpha, transparent `#root`):** Word-by-word voiceover-synced captions using **WhisperX** forced-aligned word timings (`whisperx <audio> --model small --device cpu --compute_type int8 --output_format json`), `clip-path` left-to-right box reveals, anchor-edge scale boxes, and smooth top-to-bottom sentence transitions (staying above `y = 1248` / `>= 672px` from bottom).
- **`V5` Hero Script Callouts (`compositions/v5_hero_callouts.html` -> `--format mov` alpha, transparent `#root`):** Oversized `Kunstler Script` accent words positioned cleanly below subtitle boxes (optionally set `V5` Blend Mode -> **`Color Dodge`** in Premiere over dark maroon scenes).

## 4. Validate, Render & Import Into Premiere Pro via MCP

1. Run `lint`, `check --json`, and `snapshot` across each layer composition (`--fps` matched to the Premiere sequence, e.g., `24` or `30`).
2. Render `V2`, `V4`, and `V5` with `--format mov --quality delivery` (ProRes 4444 alpha) and `V1` with `--format mp4 --quality delivery`. Always bump version suffixes (`_v2.mov`) if re-rendering while Premiere is open.
3. Import into a `"Graphics"` bin via `import_media` and place onto `V1`, `V2`, `V4`, and `V5` via `add_to_timeline` with **`linkAudio: false`** so `A1` dialogue stays 100% untouched.

## 5. Apply the 3-Layer Cinematic Polish Stack in Premiere Pro

1. **`Noise` (~`15%`):** Apply to one `V3` subject clip and copy-paste across every subject layer so cutouts look organically filmed rather than digitally sterile.
2. **`Long Shadow` (e.g., Film Impact `FI: Long Shadow FX`):** Apply and paste across every `V3` subject layer—tint the shadow to a **dark shade of your palette** (deep dark maroon, never pure black), set **`Alpha Fall-off = 100%`**, lengthen the shadow, and dial down opacity so the subject feels grounded against `V1`/`V2`.
3. **Top-Track Grunge / Film Grain (`V6`):** Place a film-grain texture (e.g., `Texturelabs_Grunge_351M.jpg`) on the very **top track** spanning the full edit, set **Blend Mode → `Vivid Light`**, and lower opacity until it is *felt rather than seen*.

## 6. Carve Music Around Voice (`Simple Parametric EQ`)

- Place emotional underscore music on the timeline, apply **`Simple Parametric EQ`**, and set **`Q = 4`** with **`Boost = -10 dB`** to carve competing vocal frequencies out of the music bed.
- Lower overall music clip volume to **`-10 dB`** so dialogue remains effortless to hear.

For exact track-stacking order, HyperFrames render recipes, and manual Premiere fallback parameters, see [Effects, Parameters & Recipes Reference](./references/effects-and-recipes.md).

### Companion Skills
- [Premiere Pro HyperFrames Graphics](../premiere-pro-hyperframes-graphics/SKILL.md) — Default HyperFrames alpha export and Premiere MCP ingest workflow.
- [Premiere Pro AI Rotoscoping](../premiere-pro-ai-rotoscoping/SKILL.md) — Local GPU RVM subject extraction when footage has no green screen.
- [Premiere Pro Speed Editing](../premiere-pro-speed-editing/SKILL.md) — Shortcuts, Reusables projects, presets, and lag/proxy fixes.
- [YouTube Retention Editing](../youtube-retention-editing/SKILL.md) — Pacing, visual variety, focus guiding, and eye-trace continuity.
- [Cinematic Sound Design](../cinematic-sound-design/SKILL.md) — EQ frequency carving, J/L-cuts, ambience, and loudness mixing.

---
*Adapted from The Nicks Edit's ["Viral Podcast Reel Editing in Premiere Pro"](https://www.youtube.com/watch?v=ahLrHaq5BzA).*
