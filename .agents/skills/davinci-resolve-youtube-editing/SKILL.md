---
name: davinci-resolve-youtube-editing
description: >-
  End-to-end workflow for editing a YouTube video in DaVinci Resolve from raw footage to 4K export.
  Use this skill when guiding, planning, or troubleshooting a DaVinci Resolve edit covering folder
  organization, Media Pool import, A-roll/B-roll assembly, slow motion, background music ducking,
  animated text and transitions, Dynamic Zoom, primary color correction, Fairlight dialogue EQ,
  and Deliver page export.
---

# DaVinci Resolve YouTube Editing Workflow

A start-to-finish runbook for editing talking-head and B-roll YouTube videos in DaVinci Resolve. Shortcuts list Windows first and macOS in parentheses where they differ.

## 1. Organize Footage on Disk

Before opening DaVinci Resolve, create a dedicated project root folder (e.g., `<ProjectName>/`) so media links stay intact:

- `A-Roll/` — Primary talking-head footage containing your main spoken audio.
- `B-Roll/` — Supplemental visuals, cutaways, and alternate camera angles.
- `Music/` — Background music and sound effects (can be added when ready for audio).
- `Exports/` — Destination folder for rendered output files.

## 2. Create Project & Import Preserving Bins (Media Page)

1. Open DaVinci Resolve → click **New Project** → name it (e.g., `<ProjectName>`) → **Create**.
2. Switch to the **Media** page (bottom navigation bar).
3. Drag your `<ProjectName>/` folder from Finder/Explorer **directly onto `Master`** in the left bin sidebar—not into the open Media Pool area—so Resolve preserves your `A-Roll` and `B-Roll` subfolder hierarchy.
   - *Fix if misplaced:* press `Ctrl+Z` (`Cmd+Z`) and re-drag onto `Master`.
4. **Verify:** Confirm `Master` expands to show nested `A-Roll` and `B-Roll` bins.

## 3. Cut Down A-Roll (Edit Page)

1. Switch to the **Edit** page.
2. Double-click an A-roll clip to load it in the Source Viewer. Optionally press `I` (in point) and `O` (out point) to pre-trim setup time before dragging it to the timeline.
3. Trim bad takes at the start by dragging the left clip edge, then click the leading empty gap and press `Delete` so the video begins cleanly at frame 0.
4. Play through the A-roll and use the **audio waveform** on `A1` to spot silence, retakes, and pauses.
5. Split and remove fluff using the **Blade tool** or `Ctrl+B` (`Cmd+B`), then select unwanted segments and press `Delete` (or delete gaps) to tighten pacing.

## 4. Layer B-Roll & Slow Motion

1. Preview B-roll clips in the Source Viewer and mark tight `I` and `O` points around the desired action.
2. Drag using the **Video Only** icon (bottom of the viewer) onto Track `V2` above your A-roll so B-roll audio does not collide with dialogue and A-roll timing stays untouched.
3. Place alternate angles (e.g., top-down/overhead shots) directly over A-roll jump cuts to mask edits and clarify steps.
4. **Slow motion (60 fps → 24 fps timeline):** Right-click a 60 fps B-roll clip on the timeline → **Change Clip Speed** → set **Speed %** to **`40%`** for smooth cinematic slow motion, then trim the clip length to fit.

## 5. Add Background Music & Ducking

1. Import your music track into a `Music` bin under `Master` and drag it onto Audio Track 2 (`A2`). For educational/tutorial content, pick simple, non-competing background music.
2. Set the baseline music volume to around **`-30 dB`** via the clip volume line or **Inspector → Audio** so it supports the voice without overpowering it.
3. **Ducking after the intro:** Hold `Alt` (`Option`) and click the volume line on `A2` to add two keyframes—raise the intro section (e.g., **`-24 dB`**) and ramp down to **`-30 dB`** as soon as the main narration begins.
4. Drag the white upper-left and upper-right corner handles on the music clip inward (e.g., ~2 seconds) for smooth fade-ins and fade-outs.

## 6. Add Styled Text Callouts

1. Open **Effects → Titles → Basic Text** and drag it onto a video track above your B-roll (`V3`).
2. Select the text clip and configure copy, font, scale, and `X`/`Y` position in the **Inspector**.
3. Enable **Drop Shadow** and adjust its offset so text stays legible against bright or busy footage.
4. Use the circular reset icon next to any individual Inspector property (or `Ctrl+Z` / `Cmd+Z`) to revert a single tweak.

