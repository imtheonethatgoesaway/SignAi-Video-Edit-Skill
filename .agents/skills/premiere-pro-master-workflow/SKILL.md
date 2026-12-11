---
name: premiere-pro-master-workflow
description: >-
  Complete end-to-end 8-step video production pipeline (`READ 1: The Look` -> `READ 2: App
  Playbook`, `Premiere · default`) covering immutable intake, single-pass WhisperX transcription +
  word-level rough cut, real-clip `proof gate`, measured audio polish (`-17 LUFS -> -6 dBFS`),
  camera-only grading, HeyGen HyperFrames graphics + captions (`plan -> build -> QA gate -> converge`),
  automatic SFX from placed graphics, opt-in `-20 dB` music bed, taste-only review, locked platform
  export, `Final` Downloads delivery, and `Clipper` 9:16 re-entry.
---

# Premiere Pro Master Production Workflow

Unified production manual built on the canonical **`READ 1 (The Look)` -> `READ 2 (App Playbook)`** 8-step editing pipeline (`Premiere · default`), integrating scriptwriting, narrative pacing, YouTube retention, **WhisperX** single-pass transcription & forced word-level alignment, Premiere Pro speed editing, MCP Reels + Pexels B-roll automation, **HeyGen HyperFrames motion graphics** (default graphics engine), local GPU AI rotoscoping, kinetic podcast reels, multi-camera editing, Lumetri color grading, cinematic sound design, and audio mastering.

---

## 0. Canonical Editing Pipeline (`01–08`, `READ 1 -> READ 2`)

Always follow **`READ 1` (what stays the same in every app)** before **`READ 2` (how to run it in your editing app)**:
- **`READ 1 · WHAT`:** [The Look (Style, Numbers & Specs)](./references/the-look.md)
- **`READ 2 · HOW`:** [Premiere Pro Playbook (`Premiere · default`)](./references/premiere-playbook.md)
- **App Selector:** **`Premiere · default`** | `Resolve` (`davinci-resolve-youtube-editing`) | `CapCut` | `Final Cut` | `No app · on request`

| Stage | Rule / Gate | Numbers & Routing | Detailed Sections / Skills |
| :--- | :--- | :--- | :--- |
| **`SOURCE`** | Raw footage | Camera or screen recording | Original files untouched |
| **`01` · Intake** | `automatic` | **Copied, never touched** into `<ProjectRoot>\01_Footage\` | [Playbook §01](./references/premiere-playbook.md) |
| **`02` · Rough cut** | `AI cut` | **Transcribed once via WhisperX** (`--device cpu --compute_type int8 --output_format json`) -> word-aligned JSON, **EDL** + **finished script** | Sections `1–2`, `4`, `9` |
| **`proof gate`** | **Every cut measured** | Rebuilt as **real, trimmable clips — never a flat render** | [Playbook `proof gate`](./references/premiere-playbook.md) |
| **`03` · Audio polish** | `measured` | **`-17 LUFS -> -6 dBFS`** (`-14 LUFS` / `-1.0 dBTP` at export if platform-locked) | Section `12`, `premiere-pro-audio-mixing` |
| **`04` · Grade** | `camera only` | **Long-form + explainer**; **`TikTok/raw` & `screen rec` skip `04`** | Section `10`, `premiere-pro-lumetri-color-grading` |
| **`05` · Graphics + Captions** | `plan -> build -> converge` | `5a Plan` (storyboard) -> `5b Build` (HyperFrames) -> **`QA gate`** -> `5c Converge` (fresh-eyes, **`1 review round`** max) | Sections `6–8`, `premiere-pro-hyperframes-graphics` |
| **`06` · SFX** | `automatic` | Generated **from placed graphics** (`V2–V5` timestamps) | Section `11`, `cinematic-sound-design` |
| **`PASS · opt-in`** | Music bed *(optional)* | **`flat -20 dB`** (only if opted in; laid between `06` and `07`) | [The Look §2](./references/the-look.md) |
| **`07` · Review** | `you` | **Taste only** (all technical gates already green) | Leave `.prproj` open & unsaved |
| **`08` · Export`** | `in your app` | **Locked platform specs** (`1920×1080`/`3840×2160` or `1080×1920`, matched FPS) | [The Look §6](./references/the-look.md) |
| **`Final`** | `one command` | Leaves the app -> verifies export + **saves a copy in `Downloads`** | [Playbook `Final`](./references/premiere-playbook.md) |
| **`Clipper`** | `second entry` | Long-form -> 9:16 clips; **re-enters at `01` (Intake)** | Sections `5`, `7–8`, `premiere-pro-reels-pexels-broll` |

---

## 1. Scriptwriting & Hook Engineering

Draft and audit scripts from blank page to camera-ready in strict sequence:

### 1.1 Direction (End-First "The Last Dab") & Story Lenses
- **Write "The Last Dab" First:** Lock a final closing line memorable enough that someone would share it on its own. For **short-form**, treat it like a baseball 9-hitter setting up the top of the order so it loops smoothly back into Line 1 on replay.
- **End-First Script Skeleton:** Write `[1. Spoken + Frame-1 Visual Hook]` and `[3. The Last Dab]` first, leave blank space, then fill `[2. The Dance]` with `"but"` / `"therefore"` conflict beats.
- **Story Lenses (Category-of-One Prism):** Skip the crowded obvious angle. Reframe using three prompts:
  - *Follow the money / incentives:* Who profits or loses here?
  - *Reverse the cause:* What hidden constraint forced this outcome?
  - *Zoom out / zoom in:* What does one tiny detail reveal about the whole industry?

