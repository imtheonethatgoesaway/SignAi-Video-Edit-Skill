---
name: cinematic-sound-design
description: >-
  End-to-end cinematic sound design workflow for filmmaking and YouTube edits. Use this skill
  when planning, layering, or polishing film audio—covering audio hierarchy (vocals, music/stems,
  ambience, diegetic SFX/Foley, creative SFX), strategic silence, non-literal sound design,
  stereo panning, J-cuts and L-cuts, reverb, EQ frequency carving, high-pass/low-pass filters,
  mix headroom (Bus 1), DaVinci Resolve YouTube audio normalization, and multi-speaker QA.
---

# Cinematic Sound Design Workflow

An NLE-agnostic sound design process for shaping mood, pacing, and immersion in narrative, travel, and YouTube films (with DaVinci Resolve notes where specific controls apply).

## 1. Establish the Audio Hierarchy (Start with Story & Mood)

Build your mix from the most important story elements outward:

1. **Vocals (Dialogue / Voice-Over):** Highest priority—carries narrative and information. Keep vocals clear so they are never drowned out by music or SFX.
2. **Music (and Stems):** Sets pacing and emotional foundation.
   - Optionally select music *before* shooting to visualize energy, pacing, and camera movement.
   - Prefer tracks that provide **stems** so you can mute distracting instruments and sculpt a clean custom underscore.
3. **Dedicated Track Organization:** Keep tracks separated by role (e.g., Dialogue/Camera, Music/Stems, Ambience 1–4, Diegetic SFX/Foley, Creative SFX) so levels and fades stay manageable.

## 2. Build the Foundation: Ambience (Environmental Sound)

Add ambience as your first dedicated sound-design layer to ground the audience in the setting:

- Match the location (wind, subtle city hum, lapping water, distant birds).
- Keep it subtle—present enough that the scene feels alive and immersive without pulling focus or competing with vocals.

## 3. Layer Diegetic SFX & Foley (In-World Realism)

Add sounds that originate naturally inside the scene:

- **Diegetic SFX:** Car doors closing, footsteps, mechanical clicks, and physical interactions implied by the visuals.
- **Foley:** Record custom sounds synced to on-screen actions whenever stock SFX don't match the timing or texture.
- Keep diegetic sounds natural and understated—they establish a believable foundation rather than calling attention to themselves.

## 4. Elevate with Non-Diegetic Creative SFX

Layer stylized effects chosen for storytelling and energy rather than literal realism:

- **Whooshes:** Make cuts, transitions, and camera/subject movements feel intentional.
- **Risers:** Build anticipation and suspense ahead of a reveal, or smooth transitions between contrasting environments or energy levels.
- **Impacts:** Punctuate dramatic beats, reveals, or energetic shifts.

## 5. Apply Contrast, Silence & Non-Literal Design

- **Use the absence of sound:** Just like alternating handheld motion with static shots gives an edit room to breathe, dropping to silence or a quieter pocket creates contrast and makes returning sound or music hit harder. You often only need 1–2 intentional layers rather than a crowded stack.
- **Don't be overly literal:** Design for the *emotion* you want the viewer to feel rather than exact physical reality—for example, adding off-screen rain or distant music to sell mood, or replacing a vehicle's weak engine sound with a punchier one to match the scene's energy.

## 6. Shape Space & Flow (Panning, J-Cuts & L-Cuts)

- **Stereo Panning:** Position or animate sounds across the left/right stereo field to match on-screen placement and movement (e.g., panning a passing cyclist or vehicle across the frame) for a dynamic, realistic soundscape.
- **J-Cuts:** Extend the incoming clip's audio/ambience *before* the visual cut and fade it in smoothly so the transition feels motivated and seamless.
- **L-Cuts:** Let the outgoing scene's audio linger and fade out *after* the visual cut—this smooths edits even when cutting to a completely different setting.

## 7. Blend & Sculpt with Three Core Effects

Use three core processors on almost every project (see [Effects & Mixing Reference](./references/effects-and-mixing.md) for practical recipes):

- **Reverb:** Create a sense of space and distance—match room size (subtle for small rooms, larger decay for halls/churches), soften dry/abrupt SFX, and push close recordings further into the background.
- **EQ (Carving & Tone):** Enhance voices and carve overlapping vocal frequencies out of music tracks so dialogue cuts through without simply burying the music.
- **High-Pass & Low-Pass Filters:** Cut lows (high-pass) to mimic thin speakers like phones, or cut highs (low-pass) to create muffled, behind-door, or underwater effects.

## 8. Mix, Protect Headroom & Verify Playback

1. Balance levels consistently across the entire film and watch your dB meters so stacked layers never clip into the red.
2. If your internal track ratios feel right but overall output peaks are too hot, lower the **master bus** (e.g., **Bus 1** in DaVinci Resolve) to preserve clean headroom.
3. **DaVinci Resolve YouTube Normalization:** On the **Deliver** page under **Audio**, enable **Audio Normalization** to match YouTube's loudness standard and reduce unwanted platform re-compression.
4. **Multi-Speaker QA:** Listen to the exported video across multiple playback systems (headphones, desktop/studio speakers, phone/laptop speakers) before publishing.

See [Effects & Mixing Reference](./references/effects-and-mixing.md) for track layout, filter comparisons, and the final QA checklist.

---
*Adapted from Jacob Nordin's ["Sound Design for Cinematic Filmmaking | My Process"](https://www.youtube.com/watch?v=I66_LmOTlSk).*
