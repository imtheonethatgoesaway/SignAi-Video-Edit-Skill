# Lumetri Scopes Targets & Grading Recipes

## 1. Scope Reference Targets (Rec.709 Web Delivery)

| Scope | Target Metric | Safe Range | What to Watch For |
| :--- | :--- | :--- | :--- |
| **Waveform (Luma)** | Black floor / Highlights | Blacks near `0` IRE; Highlights `< 100` IRE | Flat horizontal lines at `0` or `100` indicate crushed shadows or clipped highlights |
| **Parade (RGB)** | Neutral gray/white balance | R, G, B traces equal height on whites | One channel sitting visibly higher signals a temperature/tint color cast |
| **Vectorscope YUV** | Skin-Tone Line | Clusters along/parallel to upper-left 10:30 line | Trace drifting clockwise toward green (sickly) or counter-clockwise toward magenta |
| **Vectorscope YUV** | Saturation ceiling | Inside inner 75% / broadcast-safe hexagon | Peaks touching outer box corners clip chroma on compressed YouTube/IG streams |

---

## 2. Quick Editorial Grade Recipe (Talking-Head / Studio)

Use as a clean baseline on well-balanced Rec.709 / Wide Gamut footage (adjust to scopes):

- **Exposure:** `+0.05` to `+0.15` (if slightly underexposed)
- **Contrast:** `+10` to `+18`
- **Highlights:** `-5` to `-12` (protects forehead/shirt sheen)
- **Shadows:** `-5` to `-10` (adds depth without crushing hair)
- **Vibrance:** `+6` to `+12` (leave `Saturation` at `100` unless scopes are flat)
- **Subtle Vignette (optional on subject shots):** `Amount: -1.2` to `-1.8`, `Feather: 60–75`
- **Noise (`Effects > Noise & Grain > Noise`):** **`5%`** on Adjustment Layer (`Saturation: 0` / monochrome for filmic grain; verify at `200%–400%` zoom)

---

## 3. Common Pitfalls & Fixes

| Problem | Cause | Fix |
| :--- | :--- | :--- |
| Stock Log clip looks flat/gray despite Auto Color Management | Stripped camera color-space metadata | `Project panel > right-click > Modify > Color > Override Media Color Space` |
| `WB Selector` shifts frame dramatically green/magenta | Eyedropper clicked a blown-out highlight or colored wall | Pick a clean neutral mid-gray object (mic foam edge, shirt gray, white paper in soft light) |
| Creative LUT crushes blacks & turns talent orange | Applied LUT before primary balance at `100%` intensity | Move LUT to Adjustment Layer *above* primary clip corrections; reduce `Intensity` & pull red/orange `Hue vs Sat` |
| Banding in gradients after heavy grade | Clip graded directly in 8-bit Rec.709 | Enable Wide Gamut Tone Mapping at sequence/project level and avoid extreme `RGB Curves` bends |