### 1.2 Hook Engineering & The 4 Horsemen Mistakes (Fix in Order)
Every winning hook delivers **Topic Clarity** + **On-Target Curiosity** across **2–3 lines** (Line 1: clarity; Lines 2–3: contrast—or 1 combined line) plus a **Frame-1 Visual Hook** (10× stronger than audio alone). Fix mistakes in strict order: **`1. Delay -> 2. Confusion -> 3. Irrelevance -> 4. Disinterest`**:

| Mistake | Symptom | Fix | Before -> After |
| :--- | :--- | :--- | :--- |
| **1. Delay** | Topic delayed behind fluff; 0–2s drop-off | Move topic context to **0–2s** (**Speed to Value**); drop opaque bait (*"Wait till you see this"*) | *"Guys, you won't believe this..."* -> *"Here are three simple ways to improve your gut health."* |
| **2. Confusion** | Jargon, passive voice, or ambiguous phrasing | **6th-grade reading level**, **active voice**, **single-interpretation** phrasing | *"The online money they made is most difficult to earn if..."* -> *"Their secret for earning money online was their journaling practice."* |
| **3. Irrelevance** | Clear topic, unclear why viewer should care | Replace **`I / me / my`** with **`you / your`**; target a **need-to-have pain point** | *"I've struggled with skin problems..."* -> *"If you struggle with acne, try these three things."* |
| **4. Disinterest** | Clear and relevant, but flat—no curiosity loop | Contrast painful baseline **`A`** vs. faster/better/cheaper **`B`** (**Stated** or **Implied**) | **Stated:** *"Most solve acne with Accutane, but this herbal remedy works 3× faster."*<br>**Implied:** *"If you want to solve acne, this herbal supplement is 8× more effective."* |

- **Single-Interpretation Isolation Test:** Read *only* lines 1–2 in isolation; rewrite if two meanings are possible (active voice: *"The dog jumped"*, not *"the jump of the dog"*).
- **6th-Grade Clarity LLM Rewrite Prompt:**
  ```text
  I've written a hook for a short-form video about [TOPIC]. I need help increasing the clarity and the framing of the sentences I used. I want the meaning to be the exact same, but can you rewrite this in a 6th-grade reading level so that there's no misunderstanding from the viewer?
  ```

### 1.3 The Dance, Jagged-Edge Rhythm & 1-on-1 Tone
- **Context <-> Conflict (`"But"` / `"Therefore"`):** Replace flat **`"and then"`** transitions with **`"but"`** (head-fake/complication) or **`"therefore"`** (consequence). Stack **3–4 conflict loops in the first 30 seconds** of short-form scripts.
- **Jagged-Edge Rhythm Test:** Put **each sentence on its own line** and scan the right margin. Mix short, medium, and long sentences (Gary Provost principle) until the right edge forms a **jagged zig-zag**, never flat uniform columns.
- **1-on-1 Tone:** Write like a text or voice note to **one close friend**; while filming, picture (or tape a photo of) that friend next to the lens so you speak *with* them, not *at* a crowd.

---

## 2. Narrative Story Editing & Pacing Flow

Turn raw footage into stories with emotional momentum before touching polish:

1. **Audio-First Pre-Shoot Blueprint:** Record rough **hook & intro VO** upfront, pick **music** matching target energy, and drop key **SFX**. Trim wordy explanations (e.g., 7s -> 2s beat) and capture beat-inspired shot ideas before shooting/cutting video.
2. **Rough Assembly ("Sketch Before You Paint"):** Spot/make **selects** (strip unusable takes) -> order **Beginning -> Middle -> End** with **zero polish** (no heavy SFX, transitions, or color) -> add VO + music -> **watch end-to-end uninterrupted** to diagnose pacing dips and missing beats.
3. **Kill Your Darlings:** Cut any pretty or hard-won shot that does not move the story forward.
4. **3 Pacing Levers & 30-Second Hook Wave:** Alternate tension and breathing room across:
   | Lever | High Energy / Rising Tension | Calm / Breathing Room |
   | :--- | :--- | :--- |
   | **Shot Length** | Short, rapid cuts | Longer, unhurried holds |
   | **Shot Motion** | Chaotic handheld movement | Smooth tripod / stabilized frames |
   | **Music & Sound** | Driving beat, full drums/stems, rising SFX | Soft underscore, stripped stems, or strategic silence |
   - *Sample 30s Hook Wave:* `1. Bare start (no music)` -> `2. Rising SFX + 1s pause` -> `3. Spike (fast cuts/music)` -> `4. Breathe (longer hold)` -> `5. Re-escalate` -> `6. Release (slow shots + drop music)` -> `7. Settle into main story`.
5. **True Flow Beyond Beat-Cutting:**
   - **Intentional Directional Cuts:** Match screen exit/entry motion across cuts (e.g., right-to-left out of Shot A -> right-to-left into Shot B).
   - **Beat Accents (Action-on-Beat):** Land an in-frame physical action (setting an object down, stepping in, raising an eyebrow) on the beat instead of cutting on every drum hit.
   - **Audio Transitions:** Bridge a sound effect across two clips to glue adjacent shots.
6. **Break Predictability:** Use **contrast** (loud/quiet, fast/slow, bright/dark) and **1–2 story-motivated surprises** (e.g., freeze-frame + text in first ~3s, or abrupt cut to silence in an empty room).

---

## 3. YouTube Retention Editing

Match edit style to promised viewer experience and guide attention without "visual mush":

