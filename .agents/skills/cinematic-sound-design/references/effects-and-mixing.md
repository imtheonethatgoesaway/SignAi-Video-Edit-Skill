# Effects, Mixing & Spatial Audio Reference

Practical reference for Stages 6–8 of the Cinematic Sound Design workflow.

---

## Suggested Multi-Track Timeline Layout

Organize tracks by function so ambience fades, stems, and SFX stay easy to solo and balance:

| Track Group | Role | Typical Content |
| :--- | :--- | :--- |
| **Dialogue / VO** | Primary narrative | Talking-head mic, voice-over |
| **Camera** | Scratch / sync reference | On-camera natural audio (kept muted or selective) |
| **Ambience 1–4** | Environmental bed | Wind, room tone, city noise, water, birds (with J/L-cut fades) |
| **Diegetic SFX / Foley** | In-world realism | Footsteps, doors, object handling, custom Foley |
| **Creative SFX** | Stylized storytelling | Whooshes, risers, impacts |
| **Music / Stems** | Pacing & emotion | Full underscore or separated drum/melody/bass stems |

---

## Spatial & Transition Checklist

- **Stereo Panning:** Match sound direction to visual blocking or camera movement; keep pans subtle unless deliberate off-screen emphasis is needed.
- **J-Cuts (Audio Leads Video):** Pull incoming ambience or SFX earlier under the outgoing shot and apply a gradual diagonal fade-in so the ear enters the new scene first.
- **L-Cuts (Audio Trails Video):** Extend outgoing ambience or speech past the visual cut and fade it out under the incoming shot to bridge abrupt location jumps.

---

## Three Core Audio Effects — Practical Recipes

### 1. Reverb (Space, Smoothness & Depth)
- **Match the space:** Small interior → minimal reverb; large hall or church → longer, wetter decay.
- **Soften abrupt SFX:** Add light reverb to dry, cut-off hits or transitions so they blend naturally.
- **Create distance:** Increasing reverb pushes close, intimate recordings further back into the environment.

### 2. EQ (Tone & Frequency Carving)
- **Voice clarity:** Boost helpful presence or clean mud on dialogue tracks.
- **Music-vs-voice carving:** When music and voice-over compete in the same midrange frequencies, attenuate those overlapping vocal frequencies on the **music** track instead of only lowering overall music volume.

### 3. High-Pass vs. Low-Pass Filters

| Filter | What It Cuts | Common Creative & Utility Uses |
| :--- | :--- | :--- |
| **High-Pass (HPF)** | Cuts **low** frequencies (lets highs pass) | Simulates small/tinny speakers (phone, radio, megaphone); cleans low rumble |
| **Low-Pass (LPF)** | Cuts **high** frequencies (lets lows pass) | Simulates muffled, behind-a-wall/door, distant bass, or **underwater** soundscapes |

---

## Mixing, Headroom & Final QA Checklist

- [ ] **No clipping:** Watch channel and master dB meters during dense scenes—ensure levels stay out of the red (`< 0 dB`).
- [ ] **Master bus headroom:** If track balances are already dialed in but the combined mix peaks too high, pull down the **master volume / Bus 1** fader instead of re-balancing every track.
- [ ] **DaVinci Resolve YouTube loudness:** On **Deliver → Audio**, enable **Audio Normalization** targeting YouTube's loudness standard so YouTube applies less aggressive compression after upload.
- [ ] **Multi-speaker playback check:** Audition the exported file on at least three targets before publishing:
  - Headphones (catches panning, harsh highs, and subtle edits)
  - Desktop / monitor speakers (checks midrange clarity and ambience balance)
  - Phone or laptop speakers (verifies dialogue intelligibility when bass drops away)
