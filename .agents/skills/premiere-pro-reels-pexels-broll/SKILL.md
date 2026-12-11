---
name: premiere-pro-reels-pexels-broll
description: >-
  End-to-end Adobe Premiere Pro MCP workflow for turning a folder of raw talking-head
  clips into dedicated 9:16 vertical sequences and layering real vertical stock B-roll
  downloaded from Pexels. Use when organizing raw vertical clips into individual sequences,
  sourcing and downloading real Pexels stock videos via the browser subagent (never
  generating), importing B-roll into a B-rolls bin, and placing audio-safe Video 2
  cutaways with cover-fit scaling and timeline verification.
---

# Premiere Pro Reels Setup & Pexels B-Roll Workflow

Repeatable pipeline for taking a local folder of raw clips, creating dedicated `1080×1920` sequences in Premiere Pro, downloading real vertical stock B-roll from Pexels via the `browser` subagent, and layering audio-safe cutaways on `Video 2`.

---

## Stage 1 — Premiere Pro MCP Pre-Flight & Inspection

1. **Verify connection first**: Call `verify_premiere_connection` (`launchIfNeeded: false`) before any editing tool.
   - If it returns `retry: false` with `userActionRequired: true` (e.g., MCP Bridge not running), show the `nextStep` message verbatim to the user and **stop**—do not call or retry editing tools until the user reopens **Window > Extensions > MCP Bridge**.
2. **Inspect project state and disk folder**:
   - List all files in the target raw clips folder.
   - Call `list_sequences`, `invoke_tool` → `list_project_items` (`includeBins: true`), and `list_sequence_tracks` on the active/template sequence.
   - Identify any raw clip(s) already imported or already placed on a template sequence (e.g., `Sequence 01`) so you never create duplicate imports.
   - Note the target sequence resolution, frame rate (`timebase`), and track layout, plus any unrelated sequences that must remain untouched.

---

## Stage 2 — Dedicated Sequence Setup (1 Clip per Sequence)

1. **Clarify organization if ambiguous**: Confirm whether the user wants one sequence per clip or all clips combined onto one sequence, and whether to rename an existing template sequence (e.g., `Sequence 01`).
2. **Import only missing raw clips**:
   - Call `invoke_tool` → `import_media` per missing file (do **not** use `import_folder` if any clip from that folder is already in the project).
   - Call `list_project_items` to confirm every raw clip's `projectItemId`.
3. **Create clean sequences matching the template specs**:
   - Rename the existing template sequence project item via `invoke_tool` → `rename_project_item` if needed.
   - For each remaining clip, call `invoke_tool` → `duplicate_sequence` with `clearContents: true` from the verified template sequence ID (this reliably inherits exact resolution, frame rate/`timebase`, and track layout).
   - Run `list_sequences` and `list_project_items`; if any duplicated sequence shows a `Copy` suffix in the Project panel (`renamedAtProjectItem: false`), fix it immediately with `rename_project_item`.
4. **Place each raw clip at `0s` and open tabs**:
   - Call `invoke_tool` → `add_to_timeline` with `trackIndex: 0` (`Video 1`), `time: 0`, `insertMode: "overwrite"`, and `linkAudio: true`.
   - Call `invoke_tool` → `set_active_sequence` for each new sequence so all reel sequences are open as tabs in the Timeline panel.

---

## Stage 3 — B-Roll Plan & Test-First Approval

1. **Propose the B-roll plan before downloading**:
   - Present the search queries, clip count per sequence, and cutaway timestamps/duration before touching the project.
   - Enforce **DOWNLOAD ONLY** for live-action B-roll: strictly real stock `.mp4` videos downloaded from Pexels—never generate synthetic video B-roll. Route all motion graphics, titles, lower thirds, callouts, charts, and animated captions to **HeyGen HyperFrames** ([Premiere Pro HyperFrames Graphics](../premiere-pro-hyperframes-graphics/SKILL.md)).
2. **Test on 1 sequence first**:
   - When handling multiple sequences, run the full download → import → `Video 2` placement → verification flow on **1 sequence first** and get user confirmation on pacing/look before batching the remaining sequences.

---

## Stage 4 — Downloading Vertical B-Rolls from Pexels via `browser` Subagent