### 3.1 Audience Alignment Matrix & Visual Variety
| Style | Viewer Expectation | Cut Cadence & Pauses | Visual / Animation Density | Common Failure Mode |
| :--- | :--- | :--- | :--- | :--- |
| **Authenticity / Hangout** | Spending time with a real person | ~60–90s+ between cuts; keep natural pauses | Minimal; cut only truly dead moments | Over-editing destroys trust |
| **Balanced Educational / Story** | Clear explanation + engaging flow | Moderate; tighten fluff, keep comprehension beats | Heavy B-roll, targeted motion graphics, selective captions | "Visual mush" or long unguided talking head |
| **High-Energy Entertainment** | Constant stimulation & momentum | Rapid cuts; trim nearly all pauses | High B-roll/graphic turnover, punch-ins, SFX transitions | Dead air or unmotivated slow stretches |

- **Medium Selection:** **A-Roll** (short persuasive bursts), **B-Roll** (real live-action footage over synthetic visuals), **Motion Graphics** (authored in **HeyGen HyperFrames** to compress complex/dry logic, titles, lower thirds, callouts, charts, and animated captions).
- **Avoid Visual Mush:** Never cut rapidly just to lower shot duration; hold a shot up to **10 seconds** if it stays interesting.
- **Motion Without Cutting & Captions:** Add slow **scale / position / 3D perspective** moves on stills, subtle A-roll **punch-ins** on key lines, and selective HyperFrames captions kept to **<= 3 words** at a time.

### 3.2 Six Visual Focus-Guiding Techniques & Continuity
Never drop an unguided screenshot on screen—apply at least one:
1. **Highlight Animation** (pop/move key text or UI region).
2. **Surround Darken / Blur** (mask focal zone, dim/blur surroundings).
3. **Emotional Hue Shift** (**red** for negative/warning; **yellow or green** for positive/success).
4. **Callout Shapes** (animated circles, arrows, underlines).
5. **Subject Glow** (outer glow separating focal element).
6. **Aesthetic Polish** (color grade, subtle vignette, subtle particles).

- **Continuity Rules:** No magical silent pop-ins (every graphic animates in OR lands on a **shutter/pop SFX**); check **Eye-Trace** on the **last frame** of Clip A and **first frame** of Clip B so eyes don't jump needlessly; break continuity sparingly for intentional pattern interrupts.
- **Audio Stimulation:** Pair movement with **whooshes**, callouts with **highlight sounds**; reserve **Risers** *strictly* for genuine payoffs (no crying wolf), **Hits** for tension release, **Drones** for intrigue. Use **Segment-Mapped Music** (mood per topic, **abrupt music pause** to spotlight lines, **slow fade-out** at chapter ends, and **beat/stem sync** on problem->solution pivots).

---

## 4. Premiere Pro Speed Editing, Presets & Proxies

Eliminate repetitive steps while preserving quality (shortcuts list **Windows / macOS**):

- **Folder-to-Bin Sync & Reusables:** Link local folders to bins (e.g., Cockpit Sync) so saved assets auto-import. Keep one **`Reusables.prproj`** per client/channel (color-coded Backgrounds, Recurring B-Roll, Logos/Watermarks, SFX) alongside parametrized **HeyGen HyperFrames** graphic packs (`data-composition-variables` + `--batch` renders) for repeatable titles, lower thirds, and captions.
- **Timeline Progress Marker:** Stretch a blue spanning duration marker over finished sections ("done—move forward") to stop rewatching completed cuts until final QA.
- **Searchable / Automated Actions:** Use Quick Search (e.g., Cockpit Quick Search), Custom Commands (`Remove All Effects`, `Perfect Pitch` pitch correction on sped-up clips), automated multicam first passes, **Epidemic Sound** extension (AI vibe search), **HeyGen HyperFrames** (`/hyperframes-registry` + `--batch` renders instead of manual MOGRT building), and **Keyrails** (locks velocity graph handles horizontally so Rotation/motion easing never wobbles).

### 4.1 Core Shortcuts & Ergonomics
| Action | Windows | macOS | Notes |
| :--- | :--- | :--- | :--- |
| Ripple Trim Previous Edit to Playhead | `Q` | `Q` | Cuts left to edit and closes gap |
| Ripple Trim Next Edit to Playhead | `W` | `W` | Cuts right to edit and closes gap |
| Add Edit (cut selected tracks) | `Ctrl+K` | `Cmd+K` | Replaces manual Razor clicking |
| Ripple Delete / Close Empty Gap | `Alt+Delete` / `Delete` | `Option+Delete` / `Delete` | One-step delete + gap close |
| Track Select Forward | `A` | `A` | Shifts all downstream clips |
| Effect Controls / Project Panel | `Shift+5` / `Shift+1` | `Shift+5` / `Shift+1` | Instant panel jumps |
| AI Content Search in Project | `Shift+Ctrl+F` | `Shift+Cmd+F` | Search clips visually (e.g., `"face"`) |
- **Custom Remaps & Mouse Split:** Remap `1` / `2` to **Ease In / Ease Out**, `Shift+N` to **Nest**; map mouse side buttons to **Play Forward** (double-tap 2×) and **Play Backward** with `Spacebar` to pause.

