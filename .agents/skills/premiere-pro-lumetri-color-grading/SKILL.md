---
name: premiere-pro-lumetri-color-grading
description: End-to-end Adobe Premiere Pro Lumetri Color grading and color-management workflow. Use when balancing exposure/white balance, converting Log/RAW footage, reading Lumetri Scopes (Waveform Luma, RGB Parade, Vectorscope YUV Skin-Tone Line), shot-matching across cameras via Comparison View, building global looks on Adjustment Layers, dialing subtle film grain, or saving reusable Lumetri presets.
---

# Premiere Pro Lumetri Color Grading

Structured Adobe Premiere Pro color-correction and grading workflow built around Wide Gamut Log color management, scientific scope verification (`Waveform`, `RGB Parade`, `Vectorscope YUV`), multi-camera shot matching, and non-destructive Adjustment Layer grading.

> **Source Reference:** Grounded in Premiere Gal — *"Color Grading in Premiere Simplified!"* (`https://www.youtube.com/watch?v=GONtc6GZIqo`) and Premiere Pro Wide Gamut Tone Mapping standards. See [scopes-and-recipes.md](references/scopes-and-recipes.md) for numeric scope targets and troubleshooting.
>
> **Pipeline Step `04 · Grade (camera only)`:** Run this workflow on **long-form + explainer** camera footage. **`TikTok/raw` and `screen rec` skip Step `04`** and move directly from Audio Polish (`03`) to Graphics + Captions (`05`).

---

## 1. Sequence Color Management & Log Conversion

Never grade Log/RAW footage blind with legacy clip-by-clip LUT stacks before configuring Premiere's color pipeline:

1. **Auto-Detect Log & RAW:** Enable **`File > Project Settings > Color > Color Manage Autodetected Log and Raw Media`**. Premiere reads camera metadata (Sony S-Log3, Canon C-Log, Panasonic V-Log, Apple Log) and applies wide-gamut tone mapping automatically into your sequence working space.
2. **Override Stripped/Stock Log Clips:** If stock or re-encoded footage lacks Log metadata (appears flat and gray without auto-conversion):
   - Select clip(s) in the **Project** panel.
   - Right-click **`> Modify > Color > Override Media Color Space`** and choose the matching Log space (e.g., **`Sony S-Log3`**).

---

## 2. Set Up the Color Workspace & Lumetri Scopes

Switch to the **Color** workspace (`Lumetri Color` + `Lumetri Scopes`), click the **Wrench** icon in `Lumetri Scopes`, and enable all three core scopes:

1. **Waveform (Luma):** Verify black point sits cleanly near **`0`** IRE/nits and highlight peaks approach **`100`** without flat-line clipping.
2. **Parade (RGB):** Check Red, Green, and Blue channel balance side-by-side—unwanted blue/green/orange casts show immediately as one trace towering above the others on neutral whites/grays.
3. **Vectorscope YUV:** Monitor saturation spread against the hexagonal broadcast-safe perimeter and align human skin tones along the **Skin-Tone Line** (the indicator running between Red and Yellow in the upper-left quadrant).

---

## 3. Primary Correction (Clip-by-Clip Foundation)

Balance individual clips **before** adding a global creative look:

1. Under **`Lumetri Color > Edit > Basic Correction`**, click **`Auto`** as a starting baseline and dial the **`Intensity`** slider if the auto push feels too heavy.
2. **White Balance (`WB Selector`):** Click the eyedropper onto a genuinely neutral gray or white surface—avoid specular or overexposed areas. Refine with `Temperature` (e.g., warming `+10` to `+12` for cold studio setups) and `Tint` while watching `Parade (RGB)` align.
3. **Exposure & Contrast:** Pull Shadows/Blacks near `0` and Highlights/Whites up safely below `100` on `Waveform (Luma)`.
4. **Lock Skin Tones:** Temporarily draw a quick Opacity mask over the talent's forehead/cheek to isolate skin on `Vectorscope YUV`, then nudge `Color Wheels & Match` (Midtones) or `Hue vs Sat` so skin sits cleanly on the Skin-Tone Line without oversaturating.

---

## 4. Multi-Camera Shot Matching (`Comparison View`)

When matching A/B cameras or shifting daylight across clips:

1. Open **`Lumetri Color > Color Wheels & Match > Comparison View`**.
2. Scrub the left **Reference** pane to your hero balanced clip (or use `Previous Edit` / `Next Edit` arrows).
3. Select the target clip on the timeline (shown in the right **Current** pane) and click **`Apply Match`**.
4. Inspect the matched midtones and skin tones on scopes—if Premiere over-warms shadows or midtones, pull the Midtones color wheel slightly back toward the center white point.

---

## 5. Global Creative Look (`Adjustment Layer` + Curves)

Keep creative styling modular so you can toggle it on/off across the whole edit:

1. Select the Project panel **`> File > New > Adjustment Layer`** and place it on the top track spanning all picture clips.
2. **`Creative` Tab:**
   - Boost **`Vibrance`** instead of `Saturation` so muted tones gain life without clipping already-rich colors or turning skin orange.
   - Keep **`Faded Film`** at **`0`** for crisp, high-contrast commercial looks.
   - Build subtle **Orange & Teal** separation using **`Shadow Tint`** (cool teal) and **`Highlight Tint`** (warm amber/orange) sparingly.
3. **`Curves > RGB Curves (Luma)`:** Plot a gentle **S-Curve** (pull lower shadow point slightly down, lift highlight point slightly up) for cinematic contrast.
4. **`Curves > Hue Saturation Curves`:**
   - **`Hue vs Sat`:** Eyedropper oversaturated elements (e.g., bright red wardrobe) and pull down toward the Vectorscope safe zone, or selectively lift skies/blues without touching skin.
   - **`Hue vs Hue`:** Subtly shift distracting background hues (e.g., greenish practical lights) without shifting natural flesh tones.
5. **Apply Creative LUTs Last (if used):** Place Creative LUTs on the Adjustment Layer *after* clip-level primary balance and drop **`Intensity`** (`25%–60%`) if highlights clip or skin drifts off the Skin-Tone Line.

---

## 6. Subtle Film Grain, Reusable Presets & Transitions

- **Subtle Film Texture:** Drop **`Effects > Noise & Grain > Noise`** onto the Adjustment Layer, zoom the Program Monitor to **`200%–400%`**, and set grain around **`5%`** (avoid `10%+`, which looks digital/noisy on compressed web uploads).
- **Save Reusable Grade Presets:** In **`Effect Controls`**, `Ctrl`/`Cmd`-select both **`Lumetri Color`** and **`Noise`**, right-click **`> Save Preset`**, and manage via **`Effects > Presets`** (`Import Presets` to share across projects).
- **Scene-Matched Glow Transition (Premiere v26+):** Apply **`Effects > Video Transitions > Lights and Blurs > Glow`**, then use its eyedropper in `Effect Controls` to sample the scene color and tune length, thickness, intensity, and colorization.