1. **Invoke the `browser` subagent** (`Model: "flash"`):
   - Direct it to `https://www.pexels.com/videos/` and filter every query by **Vertical (Portrait / 9:16)** orientation.
   - Require **Full HD (`1080×1920`)** preferred when available in the download dropdown, and duration `>= 5s`.
   - Instruct it to **stop immediately and report `BLOCKED`** if Pexels presents a Cloudflare Turnstile, CAPTCHA, anti-bot check, or login wall so the user can complete it directly in the browser pane.
   - Require each item's exact local download path, Pexels video page URL, and brief visual description upon completion.
2. **Batch large downloads (~6 clips per turn)**:
   - Leave the `browser` subagent idle between batches (do **not** kill it with `manage_subagents`), and reuse the same `conversationId` via `send_message` for subsequent batches.
3. **Verify & organize locally**:
   - Verify the subagent's visited origins (`https://www.pexels.com`) and `blocked_origins: none` against the host's `BROWSER_HOST_FACTS` message.
   - **Record source pixel dimensions from Pexels' download filename** (e.g., `_1080_1920_`, `_1080_2048_`, `_1080_1902_`, `_2160_3840_`, `_720_1280_`) *before* renaming, since Windows `Shell.Application` may leave width/height empty on some `.mp4` files and `ffprobe` may not be installed.
   - Copy each downloaded `.mp4` into `<ProjectRoot>\B-rolls\<Sequence Name>\<01_descriptive_name>.mp4` and verify file size `> 100 KB`.

---

## Stage 5 — Bin Import, `Video 2` Layering & Cover Scaling

1. **Create and populate the `B-rolls` bin**:
   - Check `list_project_items` (`includeBins: true`). If no `B-rolls` bin exists, call `invoke_tool` → `create_bin` (`{ "name": "B-rolls" }`).
   - Import each B-roll clip via `invoke_tool` → `import_media` with `binName: "B-rolls"`, recording each returned `projectItemId`.
2. **Place audio-safe cutaways on `Video 2`**:
   - Space ~4s cutaways (`sourceInPoint: 0`, `sourceOutPoint: 4`) through the middle of each reel so the opening hook and closing lines stay on the speaker.
   - Call `invoke_tool` → `add_to_timeline` with:
     - `trackIndex: 1` (`Video 2`)
     - `insertMode: "overwrite"`
     - **`linkAudio: false`** (prevents embedded B-roll audio from overwriting `Audio 1` dialogue)
3. **Cover-fit non-exact frames to the sequence**:
   - Using the recorded source dimensions `(clipW, clipH)` and sequence dimensions `(seqW, seqH)`, compute:
     $$\text{coverScale} = \lceil \max(\text{seqW} / \text{clipW},\ \text{seqH} / \text{clipH}) \times 100 \rceil$$
   - Whenever `coverScale != 100` (for example, `1080×1902` in a `1080×1920` sequence → `101%`; `2160×3840` → `50%`; `720×1280` → `150%`), call `invoke_tool` → `set_clip_properties` on the timeline `clipId` with `{ "scale": coverScale, "position": { "x": seqW / 2, "y": seqH / 2 } }` so there are no edge gaps or black bars.
4. **Keep `Video 3+` Reserved for HyperFrames Graphics**:
   - Place any titles, lower thirds, callouts, or animated captions generated via **HeyGen HyperFrames** ([Premiere Pro HyperFrames Graphics](../premiere-pro-hyperframes-graphics/SKILL.md)) on `Video 3+` (`trackIndex >= 2`) with `linkAudio: false` so `Video 2` Pexels B-roll and `Audio 1` dialogue remain clean.

---

## Stage 6 — Verification & Safe Handoff

1. **Verify every modified sequence** via `invoke_tool` → `list_sequence_tracks`:
   - `Video 1` holds only the untouched A-roll clip (`startTime: 0`, `clipCount: 1`).
   - `Audio 1` holds only the untouched A-roll audio (`clipCount: 1`), and `Audio 2–4` remain empty (`clipCount: 0`).
   - `Video 2` holds the exact expected B-roll clips at the planned timestamps.
2. **Verify framing** with `get_clip_properties` on adjusted clips.
3. **Do not auto-save `.prproj`**: Leave the project open in Premiere Pro, report all placed clips with clickable local file links and verified Pexels source URLs, and let the user review and save (`Ctrl+S`).