### 4.2 Anchor-Aware Presets & Lag/Proxy Fixes
- **Save Preset:** Select one or multiple effects in `Effect Controls` -> right-click -> **Save Preset**; set Type to **Anchor to In Point** (or Out Point) so keyframe timing survives varying clip lengths, and save intensity variations (`Zoom Out`, `Zoom Out Aggressive`).
- **Fix Lag Immediately:**
  1. Set Program Monitor **Playback Resolution** to **`1/8`**.
  2. If still lagging: select heavy 4K/A-roll clips -> **Proxy -> Create Proxies** -> **Quarter frame size** (e.g., `960×540` for 4K).
  3. Enable **Toggle Proxies** on the Program Monitor toolbar (`+` Button Editor if hidden). Exports automatically use full-resolution originals.

---

## 5. Premiere Pro MCP Workflow: 9:16 Reels & Pexels B-Roll

Repeatable MCP pipeline turning raw vertical clips into dedicated `1080×1920` sequences with real downloaded Pexels B-roll on `Video 2`:

1. **Stage 1 — Pre-Flight & Inspection:**
   - Call `verify_premiere_connection` (`launchIfNeeded: false`) first. If it returns `retry: false` and `userActionRequired: true`, display `nextStep` verbatim and **stop** until the user reopens **Window > Extensions > MCP Bridge**.
   - List disk files; call `list_sequences`, `invoke_tool -> list_project_items` (`includeBins: true`), and `list_sequence_tracks` on the template sequence. Note resolution, `timebase`, track layout, already-imported clips (prevent duplicates), and unrelated sequences to leave untouched.
2. **Stage 2 — Dedicated Sequence Setup (1 Clip per Sequence):**
   - Clarify ambiguous organization; import only missing clips via `import_media` (never `import_folder` if any clip is already imported); verify `projectItemId`s with `list_project_items`.
   - Rename template via `rename_project_item` if needed; create remaining sequences via `duplicate_sequence` (`clearContents: true`). Run `list_sequences` + `list_project_items` and fix any `Copy` suffix (`renamedAtProjectItem: false`) with `rename_project_item`.
   - Place each clip via `add_to_timeline` (`trackIndex: 0`, `time: 0`, `insertMode: "overwrite"`, `linkAudio: true`) and open tabs with `set_active_sequence`.
3. **Stage 3 — Plan & Test-First Approval:**
   - Propose queries, clip counts, and cutaway timestamps first. **DOWNLOAD ONLY:** real Pexels `.mp4` stock videos—never generate synthetic images/videos. Run the full pipeline on **1 sequence first** for user sign-off before batching.
4. **Stage 4 — Pexels Download via `browser` Subagent (`Model: "flash"`):**
   - Navigate `https://www.pexels.com/videos/`, filter **Vertical (Portrait / 9:16)**, prefer **Full HD (`1080×1920`)**, duration **`>= 5s`**. Instruct subagent to **stop and report `BLOCKED`** on Cloudflare Turnstile, CAPTCHA, or login walls.
   - Batch **~6 clips/turn**; leave subagent idle between batches (never kill via `manage_subagents`) and reuse its `conversationId` via `send_message`.
   - Verify origins (`https://www.pexels.com`) and `blocked_origins: none` against `BROWSER_HOST_FACTS`. **Record pixel dimensions from Pexels filenames** (e.g., `_1080_1920_`, `_1080_2048_`, `_2160_3840_`, `_720_1280_`) *before* renaming; copy to `<ProjectRoot>\B-rolls\<Sequence Name>\<01_descriptive_name>.mp4` and verify size `> 100 KB`.
5. **Stage 5 — Bin Import, `Video 2` Layering & Cover Scaling:**
   - Ensure `"B-rolls"` bin exists (`create_bin`), import via `import_media` (`binName: "B-rolls"`).
   - Place ~4s cutaways (`sourceInPoint: 0`, `sourceOutPoint: 4`) in the middle of each reel (protect hook/outro) with `trackIndex: 1` (`Video 2`), `insertMode: "overwrite"`, and **`linkAudio: false`** (never overwrite `Audio 1`).
   - Compute cover scale from recorded `(clipW, clipH)` and sequence `(seqW, seqH)`:
     $$\text{coverScale} = \lceil \max(\text{seqW} / \text{clipW},\ \text{seqH} / \text{clipH}) \times 100 \rceil$$
     If `coverScale != 100` (e.g., `1080×1902` -> `101%`, `2160×3840` -> `50%`, `720×1280` -> `150%`), call `set_clip_properties` with `{ "scale": coverScale, "position": { "x": seqW / 2, "y": seqH / 2 } }`.
6. **Stage 6 — Verification & Handoff:**
   - Verify via `list_sequence_tracks` (`Video 1` & `Audio 1` untouched `clipCount: 1`, `Audio 2–4` empty `0`, `Video 2` expected clips) and `get_clip_properties`. **Do not auto-save `.prproj`**; report clickable local file paths and verified Pexels URLs.

---

## 6. HeyGen HyperFrames Graphics Pipeline (Default Graphics Engine)

Use **HeyGen HyperFrames** (via `premiere-pro-hyperframes-graphics`, `/hyperframes`, `/hyperframes-cli`, `/hyperframes-registry`) to author and render all titles, lower thirds, kinetic typography, behind-subject frames/words, animated captions, callouts, charts, and editorial backdrops:

