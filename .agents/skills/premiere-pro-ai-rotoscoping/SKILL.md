---
name: premiere-pro-ai-rotoscoping
description: Local GPU AI rotoscoping and behind-subject compositing workflow for Adobe Premiere Pro without a green screen. Use when extracting a talking-head subject from real studio footage via Robust Video Matting (rvm_mobilenetv3_fp32.onnx + onnxruntime-node DirectML/CPU), encoding true alpha ProRes 4444 MOVs with ffmpeg, and compositing 6-track layered timelines around HeyGen HyperFrames alpha stems (alternating backdrops, behind-subject 5px frames/text, Long Shadow on subject, foreground kinetic captions).
---

# Premiere Pro AI Rotoscoping & Layered Compositing

Production-verified pipeline for rotoscoping real studio footage locally on GPU/CPU (no green screen required) using **Robust Video Matting (`rvm_mobilenetv3_fp32.onnx`)**, exporting **ProRes 4444 (`yuva444p10le`)** alpha clips, and compositing multi-layered editorial reels in Adobe Premiere Pro around **HeyGen HyperFrames** graphics stems.

> **When to Use:** Use this skill whenever footage was shot in a real room/studio without chroma key (`Ultra Key` cannot isolate the subject cleanly) and you need behind-subject typography, `5px` editorial frames behind talent, alternating `#800000` / White backdrops, or `Long Shadow` on the speaker. Author the `V1`, `V2`, `V4`, and `V5` graphics layers via [Premiere Pro HyperFrames Graphics](../premiere-pro-hyperframes-graphics/SKILL.md). See [rvm-pipeline-and-settings.md](references/rvm-pipeline-and-settings.md) for the full `ffmpeg` + Node.js setup and alpha tuning parameters.

---

## 1. Lock Cuts First (Never Rotoscope Raw Discard Frames)

AI matting runs ~5 fps on mid-range GPUs (`~15 sec` per 3s clip, `~5 min` per 60s edit). **Always finalize your tightened edit first**, read exact `inPoint` and `duration` of each `V1` clip in Premiere, and rotoscope **only the exact kept segments** (`+ 0.5s` pre-roll for warmup).

---

## 2. Local RVM Setup (`onnxruntime-node` + `ffmpeg`)

1. Ensure Node.js (`v20+`) and `ffmpeg` with `prores_ks` encoder are available.
2. In a working directory, initialize Node and install `onnxruntime-node`:
   - `npm init -y && npm install onnxruntime-node`
3. Download **`rvm_mobilenetv3_fp32.onnx`** (`~14.9 MB` official Robust Video Matting ONNX release).
4. Try `executionProviders: ['dml']` first (AMD/NVIDIA/Intel DirectML GPU acceleration on Windows) with clean fallback to `['cpu']` (`intraOpNumThreads: 12`).

---

## 3. Temporal Warmup & Alpha Matte Refinement (Zero-Flicker Recipe)

Running RVM frame-by-frame naively causes Frame 0 background ghosting and semi-transparent bleed on held objects (pillows, microphones, dark jeans):

1. **12-Frame Pre-Cut Warmup (`0.5s`):** Start the `ffmpeg` decoder at `Math.max(0, inPt - 0.5)` and run those first `12` frames through `session.run()` **only to populate recurrent tensors `r1o..r4o` -> `r1i..r4i`** (discard them before writing to the encoder). Frame 0 of the exported clip then begins completely stabilized!
2. **Internal Resolution (`downsample_ratio: 0.5`):** Runs at `540×960` for `1080×1920` footage—sharper hair/hand boundaries than `0.25`–`0.375` while maintaining `~5 fps` on DirectML.
3. **Alpha Post-Processing Curve:**
   - **Noise-floor clamp:** Any alpha `< 14` (`pha * 255 < 14`) -> **`0`** (eliminates faint background haze).
   - **Interior solidity boost:** For `alpha >= 95`, push toward `255` (`Math.min(255, Math.round(95 + (alpha - 95) * 1.9))`)—keeps delicate outer hair strands (`14..94`) soft while keeping pillows, hands, and denim 100% opaque.
   - **Hybrid RGB Output:** Where `alpha === 255`, write crisp **original decoded RGB** (`frameBuf`); on soft edge pixels (`1..254`), write RVM's de-spilled foreground RGB (`fgr`) so edges never carry dark room halos.

---

## 4. Encode True-Alpha ProRes 4444 for Premiere Pro

Pipe raw `rgba` frames (`1080×1920`, `24 fps`) straight into `ffmpeg` `prores_ks`:

```text
ffmpeg -y -f rawvideo -pix_fmt rgba -s 1080x1920 -r 24 -i - ^
  -c:v prores_ks -profile:v 4444 -pix_fmt yuva444p10le -vendor apl0 out_roto.mov
```

- Always run a **1-second (`24`-frame) `--test` render first** and composite a frame over `#800000` Deep Maroon to inspect hair, fingers, and interior solidity before batch-rendering the full timeline.

---

## 5. Assemble the 6-Track Behind-Subject Sequence in Premiere Pro

Author `V1`, `V2`, `V4`, and `V5` in one synced **HeyGen HyperFrames** project (`-c compositions/<layer>.html`, matched to the RVM/sequence FPS such as `24 fps`) so transparent `--format mov` stems import cleanly via MCP (`binName: "Graphics"`, `linkAudio: false`). Preserve `A1` clean dialogue 100% untouched (when overwriting `V1`, place video-only clips with `linkAudio: false` rather than deleting linked `V1` clips):

| Track | Role | Contents & Key Premiere Effects |
| :--- | :--- | :--- |
| **`V1`** | **Alternating Backdrops** | **HyperFrames `v1_backdrops` (`--format mp4`):** Studio vignette `#F6F3ED` Off-White & `#800000` Deep Maroon scenes alternating across Acts |
| **`V2`** | **Behind-Subject Graphics** | **HyperFrames `v2_behind_subject` (`--format mov` alpha):** `5px` 4-sided editorial frames with horizontal text-band knockouts + massive split-layer `Coolvetica` words (`DEPTH?`, `ENCOUNTER`) |
| **`V3`** | **Rotoscoped Subject** | 8 `seg_XX_roto.mov` clips synced to `A1`, eye-trace punch-ins, Dynamic Zoom ramps, `Lumetri Color` *(no vignette on subject!)*, monochrome `Noise` (`12%`), **`Long Shadow`** (`Angle: 135`, `Length: 26`, `Alpha Falloff: 65`, `Shadow Opacity: 38`), `0.6s` end fade |
| **`V4`** | **Foreground Subtitles** | **HyperFrames `v4_captions` (`--format mov` alpha):** Animated `Coolvetica` editorial boxes, `clip-path` reveals, and transcript-synced captions (`y <= 1248`) |
| **`V5`** | **Hero Script Callouts** | **HyperFrames `v5_hero_callouts` (`--format mov` alpha):** `Kunstler Script` accent words positioned cleanly below boxes + Premiere `Drop Shadow` (`Opacity 190`, `Distance 6`, `Softness 22`) or `Color Dodge` |
| **`V6`** | **Cohesive Texture** | `Dust & Grain` overlay (`Opacity: 22%`, Blend Mode: `Screen`) spanning the whole edit |
