# Premiere Pro Vocal Chain & Loudness Targets

## 1. Track-Level Dialogue FX Order (Audio Track Mixer)

Apply in top-to-bottom signal flow on Dialogue track (`A1`, `A2`) or `Submix Dialogue`:

| Slot | Effect (Premiere Name) | Starting Settings | Purpose |
| :--- | :--- | :--- | :--- |
| **1** | `DeNoise` *(if needed)* | `Amount: 10%–25%` (or Essential Sound `0–3`) | Remove subtle room/AC noise without hollow artifacts |
| **2** | `Parametric Equalizer` | Preset: `Vocal Enhancer` -> HPF `80–100 Hz`, `-3 dB` @ `~300 Hz`, gentle boost `2.5–4.5 kHz` (tame high shelf if harsh) | Cut rumble & boxiness; add speech intelligibility |
| **3** | `Multiband Compressor` *(optional)* | Preset: `Broadcast` / `Voice Leveler` (subtle ratio) | Smooths low-end boom vs. upper-mid punch independently |
| **4** | `Hard Limiter` *(clip safety)* | `Maximum Amplitude: -3.0 dB` (if before Master bus) | Prevents inter-track spikes before hitting Master |

---

## 2. Master `Mix` Track Mastering Chain

| Slot | Effect | Target Settings | Notes |
| :--- | :--- | :--- | :--- |
| **1** | `Hard Limiter` | `Maximum Amplitude: -1.0 dB` (or `-2.0 dB` safe); `Input Boost: 0 -> +5 dB` | Adjust `Input Boost` only after checking `Loudness Meter` |
| **2** | `Loudness Meter` *(or `Loudness Radar`)* | Preset matched to platform; click **Reset** between test passes | Measure ~15s representative speech + peaks |

---

## 3. Platform Loudness & Peak Targets

| Platform / Format | Integrated Loudness Target | True Peak Ceiling | Essential Sound / Limiter Tip |
| :--- | :--- | :--- | :--- |
| **YouTube / Shorts / Reels / TikTok** | **`-14 LUFS`** (`-14.5 to -13.5`) | **`-1.0 dBTP`** (safe: `-1.5 to -2.0 dB`) | Aim `-14.6 LUFS` for clean punch without YouTube turning down dynamic mixes |
| **Spotify / Podcasts (Stereo)** | **`-16 to -14 LUFS`** | **`-1.0 dBTP`** | Check **Apple Podcast** / **Podcast** preset inside `Loudness Meter` |
| **Dialogue Auto-Match Raw Level** | **`-23 LUFS`** (`~-12 dB` meter peaks) | `< -6 dB` before mastering | Run `Auto-Match` in Essential Sound *before* pushing Master `Hard Limiter` |

---

## 4. Clean Audio-Only Checklist (No Music / SFX)

When keeping a talking-head video pure speech (zero music/SFX):
1. Leave `A2`/`A3` completely empty (`0` clips).
2. Normalize dialogue first (`Auto-Match` or `+5 dB` clip gain), tame room hiss lightly (`DeNoise` ~20% max), sculpt `Parametric Equalizer`, and limit Master Mix to `-1.0` to `-2.0 dB` aiming for **`-14 LUFS`**.
3. Apply `Constant Power` (`Ctrl/Cmd + Shift + D`, 2–4 frames) across tight dialogue jump cuts to eliminate digital clicks.