1. **Lock Premiere Specs & Speech Timing:** Inspect `list_sequences` / `list_sequence_tracks` for exact canvas (`1080×1920` or `1920×1080`), frame rate (`timebase` -> `--fps`), and cue timestamps. Reuse the Step `02` **WhisperX** word-aligned JSON (or run `whisperx <media> --model small --device cpu --compute_type int8 --output_format json --output_dir assets`) when syncing captions or word-by-word reveals.
2. **Scaffold & Search Registry First:** Run CLI commands through the plugin launcher (`node "C:\Users\Admin\.gemini\config\plugins\hyperframes\skills\hyperframes\scripts\plugin-cli.mjs" <command>`) from `<ProjectRoot>\HyperFrames\<pack>`. Check `doctor --json`, `init <dir> --skip-skills --skill=hyperframes`, and query `catalog --query "..." --json` / `add <name> --json` before hand-coding named visuals.
3. **Alpha-Safe & Multi-Layer Stems:** Keep `html`, `body`, and `#root` transparent on all overlay/caption/behind-subject compositions. For rotoscoped or keyed sandwiches, author synced sub-compositions per track (`v1_backdrops.html`, `v2_behind_subject.html`, `v4_captions.html`, `v5_hero_callouts.html`) in one project, keep text inside 80% title-safe (`y <= 1248` on 9:16), and declare `data-composition-variables` for batch variations.
4. **Validate & Inspect:** Run `lint`, `check --json`, and `snapshot` (`--at`/`--range`/`--composition`) before encoding. Offer `preview --background` when live user review is needed.
5. **Render Premiere-Ready Outputs:** Render transparent layers with `--format mov --fps <seqFps> --quality delivery -o renders/<name>_v1.mov` (`--format png-sequence` RGBA fallback) and opaque full-frame backdrops/slates with `--format mp4 --fps <seqFps> --quality delivery` (or `--batch rows.json`).
6. **Audio-Safe MCP Ingest & Versioning:** Create `"Graphics"` bin (`create_bin`), import via `import_media` (`binName: "Graphics"`), and place via `add_to_timeline` with **`linkAudio: false`**. Bump version suffixes (`_v2.mov`, `_v3.mov`) on re-renders because Premiere locks open media files on disk.

---

## 7. Local GPU AI Rotoscoping & Behind-Subject Compositing

Extract talking-head subjects from real rooms without a green screen (`~4.6–5.8 fps` on DirectML RX 580), then composite **HeyGen HyperFrames** graphics stems around the cutout:

1. **Lock Cuts First:** Finalize `V1` edits first; read exact `inPoint` and `duration` per kept clip and rotoscope **only kept segments** (`+ 0.5s` pre-roll).
2. **Local RVM Setup:** Node.js `v20+`, `npm init -y && npm install onnxruntime-node`, official **`rvm_mobilenetv3_fp32.onnx`** (`~14.98 MB`; inputs `src [1,3,H,W]`, `r1i..r4i [1,1,1,1]`, `downsample_ratio [1]`; outputs `fgr`, `pha`, `r1o..r4o`). Use `executionProviders: ['dml']` with `['cpu']` (`intraOpNumThreads: 12`) fallback.
3. **Zero-Flicker Matte Recipe:**
   - **12-Frame (`0.5s`) Warmup:** Start decoding at `Math.max(0, inPt - 0.5)` and run first `12` frames through `session.run()` *only* to warm recurrent tensors `r1o..r4o -> r1i..r4i` (discard output).
   - **`downsample_ratio: 0.5`:** (`540×960` for `1080×1920`) for crisp hair/hands.
   - **Alpha Curve & Hybrid RGB:** Clamp `alpha < 14 -> 0`; boost `alpha >= 95` via `Math.min(255, Math.round(95 + (alpha - 95) * 1.9))`. Write original decoded RGB where `alpha === 255`, and de-spilled RVM `fgr` RGB on edge pixels (`1..254`).
4. **Decode & Encode ProRes 4444 Alpha (Run 1s / 24f `--test` over `#800000` first):**
   ```text
   ffmpeg -v error -ss <inPt - 0.5> -i input.mp4 -t <dur + 0.5> -vf fps=24 -f rawvideo -pix_fmt rgb24 -
   ffmpeg -y -v error -f rawvideo -pix_fmt rgba -s 1080x1920 -r 24 -i - ^
     -c:v prores_ks -profile:v 4444 -pix_fmt yuva444p10le -vendor apl0 seg_01_roto.mov
   ```
5. **6-Track Behind-Subject Sequence (Keep `A1` Dialogue Untouched via `linkAudio: false`):**
   | Track | Role | Key Contents & Settings |
   | :--- | :--- | :--- |
   | **`V1`** | **Alternating Backdrops** | **HyperFrames `v1_backdrops` (`--format mp4`):** Studio vignette `#F6F3ED` Off-White & `#800000` Deep Maroon scenes |
   | **`V2`** | **Behind-Subject Graphics** | **HyperFrames `v2_behind_subject` (`--format mov` alpha):** `5px` 4-sided frames with horizontal text-band knockouts + oversized split-layer `Coolvetica` words |
   | **`V3`** | **Rotoscoped Subject** | `seg_XX_roto.mov` synced to `A1`, `Lumetri Vignette: 0` (vignette belongs on `V1`!), monochrome `Noise (12%)`, **`Long Shadow`** (`Angle: 135°`, `Length: 24–30`, `Alpha Falloff: 65`, `Shadow Opacity: 35–42`), `0.6s` end fade |
   | **`V4`** | **Foreground Subtitles** | **HyperFrames `v4_captions` (`--format mov` alpha):** Animated `Coolvetica` boxes, `clip-path` reveals, and transcript-synced captions |
   | **`V5`** | **Hero Script Callouts** | **HyperFrames `v5_hero_callouts` (`--format mov` alpha):** `Kunstler Script` accent words + Premiere `Drop Shadow` or `Color Dodge` |
   | **`V6`** | **Cohesive Texture** | `Dust & Grain` overlay (`Opacity: 18%–24%`, Blend Mode `Screen` = ExtendScript ID `22`; `Normal` = `18`) |
   - **File-Lock Gotcha:** Premiere locks open PNGs/MOVs/MP4s on disk—never overwrite imported files in place while open; import versioned filenames (`_v2.mov`) or adjust transforms inside Premiere.

