# READ 2 · HOW — Premiere Pro Playbook (`Premiere · default`)

> App-specific execution guide for Steps `01` through `08`, `Final`, and `Clipper` inside **Adobe Premiere Pro** (using local **WhisperX** for `02` single-pass transcription & forced word alignment and **HeyGen HyperFrames** for `05 Graphics + Captions`). Always read [READ 1 · WHAT — The Look](./the-look.md) first.

---

## App Routing Selector

| App Choice | Routing |
| :--- | :--- |
| **`Premiere · default`** | Follow this playbook (`premiere-pro-*` skills + `premiere-pro` MCP + HeyGen HyperFrames). |
| **`Resolve`** | Use [davinci-resolve-youtube-editing](../../davinci-resolve-youtube-editing/SKILL.md) with the exact specs in `the-look.md`. |
| **`CapCut` / `Final Cut`** | Apply `the-look.md` numbers manually inside CapCut or Final Cut Pro. |
| **`No app · on request`** | Render end-to-end via HeyGen HyperFrames + FFmpeg only when the user explicitly asks to skip NLE assembly. |

---

## Step-by-Step Execution in Premiere Pro

### `01` · Intake (`automatic` — Copied, Never Touched)
- Copy raw camera or screen-recording files into `<ProjectRoot>\01_Footage\` (never edit, rename, or transcode in place inside the original source folder).
- Verify Premiere MCP connection first: call `verify_premiere_connection` (`launchIfNeeded: false`). If `retry: false` and `userActionRequired: true`, display `nextStep` verbatim and stop until **Window > Extensions > MCP Bridge** is reopened.

### `02` · Rough Cut (`AI cut` — Transcribed Once via WhisperX)
- Run **one** local transcription + forced word-alignment pass with **WhisperX** (`D:\uv\bin\whisperx.exe`, with caches stored on `D:\` via `HF_HOME=D:\whisperx\cache\huggingface` and `TORCH_HOME=D:\whisperx\cache\torch`):
  ```powershell
  whisperx "<ProjectRoot>\01_Footage\<clip>" --model small --device cpu --compute_type int8 --output_format json --output_dir "<ProjectRoot>\02_Transcript"
  ```
- Optional flags: add `--language <code>` (e.g., `en`) to skip language detection, `--output_format all` (plus `--highlight_words True` for word-highlighted `.srt`/`.vtt`), or `--diarize --hf_token <TOKEN>` (with optional `--min_speakers` / `--max_speakers`) for multi-speaker podcasts/interviews.
- The resulting `<ProjectRoot>\02_Transcript\<stem>.json` contains VAD-segmented speech with `wav2vec2` forced-aligned `segments[].words[]` (`start`, `end`, `word`). Build the **edit decision list (EDL)** and **finished script** from this single transcript (trimming dead air, filler words, and false starts while preserving hook -> conflict -> "Last Dab" payoff), and reuse the same JSON downstream in Step `05` and `Clipper`.

### `proof gate` (Every Cut Measured · Real, Trimmable Clips)
- Import only missing footage from `<ProjectRoot>\01_Footage\` via `import_media` (`list_project_items` first to avoid duplicates).
- Rebuild every EDL segment on `V1`/`A1` using `add_to_timeline` with exact `sourceInPoint`, `sourceOutPoint`, `time`, `insertMode: "overwrite"`, and `linkAudio: true` — **never drop a pre-rendered flat video** onto the timeline.
- Run `list_sequence_tracks` and `get_clip_properties` to confirm every cut's start time, duration, and `A1`/`V1` alignment before proceeding.

### `03` · Audio Polish (`measured`: `-17 LUFS` -> `-6 dBFS`)
- Separate tracks (`A1`/`A2` dialogue, `A3`/`A4` SFX, `A5` optional music).
- Apply `Audio Track Mixer > Parametric Equalizer` (`Vocal Enhancer`: HPF `80–100 Hz`, `-3 dB @ ~300 Hz`, subtle `2.5–4.5 kHz` clarity) and light `DeNoise` (`<= 20%`, or `0` if clean).
- Place **`Hard Limiter`** (`Maximum Amplitude: -6.0 dB` ceiling) + **`Loudness Meter`** on the Master `Mix` track; calibrate `Input Boost` (resetting meter before each ~15s speech pass) until integrated dialogue sits at **`-17 LUFS`** with peaks at or below **`-6 dBFS`**. *(Adjust to `-14 LUFS` / `-1.0 dBTP` at final export only if required by locked platform specs.)*

### `04` · Grade (`camera only` — Long-Form + Explainer)
- **Check Scope First:** If the project is **TikTok/raw** or **screen rec**, **skip Step `04`** and go straight to Step `05`.
- For **camera long-form + explainer**: follow [premiere-pro-lumetri-color-grading](../../premiere-pro-lumetri-color-grading/SKILL.md) — enable wide-gamut Log/RAW color management, verify `Waveform (Luma)`, `RGB Parade`, and `Vectorscope YUV` (Skin-Tone Line), match multi-cam angles in `Comparison View`, and build the global look on a top `Adjustment Layer` (`Noise 5%`).

### `05` · Graphics + Captions (`plan -> build -> converge` via HeyGen HyperFrames)
Follow [premiere-pro-hyperframes-graphics](../../premiere-pro-hyperframes-graphics/SKILL.md):
1. **`5a` Plan:** Storyboard every graphic beat, cue timestamp, track role (`V2` behind-subject, `V3+` overlay, or `V1`/`V2`/`V4`/`V5` rotoscoped sandwich), and safe area. Reuse the Step `02` WhisperX JSON (`<ProjectRoot>\02_Transcript\<stem>.json`).
2. **`5b` Build:** Scaffold in `<ProjectRoot>\HyperFrames\<pack>`, search `/hyperframes-registry` (`catalog` / `add`), author transparent `#root` layers (`--format mov` alpha for overlays/captions/behind-subject; `--format mp4` for opaque backdrops) at exact sequence `--fps`, import into `"Graphics"` bin (`create_bin` + `import_media`), and place via `add_to_timeline` with **`linkAudio: false`**.
3. **`QA gate`:** Run HyperFrames `lint`, `check --json`, and `snapshot` (`--at`/`--range`/`--composition`), then verify Premiere placement via `list_sequence_tracks` and `get_clip_properties`.
4. **`5c` Converge:** Perform a fresh-eyes review of the composited timeline/snapshots. Fix any defects in **`1 review round`** maximum (always bumping rendered filenames `_v2.mov` so Premiere's file lock never collides).

### `06` · SFX (`automatic` — From Placed Graphics) & `PASS · opt-in` Music Bed
- Read placed graphic clip `startTime` / `endTime` values from `list_sequence_tracks` on `V2`–`V5`.
- Import/place matching SFX on `A3`/`A4` via `add_to_timeline` (`linkAudio: false`) aligned to each graphic entry/callout/payoff (whooshes on slides, pops on callouts, hits on payoffs).
- **Opt-In Music Bed (`PASS`):** Only if music is opted in for the edit, import music into an `"Audio"`/`"Music"` bin, place on `A5`, and set level to **`flat -20 dB`** (plus `Simple Parametric EQ` `Q=4, Boost=-10 dB` vocal carve if needed).

### `07` · Review (`you` — Taste Only)
- Leave the `.prproj` open and **unsaved** (do not auto-save `.prproj`).
- Present the sequence summary and ask the user to review strictly for **taste, pacing, and creative choices**.

### `08` · Export (`in your app`) -> `Final` (`one command`) -> `Clipper`
- **`08` Export:** User (or Premiere export preset) exports using the locked platform specs in `the-look.md` (16:9 `1920×1080`/`3840×2160` or 9:16 `1080×1920`, matched FPS).
- **`Final` (leaves the app):** Run one verification + delivery command from PowerShell to inspect the export (`ffprobe` if available, non-empty size) and copy it into `Downloads`:
  ```powershell
  Copy-Item -Path "<ExportedFile>" -Destination "$env:USERPROFILE\Downloads\" -Force
  ```
- **`Clipper` (second entry -> re-enters at `01`):** For long-form projects, extract high-retention 9:16 clip candidates from the Step `02` transcript/finished cut and **re-enter at Step `01` (Intake)** as dedicated 9:16 vertical sequences (paired with `premiere-pro-reels-pexels-broll` or `premiere-pro-kinetic-podcast-reels` / `premiere-pro-ai-rotoscoping`).
