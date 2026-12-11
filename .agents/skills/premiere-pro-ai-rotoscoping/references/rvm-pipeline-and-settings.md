# RVM Rotoscoping Pipeline & Premiere Compositing Settings

## 1. Reference Architecture (`onnxruntime-node` -> `ffmpeg` `prores_ks`)

- **Model:** `rvm_mobilenetv3_fp32.onnx` (`14.98 MB`, inputs: `src [1,3,H,W]`, `r1i..r4i [1,1,1,1]`, `downsample_ratio [1]`; outputs: `fgr`, `pha`, `r1o..r4o`).
- **Decoder command (frame-accurate with 12-frame warmup):**
  ```text
  ffmpeg -v error -ss <inPt - 0.5> -i input.mp4 -t <dur + 0.5> -vf fps=24 -f rawvideo -pix_fmt rgb24 -
  ```
- **Encoder command (10-bit ProRes 4444 with Alpha):**
  ```text
  ffmpeg -y -v error -f rawvideo -pix_fmt rgba -s 1080x1920 -r 24 -i - -c:v prores_ks -profile:v 4444 -pix_fmt yuva444p10le -vendor apl0 seg_01_roto.mov
  ```
- **Benchmark:** Tested on AMD Radeon RX 580 (`DirectML` EP) at `1080×1920` (`downsample_ratio: 0.5`): **`4.61–5.75 fps`** with zero NaNs and exact `yuva444p10le` alpha detection in Premiere Pro 26.5.2.

---

## 2. Behind-Subject Graphic Knockout in HyperFrames (`V2`)

When placing oversized behind-subject text across a `5px` vertical editorial frame (`V2`):
- Author the `5px` 4-sided frame and behind-subject typography inside HyperFrames (`compositions/v2_behind_subject.html`, transparent `#root`, rendered via `--format mov --fps 24 --quality delivery`) using CSS `mask-image` / segmented vertical border divs or a matching opaque backdrop cutout on the horizontal text band so the letters (`DEPTH?`, `ENCOUNTER`) never collide with the `5px` border strokes.
- Keep **no dark vignette** on `V3` (`Lumetri Color > Vignette: 0`)—put radial studio shading inside the `V1` HyperFrames backdrop (`v1_backdrops.html`) instead, so alpha edges blend invisibly into the backdrop.

---

## 3. Premiere Pro Effect & Blend Mode Reference (v26.5.2)

- **`Long Shadow` (on `V3` Rotoscoped Subject):**
  - `Angle`: `135°`
  - `Length`: `24–30`
  - `Alpha Falloff`: `65`
  - `Shadow Opacity`: `35–42` (subtle depth separation without muddying behind-subject text)
- **Blend Modes (Premiere `Opacity > Blend Mode` ExtendScript IDs):**
  - `18` = `Normal`
  - `22` = `Screen` (use on dark-background `Dust & Grain` overlays at `18%–24%` opacity)
- **File Lock Gotcha:** Premiere Pro locks open PNG/MOV/MP4 files on disk (both RVM `seg_XX_roto.mov` clips and rendered HyperFrames `.mov`/`.mp4` stems)—never overwrite imported files in place while the project is open; adjust `Motion` / `Drop Shadow` inside Premiere or render/import versioned filenames (`_v2.mov`).