---

## 8. Kinetic Podcast Reels (Editorial 9:16 Style)

High-depth green-screen/rotoscoped podcast reel styling combining **HeyGen HyperFrames** layer stems with Premiere Pro keying and polish:

1. **Two-Tone Palette & Typography:** Alternate **Deep Maroon (`#800000`)** and **Pure White (`#FFFFFF` / `#F6F3ED`)** backdrops (plus occasional tinted B-roll on `V1`). Pair **CoolVetica Regular** body text with **Kunstler Script** hero words (`assets/fonts/` + `@font-face`), inverting box fills, text, and `5px` frame lines cleanly via HyperFrames `data-composition-variables`.
2. **Subject Keying (`V3`):** For green-screen footage, apply `Ultra Key` + subtle `Matte Cleanup` edge softening on `V3` (or place RVM `seg_XX_roto.mov`), sandwitched between `V2` behind-subject and `V4`/`V5` foreground HyperFrames `.mov` stems.
3. **HyperFrames Kinetic Stems (`V1`, `V2`, `V4`, `V5`):** Author all graphics in one synced HyperFrames project (`-c compositions/<layer>.html` -> `--format mov` alpha for `V2`/`V4`/`V5`, `--format mp4` for `V1`):
   - `5px` 4-sided behind-subject frames with CSS/mask text-band knockouts (`V2`).
   - `clip-path` left-to-right box reveals, anchor-edge scale boxes, and smooth top-to-bottom sentence slides (`V2`/`V4`).
   - Split-layer oversized emphasis words rendered in `V2` (behind subject) and `V4` (in front).
   - Transcript-synced word-by-word captions using **WhisperX** forced-aligned word JSON (`whisperx --device cpu --compute_type int8 --output_format json`, `V4`, `y <= 1248`).
   - Oversized `Kunstler Script` hero words (`V5`, optional Premiere **`Color Dodge`** blend mode over dark maroon).
4. **3-Layer Polish & Music Carving in Premiere:** Copy-paste **`Noise (~15%)`** and palette-matched **`Long Shadow`** (`FI: Long Shadow FX`, deep dark maroon—never pure black, `Alpha Fall-off: 100%`) across every `V3` subject clip; span top-track grunge (`Texturelabs_Grunge_351M.jpg`, **`Vivid Light`**, low opacity). Carve music with **`Simple Parametric EQ`** (`Q = 4`, `Boost = -10 dB`) + clip level **`-10 dB`**.

---

## 9. Multi-Camera Podcast & Interview Editing

1. **Create Multi-Camera Source Sequence:** Name clips (`Cam A`, `Cam B`, `Podcast Audio`), select all -> right-click **`> Create Multi-Camera Source Sequence`** (`Sequence Preset: Automatic`, `Offset Audio: 0`, check `Move source clips to Processed Clips bin`, `Camera Names: Use Clip Names`):
   | Scenario | Sync Point | Audio Setting | Why |
   | :--- | :--- | :--- | :--- |
   | **2+ cameras + external XLR (studio)** | `Audio` (waveform) | **`All Cameras`** | Keeps isolated mic tracks per speaker |
   | **Riverside / SquadCast downloads** | `In Points` (`I` at frame 0) | **`All Cameras`** | Identical start times sync instantly |
   | **Single master room mic** | `Audio` | `Camera 1` | Avoids duplicate audio tracks |
   | **30-min camera record split** | Prep timeline `Synchronize` -> `Nest` | `All Cameras` | Turns split files into one continuous angle |
2. **Live Switching & Rolling Edits:** Right-click source **`> New Sequence From Clip`**, enable **`Toggle Multi-Camera View`** (`+` Button Editor if missing; verify `Right-click > Multi-Camera > Enable`), press **`Space`** and tap **`1` / `2` / `3`**. Hold **`Ctrl`** (Win) / **`Cmd`** (Mac) and drag cut boundaries for temporary **Rolling Edits** without losing sync.
3. **Grade & Clean Inside Source (`Open in Timeline`):** Right-click Multi-Camera Source in Project panel **`> Open in Timeline`**. Toggle top eye icons off to grade `V1`/`V2`/`V3` with `Lumetri Color` *once* per camera rather than across 100 cuts. Mute coughs/cross-talk on `All Cameras` audio using **`Shift + E`** (Enable/Disable) so sync never shifts.
4. **Split-Screen Two-Shot Angle (`Split Cam`):** Duplicate a nested camera sequence, stack `V2` above `V1`, crop/position 50% left / 50% right, add optional white `Color Matte` on `V3` (`Uniform Scale` off, `Scale Width: 1`), and include in `Create Multi-Camera Source Sequence` via `In Points`.
5. **Rough Cut, Flatten & 9:16 Auto Reframe:** Use **`Window > Text > Transcript`** inside Premiere (or local **WhisperX** with `--diarize --hf_token <TOKEN>` for speaker-labeled word-level transcripts outside Premiere) to ripple-delete filler words and `> 0.5s` pauses first; add **`Constant Power`** (`Ctrl/Cmd + Shift + D`, `2–4` frames) across tight dialogue cuts; **`Multi-Camera > Flatten`** on a duplicate sequence before VFX/rotoscoping; **`Sequence > Auto Reframe Sequence`** (9:16 Vertical, `Default`/`Slower Motion`) and refine keyframes or use `Split Cam` for wide two-shots.

