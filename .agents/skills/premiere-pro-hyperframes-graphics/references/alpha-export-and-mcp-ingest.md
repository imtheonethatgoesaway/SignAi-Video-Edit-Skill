# Alpha Export & Premiere MCP Ingest Reference

Command cheatsheet, transparent composition template, format selection, track-stacking maps, and troubleshooting for HeyGen HyperFrames -> Adobe Premiere Pro workflows.

---

## 1. Windows Plugin Launcher Cheatsheet

Run from the graphics project directory (e.g., `<ProjectRoot>\HyperFrames\<pack>`). Define `$HF` in PowerShell for readability:

```powershell
$HF = "C:\Users\Admin\.gemini\config\plugins\hyperframes\skills\hyperframes\scripts\plugin-cli.mjs"

# 1. Environment & scaffold
node $HF doctor --json
node $HF init .\reel-01-gfx --skip-skills --skill=hyperframes

# 2. Registry lookup & install
node $HF catalog --query "lower third" --json
node $HF add lt-clean-bar --json

# 3. Transcribe & word-align speech with WhisperX (D:\uv\bin\whisperx.exe; reuse Step 02 JSON if already generated)
whisperx ..\audio\reel01.wav --model small --device cpu --compute_type int8 --output_format json --output_dir assets
# Optional: add --language en, --output_format all, or --diarize --hf_token <TOKEN>

# 4. Validate & inspect frames
node $HF lint
node $HF check --json
node $HF snapshot --composition compositions/v2_behind_subject.html --at 0.5,2.0,4.5
node $HF preview --background

# 5. Render for Premiere Pro (transparent MOV vs opaque MP4 vs batch)
node $HF render -c compositions/v2_behind_subject.html --format mov --fps 24 --quality delivery -o renders/v2_behind_subject_v1.mov
node $HF render -c compositions/v1_backdrops.html --format mp4 --fps 24 --quality delivery -o renders/v1_backdrops_v1.mp4
node $HF render --batch rows.json --format mov --fps 30 --quality delivery -o "renders/{name}_v1.mov"
```

---

## 2. Minimal Transparent Overlay Template (`1080×1920`)

Leave `html`, `body`, and `#root` transparent so Premiere Pro footage underneath remains visible:

```html
<!-- compositions/v4_callout.html -->
<template>
  <style>
    html, body, #root {
      background: transparent;
    }
    #root {
      position: absolute;
      inset: 0;
      font-family: "Inter", sans-serif;
    }
    .callout-card {
      position: absolute;
      left: 84px;
      right: 84px;
      bottom: 690px; /* Keeps text above 9:16 bottom UI safe zone (y <= 1248) */
      padding: 24px 32px;
      border-radius: 16px;
      background: rgba(15, 16, 22, 0.86);
      color: #ffffff;
    }
    .callout-title {
      font-size: 54px;
      font-weight: 800;
      line-height: 1.15;
      color: var(--accent, #ffffff);
    }
  </style>

  <div
    id="root"
    data-composition-id="v4_callout"
    data-width="1080"
    data-height="1920"
  >
    <div id="card-wrap" class="clip" data-start="0.2" data-duration="3.6">
      <div class="callout-card" id="card-inner">
        <div class="callout-title" data-var-text="headline">KEY TAKEAWAY</div>
      </div>
    </div>
  </div>

  <script>
    const tl = gsap.timeline({ paused: true });
    tl.fromTo(
      "#card-inner",
      { opacity: 0, y: 28 },
      { opacity: 1, y: 0, duration: 0.35, ease: "power3.out" },
      0.2
    );
    tl.to(
      "#card-inner",
      { opacity: 0, y: -16, duration: 0.25, ease: "power2.in" },
      3.55
    );
    window.__timelines["v4_callout"] = tl;
  </script>
</template>
```

---

## 3. Render Format Decision Table

| Graphic Type | `--format` | Output | Notes |
| :--- | :--- | :--- | :--- |
| **Titles, Lower Thirds, Captions, Behind-Subject Frames, Callouts** | `mov` | ProRes 4444 with Alpha | Native Premiere Pro ingest, clean edges, zero keying needed |
| **Complex Frame-by-Frame RGBA Fallback** | `png-sequence` | Folder of RGBA PNGs | Use if a custom compositing pass needs raw image sequences |
| **Opaque Backdrops, Full-Frame Explainers, Title Slates** | `mp4` | H.264 / standard MP4 | Smaller files when no alpha channel is needed |
| **Web Previews Only** | `webm` | VP9/VP8 | Avoid for Premiere Pro timelines; prefer `mov` |

---

## 4. Premiere Pro Track-Stacking Maps

### A. Standard A-Roll + B-Roll + Graphics Timeline
| Track | Role | Source |
| :--- | :--- | :--- |
| **`V3+`** | Lower thirds, callouts, charts, animated captions | HyperFrames `--format mov` (`linkAudio: false`) |
| **`V2`** | Live-action stock cutaways | Pexels `.mp4` (`linkAudio: false`) |
| **`V1` / `A1`** | Main talking-head A-roll & clean dialogue | Camera / mic (`A1` untouched) |

### B. 6-Track Rotoscoped / Green-Screen Sandwich Timeline
| Track | Role | Source & Premiere Effects |
| :--- | :--- | :--- |
| **`V6`** | Cohesive film grain / grunge | `Dust & Grain` overlay (`Screen` or `Vivid Light`, low opacity) |
| **`V5`** | Hero script callouts / foreground UI | HyperFrames `v5_hero_callouts` `--format mov` (`linkAudio: false`; optional `Color Dodge`) |
| **`V4`** | Foreground animated captions / box reveals | HyperFrames `v4_captions` `--format mov` (`linkAudio: false`) |
| **`V3`** | Isolated speaker cutout | RVM ProRes 4444 (`seg_XX_roto.mov`) or `Ultra Key` + `Noise (12–15%)` + `Long Shadow` (`Lumetri Vignette: 0`) |
| **`V2`** | Behind-subject `5px` frames & split words | HyperFrames `v2_behind_subject` `--format mov` (`linkAudio: false`) |
| **`V1`** | Alternating solid/vignette backdrops | HyperFrames `v1_backdrops` `--format mp4` (or `mov`) |
| **`A1`** | Clean dialogue | Original speech untouched |

---

## 5. Troubleshooting Checklist

| Symptom in Premiere Pro | Root Cause | Fix |
| :--- | :--- | :--- |
| **Overlay hides speaker underneath** | Background color set on `html`, `body`, or `#root`, or rendered as `.mp4` | Remove root background (`background: transparent`) and render with `--format mov` |
| **HyperFrames render fails with permission/lock error** | Overwriting a `.mov`/`.mp4` currently open in Premiere Pro | Render to a bumped version (`_v2.mov`), import via `import_media`, and swap on timeline |
| **Graphics drift out of sync with speech/cuts** | Sequence `timebase` and render `--fps` mismatch | Match `--fps` and root `data-fps` to Premiere `list_sequences` frame rate |
| **Fallback system font instead of brand font** | Custom font not bundled in `assets/fonts/` with `@font-face` | Place `.woff2`/`.ttf` in `assets/fonts/` and add `@font-face` inside `<style>` |
| **9:16 captions covered by Reels/TikTok UI** | Captions placed below `y = 1248` | Keep caption bottom edge at least `672px` above frame bottom (`y <= 1248` on `1080×1920`) |
| **Clip imported at wrong scale** | Composition `data-width`/`data-height` differs from sequence | Match composition dimensions to sequence before rendering; verify `100%` via `get_clip_properties` |
