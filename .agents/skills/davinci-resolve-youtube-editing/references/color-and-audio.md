# Color Correction & Fairlight Audio Reference

Detailed guidance for Steps 9 and 10 of the DaVinci Resolve YouTube editing workflow.

---

## Primary Color Correction (Color Page)

Work through these four controls sequentially on a representative clip before copying the grade to the rest of your timeline.

### 1. White Balance (Eyedropper)
- Select the **White Balance eyedropper** tool in the Color Wheels palette.
- Click a neutral, bright **white** object in the frame (e.g., a white plate, shirt collar, or sheet of paper—avoid blown-out specular highlights).
- Check the **Temp** and **Tint** readouts to confirm Resolve compensated accurately (for example, cooling down an overly warm shot and adding green to counter excess magenta).

### 2. Exposure (Color Wheels)
Think of the four primary wheels as:
- **Lift** → Shadows (darkest areas)
- **Gamma** → Midtones (skin tones and main subjects)
- **Gain** → Highlights (brightest areas)
- **Offset** → Overall exposure across the entire image

If an adjustment goes too far, click the circular **Reset** arrow on that specific wheel rather than resetting the entire node.

### 3. Contrast & 4. Saturation
- **Contrast:** Nudge upward slightly so the image has punch without crushing shadows or clipping highlights.
- **Saturation:** Raise gently (around **`55`** is a reliable subtle starting point; pushing too high makes skin tones look unnatural).
- **A/B Check:** Toggle color bypass on and off to verify the graded shot looks cleaner, more balanced, and more appealing than the raw clip.

### Propagating Grades Efficiently
- To copy a finished grade to all clips in the timeline: select the graded clip → press `Ctrl+C` (`Cmd+C`) → select all target clips with `Ctrl+A` (`Cmd+A`) → press `Ctrl+V` (`Cmd+V`).
- **Workflow Tip:** If you know you will color-correct your talking-head footage, apply the primary grade to your **uncut A-roll** first before slicing it into segments. Every subsequent cut inherits the grade automatically.

---

## Dialogue Levels & Fairlight EQ (Fairlight Page)

Clear voice audio matters more to viewer retention than almost any visual effect.

### 1. Track-Level Gain Staging
- Adjust the **Track `A1` fader** rather than individual clips so every A-roll cut shifts uniformly.
- Watch the loudness meter during normal speech and aim for peaks around **`-3 dB` to `-6 dB`**.
- Confirm `A2` (background music) sits cleanly underneath (around `-30 dB`).

### 2. Isolate Dialogue
- Click **`S` (Solo)** on Track `A1` (or mute `A2`) so you hear only the voice without music masking subtle resonances.
- Double-click the **EQ** box on `A1` in the mixer panel to open the 6-band parametric equalizer.

### 3. Six-Band Lav/Dialogue EQ Recipe

| Band | Purpose | Action |
| :--- | :--- | :--- |
| **Band 1** (Low Cut / High-Pass) | Remove room tone & rumble | Enable and sweep up below the lowest fundamental frequencies of the voice so non-vocal rumble is cut out. |
| **Band 5** (High Shelf / Boost) | Add vocal presence & clarity | Apply a gentle boost for crisp articulation. Stop well short of harshness or ear-fatiguing sibilance. |
| **Bands 3 & 4** (Sweep-and-Cut) | Remove boxy, muffled, or tinny resonances | 1. Raise the band's gain temporarily and narrow the **Q (bandwidth)** factor.<br>2. Loop/play speech and sweep the frequency left/right until you hear an unpleasant booming, honky, or echoey/tinny ring.<br>3. Pull that band's gain down to around **`-6 dB`** and widen the Q slightly to smooth the cut. |

### 4. Verify & Restore Mix
- Toggle the EQ power button off and on while listening to confirm the voice sounds fuller, cleaner, and less muffled.
- Close the EQ window and **unsolo `A1`** so background music returns to the mix before moving to export.