---

## 10. Lumetri Color Grading & Scopes

1. **Color Management & Log Setup:** Enable **`File > Project Settings > Color > Color Manage Autodetected Log and Raw Media`**. For stripped/stock Log clips lacking metadata, right-click in Project panel **`> Modify > Color > Override Media Color Space`** (e.g., `Sony S-Log3`).
2. **Core Lumetri Scopes Targets (Rec.709 Web):**
   | Scope | Target / Safe Range | Watch For |
   | :--- | :--- | :--- |
   | **Waveform (Luma)** | Blacks near `0` IRE; Highlights `< 100` IRE | Flat-line clipping at `0` or `100` |
   | **Parade (RGB)** | R, G, B equal height on neutral grays/whites | One elevated trace = color cast |
   | **Vectorscope YUV** | Skin clustered on 10:30 **Skin-Tone Line**; saturation inside inner 75% hex | Drift toward green/magenta; peaks hitting outer corners |
3. **Primary Clip-by-Clip Balance (Before Creative Looks):**
   - Click `Basic Correction > Auto` (dial `Intensity` if heavy), use `WB Selector` on a *clean neutral mid-gray* (never blown-out highlights/colored walls), balance exposure on Waveform, and draw a temporary Opacity mask on forehead/cheek to verify skin on `Vectorscope YUV`.
   - *Quick Talking-Head Baseline:* `Exposure +0.05..+0.15`, `Contrast +10..+18`, `Highlights -5..-12`, `Shadows -5..-10`, `Vibrance +6..+12`, optional `Vignette -1.2..-1.8` (`Feather 60–75`).
4. **Multi-Cam Shot Matching:** Open **`Color Wheels & Match > Comparison View`**, scrub Reference to hero clip, select target clip, click **`Apply Match`**, and pull Midtones wheel slightly back toward white if over-warmed.
5. **Global Creative Look (`Adjustment Layer`):**
   - Place `Adjustment Layer` on top track spanning all picture clips.
   - `Creative`: Prefer **`Vibrance`** over `Saturation`; keep **`Faded Film: 0`**; subtle cool teal `Shadow Tint` / warm amber `Highlight Tint`.
   - `Curves`: Gentle `RGB Curves` S-curve; `Hue vs Sat` to tame hot wardrobe reds or lift blues; `Hue vs Hue` to clean greenish practicals.
   - **Creative LUTs Last:** Apply on Adjustment Layer *above* primary balance at **`25%–60%` Intensity** so blacks/skin stay clean.
6. **Subtle Grain, Presets & Transitions:** Add `Noise` at **`5%`** (monochrome, verify at **`200%–400%` zoom**; avoid `10%+`). `Ctrl/Cmd`-select `Lumetri Color` + `Noise` in `Effect Controls` **`> Save Preset`**. In Premiere v26+, try **`Video Transitions > Lights and Blurs > Glow`** with the scene color eyedropper. *(Avoid heavy bends in 8-bit Rec.709—use Wide Gamut Tone Mapping to prevent gradient banding.)*

---

## 11. Cinematic Sound Design

NLE-agnostic sound design principles for story immersion and headroom:

1. **Audio Hierarchy & Track Roles:** Layer outward from story: **Vocals/Dialogue** (highest priority) -> **Music/Stems** (pick tracks with stems so you can mute distracting instruments) -> **Ambience 1–4** (wind, room tone, water, birds—felt, not distracting) -> **Diegetic SFX / Foley** (footsteps, doors, custom synced Foley) -> **Creative SFX** (**Whooshes** for motion/cuts, **Risers** for anticipation, **Impacts** for dramatic beats).
2. **Silence & Non-Literal Design:** Dropping to strategic silence makes returning audio hit harder (1–2 intentional layers beat a crowded stack). Design for *emotion* over literal physics (e.g., punchier engine sound or off-screen mood rain).
3. **Space & Transition Flow:** Use **Stereo Panning** matching screen movement, **J-Cuts** (incoming ambience/audio leads visual cut with diagonal fade-in), and **L-Cuts** (outgoing audio trails past visual cut and fades out).
4. **Three Core Processors:**
   - **Reverb:** Match room size, soften dry/abrupt SFX, push close recordings back into space.
   - **EQ:** Enhance dialogue clarity and **carve overlapping vocal midrange out of music** instead of merely turning music down.
   - **Filters:** **High-Pass (HPF)** cuts lows (thin phone/radio/megaphone speakers, cleans rumble); **Low-Pass (LPF)** cuts highs (muffled, behind-door, distant bass, underwater).
5. **Headroom & Multi-Speaker QA:** Keep stacked mixes out of red (`< 0 dB`); trim **master bus** if ratios are balanced but peaks run hot. Audition exports across **headphones**, **desktop/studio monitors**, and **phone/laptop speakers** before publishing.

---

## 12. Premiere Pro Audio Mixing & Dialogue Mastering

Broadcast-grade dialogue mixing and loudness mastering inside Premiere Pro:

1. **Track Separation & Essential Sound Auto-Match:**
   - Keep **`A1`/`A2`** for separate speakers, **`A3`/`A4`** for SFX/room tone, **`A5`** for music.
   - Tag dialogue clips as **`Dialogue`** in `Window > Essential Sound`, expand `Loudness`, click **`Auto-Match`** -> normalizes clips to **`-23 LUFS`** (`~-12 dB`).
   - Keep repair light: `Reduce Noise` at **`0–10`** (`0` if clean); `Clarity > Dynamics` around **`4`** (if pushed higher, trim `Clip Volume` safely below `-3 dB`).
