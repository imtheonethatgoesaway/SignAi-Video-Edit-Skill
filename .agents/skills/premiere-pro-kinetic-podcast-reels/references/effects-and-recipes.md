# Effects, Parameters & Track-Stacking Reference

Lookup tables, HyperFrames stem render settings, and manual Premiere fallback recipes for the Premiere Pro Kinetic Podcast Reels workflow.

---

## 1. Timeline Track-Stacking Order (Top → Bottom)

| Track Layer | Contents | Engine / Settings | Purpose |
| :--- | :--- | :--- | :--- |
| **Top Track (`V6`)** | Film grain / grunge overlay (`Texturelabs_Grunge_351M.jpg`) | Premiere **`Vivid Light`**, low opacity | Unifies the entire reel with organic texture |
| **Hero Callouts (`V5`)** | Oversized script hero words (`Kunstler Script`) | **HyperFrames `v5_hero_callouts` `--format mov`** (optional Premiere **`Color Dodge`**) | Interactive glow/emphasis over dark scenes |
| **Foreground Text (`V4`)** | Front wrap text, box reveals, word-synced captions | **HyperFrames `v4_captions` `--format mov`** (`linkAudio: false`) | Crisp foreground captions & reveals |
| **Subject Track (`V3`)** | Green-screen or RVM speaker cutout | Premiere `Ultra Key` / RVM + `Noise 15%` + `Long Shadow` (`Vignette: 0`) | Grounds the speaker in the scene |
| **Midground Graphics (`V2`)** | `5px` 4-line frames, behind-subject split words | **HyperFrames `v2_behind_subject` `--format mov`** (`linkAudio: false`) | Creates depth behind the speaker |
| **Background Track (`V1`)** | Alternating `#800000` Maroon / `#FFFFFF` or `#F6F3ED` backdrops | **HyperFrames `v1_backdrops` `--format mp4`** (or tinted B-roll) | Drives bold scene-to-scene rhythm |

---

## 2. Two-Tone Design System & Color Inversion

| Element | Maroon Scene | White Scene |
| :--- | :--- | :--- |
| **Background Color** | Deep Maroon (`#800000`) | Pure White (`#FFFFFF`) / Off-White (`#F6F3ED`) |
| **Body Font** | CoolVetica Regular (`assets/fonts/` + `@font-face`) | CoolVetica Regular (`assets/fonts/` + `@font-face`) |
| **Featured Hero Font** | Kunstler Script (large, white, optional **`Color Dodge`**) | Kunstler Script / emphasized words |
| **Boxed Text / Frame Lines** | White text box + Maroon text + White `5px` frame lines | Maroon text box + White text + Maroon `5px` frame lines |

---

## 3. HyperFrames Stem Render & Premiere Composite Stack

| Layer / Effect | Tool | Key Settings |
| :--- | :--- | :--- |
| **V1/V2/V4/V5 Graphics Stems** | **HeyGen HyperFrames** | `render -c compositions/<layer>.html --format mov --fps <seqFps> --quality delivery` (transparent `#root` on `V2`/`V4`/`V5`; `--format mp4` on `V1`) |
| **Subject Cutout (`V3`)** | Premiere `Ultra Key` or RVM | Eyedropper on green → subtle **Matte Cleanup** edge softening (or `seg_XX_roto.mov`) |
| **Organic Subject Grain (`V3`)** | Premiere `Noise` | **`Amount: ~15%`** (leave other settings default; copy/paste to all subject clips) |
| **Grounded Cutout Depth (`V3`)** | Premiere `Long Shadow` (`FI: Long Shadow FX`) | **Color:** Deep dark maroon (match palette, not pure black); **`Alpha Fall-off: 100%`**; long length, subtle opacity |
| **Music Vocal Carving (`A5`)** | Premiere `Simple Parametric EQ` + `Volume` | **`Q: 4`**, **`Boost: -10 dB`**, overall clip level **`-10 dB`** |

---

## 4. Manual Premiere Fallback Recipes (Only If Not Rendering via HyperFrames)

| Technique | Effect / Property | Keyframes / Settings |
| :--- | :--- | :--- |
| **Box Reveal (`Crop`)** | `Crop` → `Right` | `100%` (hidden) → `0%` (revealed); fast-start / slow-end curve |
| **Vertical Box Reveal** | `Motion` → `Anchor Point` + `Scale Height` | Anchor at **top edge**, **Uniform Scale Off**, `Scale Height: 0% → 100%` |
| **Horizontal Box Reveal** | `Motion` → `Anchor Point` + `Scale Width` | Anchor at **left edge**, **Uniform Scale Off**, `Scale Width: 0% → 100%` |
| **Word-by-Word Sync** | Razor cuts + `Crop` | Cut text layer at each word beat; progressively uncrop Word 1 → 1–2 → 1–3 → All |
| **Nested Flow Transition** | `Nest` + `Transform` | **`Shutter Angle: 180°`**, top-to-bottom `Position` slide + subtle downward exit nudge on outgoing nest |

---

## 5. Pre-Export Polish Checklist

- [ ] HyperFrames stems passed `check --json` and `snapshot`, matched sequence FPS, and were placed with `linkAudio: false`.
- [ ] Subject `Position` copied/pasted across matching scene types for consistent framing.
- [ ] `Noise (15%)` and palette-matched `Long Shadow` pasted identically across **every** `V3` subject clip.
- [ ] Top-track grunge overlay spans the full sequence duration at subtle `Vivid Light` opacity.
- [ ] Background music has `Simple Parametric EQ` (`Q=4`, `Boost=-10`) + `-10 dB` volume so spoken voice stays crystal clear.