## 7. Animate Text & Clips with Transitions

1. Open **Effects → Video Transitions**, search for **Push**, and drag it onto the start of the text clip (~**14 frames**).
2. In the Inspector, set the preset to **Push Up**, change **Ease** to **Ease In and Out**, and enable **Motion Blur** to eliminate jitter.
3. Hold `Alt` (`Option`) and drag that transition to the end of the text clip, then switch its preset to **Push Down** (shorten the transition duration if the text exits too quickly).
4. Hold `Alt` (`Option`) and drag the finished text clip to duplicate its styling and animations for other callouts; update only the text string.
5. Optionally apply the same Push transition between A-roll and B-roll clips for dynamic cutaways.

## 8. Add Digital Camera Movement (Dynamic Zoom)

For static tripod shots that need subtle energy:

1. Make cuts around the on-camera segment you want to animate.
2. Select the clip → **Inspector → Dynamic Zoom** → toggle it **On** (leave **Linear** for steady motion, or pick **Ease In** / **Ease Out** for ramped speed).
3. Click the Viewer overlay dropdown (bottom-left of the Timeline Viewer) and choose **Dynamic Zoom**.
4. Adjust the **green frame** (start framing) and **red frame** (end framing) to create a gentle digital push-in or pull-out.

## 9. Primary Color Correction (Color Page)

Apply primary adjustments in order on the **Color** page:

1. **White balance:** Use the eyedropper on a true bright white reference in the shot.
2. **Exposure:** Balance **Lift** (shadows), **Gamma** (midtones), **Gain** (highlights), and **Offset** (overall exposure).
3. **Contrast:** Add a subtle bump.
4. **Saturation:** Increase subtly (around **`55`** as a natural baseline).

Copy the grade across matching clips with `Ctrl+C` → `Ctrl+A` → `Ctrl+V` (`Cmd+C` → `Cmd+A` → `Cmd+V`). *Pro tip:* Grade uncut A-roll before making cuts so you don't have to paste grades onto dozens of split clips. See [Color & Audio Reference](./references/color-and-audio.md) for detailed wheel and A/B check guidance.

## 10. Audio Mixing & Fairlight EQ (Fairlight Page)

1. Adjust the Track `A1` fader so dialogue peaks consistently around **`-3 dB` to `-6 dB`** while `A2` music sits well underneath.
2. Click **Solo (`S`)** on `A1` and double-click the **EQ** graph to clean up dialogue (especially lapel/lavalier mics): roll off unused low-end room tone, add a gentle high-end clarity boost, and sweep-and-cut narrow boomy or tinny resonances (`~-6 dB`).
3. **Verify:** A/B toggle EQ on and off to confirm fuller, clearer speech, then **unsolo `A1`** so your music track plays again. See [Color & Audio Reference](./references/color-and-audio.md) for the full 6-band EQ recipe.
4. **Cinematic Soundscapes:** For deeper ambience layering, diegetic/non-diegetic SFX, J/L-cuts, panning, reverb, and Deliver-page YouTube audio normalization, load the [Cinematic Sound Design](../cinematic-sound-design/SKILL.md) skill.

## 11. Fresh-Eyes Review & 4K Export (Edit & Deliver Pages)

1. Take a short break—or have a friend watch your edit—to catch pacing issues, jarring cuts, or missed mistakes with fresh eyes.
2. On the **Edit** page, zoom closely into the first and last frames of your timeline and press `I` and `O` so the out point aligns tightly with the final frame (preventing trailing black video).
3. Switch to the **Deliver** page:
   - Set **File Name** and **Location** to `<ProjectName>/Exports/`.
   - Select **Single Clip**, **Export Video**, Format **QuickTime**, Codec **H.264**, Resolution **`3840×2160` (4K)**.
   - Click **Add to Render Queue** → **Render All**.
4. **Verify:** Close or minimize Resolve and watch the exported video file end-to-end in an external media player to confirm there are no render glitches, muted tracks, or black frames.

For a quick lookup of all shortcuts, numeric targets, and pre-export checks, see [Shortcuts & Settings Reference](./references/shortcuts-and-settings.md).

---
*Adapted from the Think Media tutorial ["How to Edit A Video in DaVinci Resolve! (Start to Finish)"](https://www.youtube.com/watch?v=LcGsaIV8QBY).*
