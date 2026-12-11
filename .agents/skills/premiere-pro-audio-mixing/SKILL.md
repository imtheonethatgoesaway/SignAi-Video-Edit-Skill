---
name: premiere-pro-audio-mixing
description: Broadcast-grade Adobe Premiere Pro audio mixing and dialogue mastering workflow. Use when matching multi-speaker dialogue levels in Essential Sound (Auto-Match -23 LUFS), shaping vocal tone with Audio Track Mixer Parametric Equalizer (Vocal Enhancer, HPF, 300 Hz mud cut), conforming music with the Remix Tool, applying Auto-Ducking, routing Submixes, or mastering with Hard Limiter + Loudness Meter targeting -14 LUFS for YouTube/Reels.
---

# Premiere Pro Audio Mixing & Dialogue Mastering

End-to-end Adobe Premiere Pro audio workflow covering track organization, Essential Sound level matching, Audio Track Mixer FX chains (`Parametric Equalizer`), Submix routing, and final loudness mastering (`Hard Limiter` + `Loudness Meter`).

> **Source Reference:** Grounded in Mike Russell — *"Audio Mastering Explained - Premiere Pro Tutorial You Wish You Watched Years Ago!"* (`https://www.youtube.com/watch?v=RCE64LXh4W4`) plus Premiere Pro Essential Sound / Remix / Submix standards. See [vocal-chain-and-targets.md](references/vocal-chain-and-targets.md) for EQ frequencies and LUFS targets.
>
> **Pipeline Step `03 · Audio polish (measured)` & `PASS · opt-in` Music Bed:** Polish dialogue to **`-17 LUFS` integrated -> `-6 dBFS` peak ceiling** during timeline prep (`03`), and keep background music **opt-in only** laid **`flat -20 dB`** between `06 SFX` and `07 Review` (raising master loudness to `-14 LUFS` / `-1.0 dBTP` at export only when required by locked platform specs).

---

## 1. Track Organization & Essential Sound Normalization

Keep tracks separated by role before touching effects:
- **`A1` / `A2`:** Host and guest dialogue on **separate tracks** (so different mics can receive tailored EQ).
- **`A3` / `A4`:** Sound effects / room tone.
- **`A5`:** Music bed (when applicable).

### Normalize Raw Dialogue Levels First
1. Open **`Window > Essential Sound`** and assess raw levels on the **Audio Meter** (e.g., host peaking `-12 to -6 dB` vs. guest quieter at `-18 to -24 dB`).
2. Select all dialogue clips across `A1`/`A2`, tag them as **`Dialogue`**, expand **`Loudness`**, and click **`Auto-Match`**.
   - Premiere analyzes clips and normalizes integrated loudness to **`-23 LUFS`** (bringing disparate speakers consistently into the **`~-12 dB`** range).

---

## 2. Repair & Clarity Discipline (Essential Sound)

Keep clip-level repair light so you don't introduce metallic artifacts:
- **`Repair > Reduce Noise`:** Dial conservatively (`0–10`). If recordings are clean, leave at `0`—pushing to `10` noticeably degrades vocal warmth. (For noisy rooms, combine subtle `DeNoise` or `Enhance Speech` at moderate mix %).
- **`Clarity > Dynamics`:** Set around **`4`** for natural vocal compression and presence. Pushing toward **`10`** often drives the Audio Meter into red clipping—if pushed high, trim **`Clip Volume`** down a few dB until dialogue sits safely below `-3 dB`.

---

## 3. Audio Track Mixer & Parametric Equalizer (`A1`/`A2`)

Switch to the **Audio** workspace and expand the **Audio Track Mixer FX Rack** (small disclosure triangle at top-left of each track strip). Track-level FX process every clip on that speaker's track consistently:

1. On `A1`, insert **`Filter and EQ > Parametric Equalizer`**.
2. Start with the **`Vocal Enhancer`** preset, which automatically applies three core curves:
   - **High-Pass Filter (HPF):** Rolls off low-end rumble/plosive thumps (`~80–100 Hz`).
   - **Mid-Low Cut (`~300 Hz`):** Dips boxy/muddy room resonance.
   - **High Presence Boost (`~2–6 kHz+`):** Adds clarity and air—dial back or reshape the high shelf if the mic sounds bright or sibilant (`5–8 kHz`).
3. **Copy Between Tracks:** Hold `Alt` (Windows) / drag-and-drop **`Parametric Equalizer`** from `A1` onto `A2` in the Track Mixer rack, then adjust `A2` slightly if the second speaker uses a different microphone.
4. *(Optional Dynamics Polish)* For uneven speaking volume, insert **`Amplitude and Compression > Multiband Compressor`** (e.g., `Broadcast` / `Voice Leveler` baseline) after EQ.

---

## 4. Music Conforming, Auto-Ducking & Submix Routing

When your edit includes music and SFX alongside dialogue:

- **Conform Music Length (`Remix Tool`):** Select the **`Remix Tool`** (`R`), drag the end of the music clip to match your picture length, and let Premiere automatically cut/crossfade on musical beats.
- **Essential Sound `Auto-Ducking`:** Tag music clips as **`Music`**, enable **`Ducking`**, set **Duck Against: `Dialogue`**, tune `Sensitivity`, `Duck Amount` (e.g., `-15 dB`), and `Fades`, then generate auto-updating keyframes.
- **Submix Bus Routing:** In the Audio Track Mixer, add Submixes (**`Submix Dialogue`**, **`Submix SFX`**, **`Submix Music`**) and change each track's Output dropdown from `Master` to its matching Submix so one fader controls an entire stem.

---

## 5. Master Mix Track Mastering (`Hard Limiter` + `Loudness Meter`)

Never leave master loudness to guesswork—master on the far-right **Mix** track (`Master`) in the Audio Track Mixer:

1. Slot 1 — Insert **`Amplitude and Compression > Hard Limiter`**:
   - Set **`Maximum Amplitude`** (True Peak ceiling) to **`-6.0 dB`** for Step `03 · Audio polish` prep (or **`-1.0 dB` / `-2.0 dB`** when calibrating final platform export).
   - Start **`Input Boost`** at **`0 dB`**.
2. Slot 2 — Insert **`Special > Loudness Meter`** directly below `Hard Limiter`:
   - Select your delivery preset (target **`-17 LUFS`** / **`-6 dBFS`** during Step `03` audio polish; raise to **`-14 LUFS`** integrated for YouTube/Spotify or **`-16 LUFS`** for Apple Podcast at export when required by locked platform specs).
3. **Iterative Calibration Loop:**
   - Play back ~15 seconds of representative active dialogue.
   - Read **Integrated Loudness** and **True Peak** (e.g., `-18 LUFS` / `-1.9 dB`).
   - Always click **`Reset`** on the Loudness Meter before each measurement pass.
   - Raise **`Hard Limiter > Input Boost`** in steps until Integrated Loudness locks right on your target (**`-17 LUFS -> -6 dBFS`** in Step `03`, or **`-14 LUFS`** / `< -1.0 dBTP` on platform-locked final masters).
4. **Opt-In Music Bed (`PASS · opt-in`):** Only when music is opted in, lay music on `A5` at **`flat -20 dB`** (optionally carved/ducked around speech).
