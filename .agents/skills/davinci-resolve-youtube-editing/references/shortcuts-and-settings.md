# Shortcuts, Targets & Export QA Reference

Quick lookup for keyboard shortcuts, numerical targets, and pre/post-export checks.

---

## Cross-Platform Keyboard Shortcuts

| Action | Windows | macOS |
| :--- | :--- | :--- |
| Undo last action | `Ctrl+Z` | `Cmd+Z` |
| Blade / split clip at playhead | `Ctrl+B` | `Cmd+B` |
| Set In / Out points | `I` / `O` | `I` / `O` |
| Delete gap or selected clip | `Delete` | `Delete` |
| Duplicate clip or transition | `Alt` + drag | `Option` + drag |
| Add audio volume keyframe | `Alt` + click line | `Option` + click line |
| Copy / Select All / Paste color grade | `Ctrl+C` / `Ctrl+A` / `Ctrl+V` | `Cmd+C` / `Cmd+A` / `Cmd+V` |

---

## Folder Structure & Numerical Targets

### Project Directory Layout
```text
<ProjectName>/
├── A-Roll/
├── B-Roll/
├── Music/
└── Exports/
```

### Recommended Settings & Baselines

| Stage | Parameter | Target / Setting |
| :--- | :--- | :--- |
| **Slow Motion** | 60 fps B-roll on 24 fps timeline | `40%` clip speed |
| **Dialogue Level (`A1`)** | Speech peaks | `-3 dB` to `-6 dB` |
| **Music Level (`A2`)** | Intro / Background | `-24 dB` (intro) → `-30 dB` (under voice) |
| **Music Fades** | Corner fade handles | ~`2 seconds` in/out |
| **Text Transition** | Push duration & motion | `Push Up` / `Push Down`, ~`14 frames`, **Ease In and Out**, **Motion Blur** on |
| **Color Correction** | Subtle saturation baseline | ~`55` |
| **4K Deliver Preset** | Render settings | **Single Clip**, **Export Video**, **QuickTime**, **H.264**, **`3840×2160`** |

---

## Pre-Export & Post-Export QA Checklist

- [ ] **No leading gap:** Timeline starts cleanly at frame 0 with no dead space before the first clip.
- [ ] **B-roll audio clean:** B-roll was dragged via **Video Only** (or muted) so ambient mic audio doesn't clash with `A1`.
- [ ] **Mix unsoloed:** `A1` is **not** soloed and `A2` music is unmuted.
- [ ] **Exact In/Out range:** On the Edit page, timeline `I` and `O` points sit tightly on the first and last frames so no trailing black screen renders.
- [ ] **External playback check:** Play the exported file from `<ProjectName>/Exports/` outside DaVinci Resolve from start to finish to catch render glitches, dropped frames, or audio sync issues.
