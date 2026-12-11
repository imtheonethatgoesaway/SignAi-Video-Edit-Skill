# READ 1 · WHAT — The Look (Style, Numbers & Specs)

> App-agnostic production specification. **The Look is identical across every editing app** (`Premiere · default`, `Resolve`, `CapCut`, `Final Cut`, or `No app · on request`). Read this **first**, then read [READ 2 · HOW — Premiere Pro Playbook](./premiere-playbook.md).

---

## 1. Source, Intake (`01`) & Rough Cut (`02`)

| Stage | Rule | Output / Artifact |
| :--- | :--- | :--- |
| **`SOURCE` · Raw footage** | Camera or screen recording remains immutable on disk | Original source folder |
| **`01` · Intake (automatic)** | **Copied, never touched.** Copy raw media into a working project intake folder before any processing or import | Working copy in `<ProjectRoot>\01_Footage\` |
| **`02` · Rough cut (AI cut)** | **Transcribed once via WhisperX.** Derive the **edit decision list (EDL)** and **finished script** from that single word-aligned transcript; reuse the same JSON for captions (`05`) and `Clipper` spin-offs | Single WhisperX transcript (`<stem>.json` with forced word-level timestamps), EDL, finished script |

### Real Timeline Rule & `proof gate`
- **Never a flat render:** Rebuild the rough cut in the editing app as **real, trimmable clips** so every cut boundary can be adjusted downstream.
- **`proof gate` (every cut measured):** Before any audio, color, or graphics work begins, verify every timeline cut's exact `startTime`, `sourceInPoint`, `sourceOutPoint`, `duration`, and A/V sync lock against the EDL.

---

## 2. Audio Polish (`03`) & Opt-In Music Bed (`PASS`)

| Stage | Target Numbers | Rules |
| :--- | :--- | :--- |
| **`03` · Audio polish (measured)** | **`-17 LUFS` integrated -> `-6 dBFS` true-peak ceiling** | Clean dialogue first (HPF `80–100 Hz`, `-3 dB @ ~300 Hz` mud cut, light de-noise `0–10%`), measured on Loudness Meter. *(Apply `-14 LUFS` / `-1.0 dBTP` master boost only at final export if required by locked platform specs.)* |
| **`PASS · opt-in` · Music bed** | **`flat -20 dB`** | **Opt-in only** — never add music unless requested/opted in for the edit. When opted in, lay the music bed flat at `-20 dB` (with optional vocal EQ carving) between `06 SFX` and `07 Review`. |

---

## 3. Color Grade Scope (`04`)

- **`camera only` (Long-form + Explainer):** Run primary balance, Log/RAW color management, Lumetri Scopes verification, shot matching, and Adjustment Layer look on camera footage.
- **Skip Rule:** **`TikTok/raw` and `screen rec` skip Step `04`** completely and route directly from **`03 Audio polish`** -> **`05 Graphics + Captions`**.

---

## 4. Graphics + Captions (`05`: `plan -> build -> converge`)

Default graphics engine: **HeyGen HyperFrames** (titles, lower thirds, kinetic typography, behind-subject frames/words, animated captions, callouts, charts, transitions, backdrops).

| Sub-step | What Happens | Spec & Acceptance Numbers |
| :--- | :--- | :--- |
| **`5a` · Plan** | **Storyboard every beat** before scaffolding | Lock cue timestamps, visual intent, Premiere track (`V2` behind-subject, `V3+` overlay), and safe zones |
| **`5b` · Build** | **Render and place** via HyperFrames + MCP | Transparent `#root` `--format mov` (alpha) for overlays/captions; `--format mp4` for opaque backdrops; `--fps` matched to sequence; `linkAudio: false`; 90% action-safe & 80% title-safe (`y <= 1248` / `>= 672px` from bottom on `1080×1920`, `<= 3` words on high-energy reels) |
| **`QA gate`** | Automated & visual gate | `lint` clean, `check --json` zero errors, `snapshot` visually inspected, `list_sequence_tracks` & `get_clip_properties` verified |
| **`5c` · Converge`** | **Fresh-eyes review** | **`defects -> fix · 1 review round`** maximum (bump `_v2.mov` on revision) before advancing to `06 SFX` |

---

## 5. Automatic SFX (`06`) & Taste-Only Review (`07`)

- **`06` · SFX (automatic, from placed graphics):** Generate/place SFX directly from the placed graphic timestamps in `05` (whooshes on graphic slides/motion, highlight pops on callouts/reveals, hits on payoffs, risers strictly on genuine payoffs).
- **`07` · Review (you — taste only):** All technical gates (`proof gate`, measured audio, `QA gate`, and `1 review round`) are already green. Human review is strictly for creative taste and pacing.

---

## 6. Locked Platform Export Specs (`08`), `Final` & `Clipper`

| Platform / Format | Resolution | FPS | Codec / Container | Audio Target |
| :--- | :--- | :--- | :--- | :--- |
| **YouTube Long-Form / Explainer (16:9)** | `1920×1080` or `3840×2160` | Match source (`24` / `30` / `60`) | H.264 / MP4 (`High`, 2-pass or high CRF) | `-17 LUFS / -6 dBFS` polish (or `-14 LUFS / -1.0 dBTP` platform master) |
| **Reels / Shorts / TikTok (9:16)** | `1080×1920` | Match source (`24` / `30` / `60`) | H.264 / MP4 | `-17 LUFS / -6 dBFS` polish (or `-14 LUFS / -1.0 dBTP` platform master) |

- **`08` · Export (in your app):** Render from the editing app using the locked platform specs above.
- **`Final` (one command · leaves the app):** Verify the exported file (non-empty, expected duration/dimensions/FPS) and **save a copy in `Downloads`** (`%USERPROFILE%\Downloads`).
- **`Clipper` (second entry · long-form -> 9:16 clips):** Select high-retention moments from the finished long-form cut/transcript and **re-enter the pipeline at `01` (Intake)** for 9:16 vertical production.
