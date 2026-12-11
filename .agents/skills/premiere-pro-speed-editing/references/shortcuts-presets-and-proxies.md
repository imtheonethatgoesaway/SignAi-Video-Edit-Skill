# Shortcuts, Presets & Proxies Reference

Lookup tables and checklists for the Premiere Pro Speed-Editing workflow.

---

## 1. Cross-Platform Speed Shortcuts

| Action | Windows | macOS | Notes |
| :--- | :--- | :--- | :--- |
| Ripple Trim Previous Edit to Playhead | `Q` | `Q` | Cuts left to previous edit and closes gap |
| Ripple Trim Next Edit to Playhead | `W` | `W` | Cuts right to next edit and closes gap |
| Add Edit (cut selected tracks) | `Ctrl+K` | `Cmd+K` | Replaces manual Razor clicks |
| Ripple Delete clip | `Alt+Delete` | `Option+Delete` | Deletes clip and closes gap in one step |
| Close empty gap | `Delete` | `Delete` | Select gap, press Delete |
| Track Select Forward | `A` | `A` | Selects and shifts all downstream clips |
| Jump to Effect Controls | `Shift+5` | `Shift+5` | Fast panel switch |
| Jump to Project Panel | `Shift+1` | `Shift+1` | Fast panel switch |
| AI Content Search in Project | `Shift+Ctrl+F` | `Shift+Cmd+F` | Search clips by visual content (e.g., `"face"`) |

### Recommended Custom Remaps & Ergonomics
- **`1` / `2`:** Ease In / Ease Out (for fast keyframe smoothing).
- **`Shift+N`:** Nest selected clips.
- **Mouse Side Buttons + `Spacebar`:** Map side buttons to **Play Forward** (double-tap for 2× speed) and **Play Backward**, using `Spacebar` to pause so cutting and playback stay separated across hands.

---

## 2. Companion "Reusables" Project & HyperFrames Graphic Packs

Keep one `Reusables.prproj` per client, channel, or brand, opened alongside new edits for direct copy-paste, paired with parametrized **HeyGen HyperFrames** graphic packs:

- **Backgrounds** (color-coded block of branded backgrounds)
- **Recurring B-Roll** (commonly reused shots/overlays)
- **Logos & Watermarks**
- **Sound Effects** (go-to risers, swooshes, pops)
- **HyperFrames Motion Graphics Packs** (titles, lower thirds, callouts, and caption templates built via `data-composition-variables` and batch-rendered to alpha `.mov` stems)

---

## 3. Preset Saving Rules & Variations

- **Multi-effect stacks:** Select all desired effects in Effect Controls → right-click → **Save Preset** to bundle color grades, blurs, and transforms together.
- **Anchor timing:** For animated Transform/motion effects, set **Type → Anchor to In Point** (or Out Point) so intro/outro animation speed stays identical across different clip lengths.
- **Save intensity tiers:** Build variations upfront (e.g., `Zoom Out` and `Zoom Out Aggressive`) instead of tweaking keyframes on every clip.

---

## 4. Timeline Lag & Proxy Checklist

- [ ] **Step 1 — Lower Playback Resolution:** Set Program Monitor dropdown to **`1/8`** for immediate smooth scrubbing.
- [ ] **Step 2 — Create Quarter-Size Proxies:** Right-click lagging 4K/A-roll clips → **Proxy → Create Proxies** → choose **Quarter frame size** (e.g., `960×540` for 4K) → **OK** (renders in Media Encoder).
- [ ] **Step 3 — Enable Toggle Proxies:** Click **Toggle Proxies** on the Program Monitor toolbar (add it via the **`+` Button Editor** if not visible).
- [ ] **Export reassurance:** Final exports automatically use the full-resolution source files, not the proxies.

---

## 5. Workflow Accelerator Tools Referenced

- **HeyGen HyperFrames:** Default graphics engine for titles, lower thirds, kinetic captions, charts, and transitions (`/hyperframes-registry` + `--batch` alpha `.mov` renders imported into Premiere via MCP).
- **Cockpit:** Folder-to-bin **Sync**, **Quick Search** for effects/transitions, **Custom Commands** (e.g., `Remove All Effects`, `Perfect Pitch` speed-up pitch correction), and automated podcast multicam first passes.
- **Epidemic Sound (Premiere Extension):** In-app music/SFX browsing with AI vibe search.
- **Keyrails:** Locks keyframe velocity handle drags strictly horizontal so easing adjustments (e.g., Rotation) stay flat without unwanted wobble.
