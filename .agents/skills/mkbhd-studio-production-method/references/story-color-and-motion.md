# Story, Color & Motion Reference

Department-level checklists and recipes from MKBHD's lead editor (Mariah Zenk), art director/colorist (Vinh Dang), and head of motion design (Michael Emerick).

---

## 1. Story Crafting Playbooks (Lead Edit)

### Scenario A: Too Much Footage (Subtraction)
- **Build the spine first:** Lay down the A-roll explanation as structural backbone, then sync multi-cam on-site footage around it.
- **Keep every draft:** Never permanently discard early assemblies—duplicate sequences so you can rescue cut ideas later.
- **Color-code & label timeline clips:** Visually audit your timeline at a glance to spot overused sources or neglected angles.
- **Resolve tense mismatches:** Avoid awkwardly forcing past-tense A-roll commentary over present-tense on-site footage just because an outline said "intercut."
- **Use fresh eyes:** Once you know every clip intimately, you lose objectivity—have someone unfamiliar watch a cut and flag what feels confusing.
- **Kill off-topic darlings:** Even genuinely funny or dramatic moments (e.g., losing a phone in a robo-taxi) should be cut if they derail the core informational promise to the audience.

### Scenario B: Too Little Footage (Visualizing Abstract Topics)
- **Never tell without showing:** Pull relevant archive clips to keep visual momentum alive when new B-roll is scarce.
- **Set honest expectations in the intro:** An opener must both hook the viewer and accurately preview the tone/era of what follows (e.g., framing an 11-year-old archive clip honestly instead of faking a high-octane montage).
- **Use music as transitions, not wallpaper:** On review/product pieces, keep music cues brief (~20–30s) so the edit doesn't feel like an advertisement; use music subliminally to signal vibe and chapter shifts.

---

## 2. Color Prep, LUTs & Film Emulation (Color)

### Pre-Production & Capture
- **80/20 Rule:** Nail **80%** on set (key/fill lighting, ceiling-bounced background hue tests on camera) before touching post (**20%**).
- **Log & Bit Depth:** Shoot **10-bit Log** rather than 8-bit whenever possible so highlights and skin tones hold up under grading pushes.

### LUTs & Profiled Plugins
- **Stock Rec.709 LUT caveat:** Many camera makers ship one generic Log LUT across cameras that actually render Log differently (Canon C70 vs. R5 vs. C300 Mark II; Sony S-Log3 across bodies). RED and ARRI stock transforms are generally more reliable.
- **Better alternatives:** Use camera-matched custom LUTs (e.g., Tyler Stalman LUTs) or camera-profiled plugins like **Dehancer Pro** (selecting exact camera + gamut, e.g., Canon C70 `C-Log 2 / Cinema Gamut`).
- **Adjustments:** Use the **Offset** wheel for clean global exposure nudges, pull saturation back if stylized transforms run hot, and apply film traits carefully:
  - **Halation:** Subtle red edge glow around high-contrast highlights for a warm, organic/retro feel.
  - **Bloom:** Software diffusion around highlights; dial intensity to fit the project.
  - **Film gauge characteristics:** Smaller gauges (e.g., `8mm`) bloom/soften heavily; larger gauges (`70mm`) stay cleaner and more modern.

---

## 3. Motion Design Workflow & Recipes (Graphics)

### Design-First Vector Pipeline
1. Build flat layouts in **Adobe Illustrator** before opening After Effects so every piece lives on clean, independent vector paths.
2. **Oversimplify UIs:** Reduce complex apps (e.g., Final Cut Pro or YouTube) to 2–3 iconic cues (play button, timecode, basic frame) so viewers aren't distracted wondering which slider you're talking about.
3. Port vectors cleanly into After Effects (e.g., via **Overlord**).

### Top 3 Animation Principles
- **Easing:** Always ease keyframes (slow start → fast middle → slow stop) instead of linear robotic motion. Tools like **Motion Studio** (Mt. Mograph) let you dial repeatable percentages (e.g., `50%` out / `20%` in) instead of manually fighting graph handles every time.
- **Timing:** Sync visual transitions directly to the exact word/beat in narration—even a `0.5s–1.0s` delay makes visuals feel disconnected.
- **Staging:** Introduce elements sequentially (step 1: shapes → step 2: frame → step 3: highlight/spotlight) so viewers never have to parse narration and competing animations simultaneously.

### After Effects Recipes
- **Subtle Stylized Glow:** Apply **Stylized → Glow**, optionally duplicate for layered falloff, then dial intensity way back so it adds subtle brand energy without blowing out edges.
- **Hand-Drawn / Stop-Motion Vector Texture:** Combine **Turbulent Displace** (stacked at 2–3 sizes for organic edge wobble/grunge) with a **posterized-time `wiggle`** expression (e.g., updating random seed every ~3 frames/seconds) so clean geometric shapes feel tactile.
