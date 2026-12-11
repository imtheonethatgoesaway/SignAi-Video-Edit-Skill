# Premiere Pro Multi-Cam Shortcuts & Troubleshooting

## 1. Essential Multi-Cam Keyboard Shortcuts

| Action | Windows Shortcut | macOS Shortcut | When Used |
| :--- | :--- | :--- | :--- |
| **Switch Angle Live (1–9)** | `1`, `2`, `3` ... | `1`, `2`, `3` ... | During playback with Multi-Camera View active |
| **Rolling Edit (Temporary)** | Hold `Ctrl` + drag edit point | Hold `Cmd` + drag edit point | Slide angle cut frame left/right without breaking sync |
| **Enable / Disable Clip** | `Shift + E` | `Shift + E` | Cleanly mute coughs/cross-talk on `All Cameras` audio tracks |
| **Set In Point** | `I` | `I` | Mark `00:00` sync frame in Source Monitor (`In Points` sync mode) |
| **Constant Power Audio Fade** | `Ctrl + Shift + D` | `Cmd + Shift + D` | Eliminate clicks/pops at tightened dialogue cuts |

---

## 2. Multi-Cam Sync & Audio Decision Matrix

| Scenario | Recommended Sync Method | Audio Sequence Setting | Why |
| :--- | :--- | :--- | :--- |
| **2+ cameras + external XLR recorder (in-studio)** | `Audio` (waveform) | `All Cameras` | No clapper required; preserves isolated mic control per speaker |
| **Riverside / SquadCast local downloads** | `In Points` (`I` at start) | `All Cameras` | Identical file start times make `In Points` instant and exact |
| **Single master room mic / single speaker** | `Audio` | `Camera 1` | Avoids duplicate audio tracks in edit sequence |
| **Camera hit 30-min record split** | Prep timeline + `Synchronize` -> `Nest` | `All Cameras` (after nesting) | Turns interrupted segments into one continuous camera angle |

---

## 3. Troubleshooting Checklist

1. **Multi-Camera View shows only 1 camera:** Right-click Program Monitor or click **`+` Button Editor** -> enable **Toggle Multi-Camera View**; verify the sequence clip is actually a Multi-Camera clip (`Right-click clip > Multi-Camera > Enable`).
2. **Color grade disappears or needs copying across 100 cuts:** Don't grade on the edit timeline! Right-click the Multi-Camera Source Sequence in the Project panel **`> Open in Timeline`** and grade each camera track once.
3. **Need to freeze/lock multicam cuts before sending to VFX/rotoscoping:** Duplicate your edit sequence, select all multicam clips **`> Right-click > Multi-Camera > Flatten`** so each cut becomes a direct reference to its underlying camera file.
4. **9:16 Auto Reframe crops out a speaker during wide two-shot:** Use the **Split-Screen Multicam Angle** (`Split Cam`) or duplicate/tweak tracking keyframes in `Effect Controls`.