2. **Audio Track Mixer Dialogue FX Chain (`A1`/`A2` or `Submix Dialogue`):**
   | Slot | Effect | Starting Settings | Purpose |
   | :--- | :--- | :--- | :--- |
   | **1** | `DeNoise` *(if needed)* | `10%–25%` (or Essential Sound `0–3`) | Light room/AC cleanup without hollow artifacts |
   | **2** | `Parametric Equalizer` | Preset **`Vocal Enhancer`**: HPF `80–100 Hz`, `-3 dB @ ~300 Hz`, boost `2.5–4.5 kHz` (tame `5–8 kHz` if harsh) | Cut rumble/mud, add intelligibility (`Alt`-drag to `A2`) |
   | **3** | `Multiband Compressor` *(opt.)* | Preset `Broadcast` / `Voice Leveler` | Smooth uneven dynamics |
   | **4** | `Hard Limiter` *(opt. safety)* | `Maximum Amplitude: -3.0 dB` | Catch track spikes pre-Master |
3. **Music Conforming, Auto-Ducking & Submixes:**
   - Use **`Remix Tool` (`R`)** to retime music cleanly on musical beats.
   - Tag music as **`Music`** in Essential Sound -> enable **`Auto-Ducking`** (**Duck Against: `Dialogue`**, e.g., `-15 dB`).
   - Route track Outputs to **`Submix Dialogue`**, **`Submix SFX`**, and **`Submix Music`** for single-fader stem control.
4. **Master `Mix` Track Chain & Loudness Calibration:**
   - Slot 1: **`Amplitude and Compression > Hard Limiter`** (`Maximum Amplitude: -1.0 dB`, or `-2.0 dB` extra headroom; start `Input Boost: 0 dB`).
   - Slot 2: **`Special > Loudness Meter`** (select target preset; always click **`Reset`** before each ~15s representative speech pass, then raise `Input Boost` in steps e.g. `0 -> +4 -> +5 dB` until target locks):
   | Platform / Format | Integrated Target | True Peak Ceiling | Notes |
   | :--- | :--- | :--- | :--- |
   | **YouTube / Shorts / Reels / TikTok** | **`-14 LUFS`** (`-14.5 to -13.5`) | **`-1.0 dBTP`** (`-2.0 dB` safe) | Aim `~-14.6 LUFS` for punch without platform attenuation |
   | **Spotify / Podcasts** | **`-16 to -14 LUFS`** | **`-1.0 dBTP`** | Check Podcast preset in `Loudness Meter` |
   | **Essential Sound Auto-Match** | **`-23 LUFS`** (`~-12 dB` peaks) | `< -6 dB` pre-master | Run *before* Master `Hard Limiter` |
   - *Clean Audio-Only Checklist:* Leave `A2`/`A3` empty (`0` clips), normalize dialogue (`Auto-Match` / `+5 dB` gain), light `DeNoise` (`<= 20%`), `Parametric Equalizer`, `Constant Power` (`Ctrl/Cmd + Shift + D`, 2–4f) on tight cuts, Master limit `-1.0 to -2.0 dB` at `-14 LUFS`.

---

## 13. Master Pre-Publish & QA Checklist

- [ ] **Intake & `proof gate` (`01–02`):** Source footage copied (`01_Footage\`), never touched; single **WhisperX** word-aligned transcript generated; rough cut rebuilt as **real, trimmable clips** (never flat) with every cut measured.
- [ ] **Script & Hook:** Opening line + "Last Dab" locked; topic clear in 0–2s + frame-1 visual; 6th-grade active clarity; `you/your` + `A vs. B` contrast; zero `"and then"` transitions; jagged-edge sentence rhythm.
- [ ] **Story & Retention:** Rough cut verified end-to-end before polish; pacing waves alternate tension/breathing room; no visual mush; captions <= 3 words; screenshots use >= 1 focus-guiding method; eye-trace & SFX-motivated entries verified.
- [ ] **Audio Polish & Opt-In Music (`03`, `06`):** Dialogue polished to **`-17 LUFS -> -6 dBFS`** (`-14 LUFS` / `-1.0 dBTP` master at export if platform-locked); SFX generated from placed graphics; opt-in music bed laid **`flat -20 dB`** (or ducked/carved); verified on headphones, monitors, and phone/laptop speakers.
- [ ] **Grade & Compositing (`04`):** Camera long-form/explainer graded (TikTok/raw & screen rec skipped); Log/RAW color-managed; Waveform `0–100`, RGB Parade aligned, skin on Vectorscope 10:30 line; `V1`/`A1` intact (`linkAudio: false` on overlays); `Long Shadow` + subtle grain (`5%` grade / `12%–15%` cutout) consistent across scenes.
- [ ] **HyperFrames Graphics (`05` `plan -> build -> QA gate -> converge`):** Storyboarded beats (`5a`), `check --json` clean, `snapshot` visually verified, transparent `#root` (`--format mov`), `--fps` matched to sequence, `1 review round` max (`_v2.mov`), placed with `linkAudio: false`.
- [ ] **Review, Export & `Final` (`07–08`):** Human review focused on **taste only** (`.prproj` left unsaved for user); exported with locked platform specs; **`Final` copy saved in `Downloads`** (and `Clipper` 9:16 spin-offs queued at `01` if applicable).
