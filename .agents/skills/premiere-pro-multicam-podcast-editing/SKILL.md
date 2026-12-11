---
name: premiere-pro-multicam-podcast-editing
description: End-to-end Adobe Premiere Pro multi-camera podcast and interview editing workflow. Use when syncing multi-cam video and external mics with Create Multi-Camera Source Sequence, live angle switching (1/2/3), Rolling Edits, grading inside the Multi-Camera Source, fixing split 30-minute camera files via Nesting, building split-screen two-shot angles, or repurposing 16:9 podcasts to 9:16 with Auto Reframe.
---

# Premiere Pro Multi-Cam Podcast Editing

Modern Adobe Premiere Pro multi-camera podcast and interview workflow covering audio-synced multicam setup, `All Cameras` audio routing, live keyboard angle switching, in-source color/audio fixing, segmented camera recovery, split-screen angles, and vertical repurposing.

> **Source Reference:** Grounded in Premiere Gal — *"Mastering Multi-Camera Editing in Premiere Pro Made Easy"* (`https://www.youtube.com/watch?v=KnlPOB34Fng`). See [multicam-shortcuts-and-checklist.md](references/multicam-shortcuts-and-checklist.md) for shortcuts and troubleshooting.

---

## 1. Create a Multi-Camera Source Sequence

1. Rename angle clips cleanly in the **Project** panel first (e.g., `Cam A`, `Cam B`, `Podcast Audio`).
2. Select all camera angles and external audio file(s) -> right-click **`> Create Multi-Camera Source Sequence`**:
   - **Synchronize Point:** Choose **`Audio`** (automatic waveform sync, no clapper needed) or **`In Points`** (mark `I` in the Source Monitor at frame 0 when all local tracks share identical start times, e.g., Riverside downloads).
   - **Sequence Preset:** Keep at **`Automatic`** to match footage specs (`Sequence > Sequence Settings` lets you adjust later).
   - **Offset Audio:** `0`, and check **`Move source clips to Processed Clips bin`** to keep your Project panel tidy.
   - **Camera Names:** Choose **`Use Clip Names`**.

### Audio Sequence Settings (Choose by Production Type)
- **`All Cameras` *(Recommended for Podcasts/Interviews)*:** Keeps every speaker's isolated microphone track accessible in the edit timeline so you can mute coughs or cross-talk cleanly per track.
- **`Camera 1`:** Outputs a single shared audio track (best when one master recorder covers everyone).
- **`Switch Audio`:** Audio follows whichever camera angle is active.

---

## 2. Live Angle Switching & Rolling Edits

1. Right-click the Multi-Camera Source Sequence **`> New Sequence From Clip`**.
2. In the **Program Monitor**, enable the **`Multi-Camera View`** toggle (if missing, click the **`+` Button Editor** and drag `Toggle Multi-Camera View` onto the toolbar).
3. **Live Switching Pass:** Press **`Space`** to play and tap number keys **`1`**, **`2`**, **`3`** (or click camera tiles) to record angle cuts live in real time.
4. **Fine-Tune Timing Without Losing Sync:** Hold **`Ctrl`** (Windows) / **`Cmd`** (Mac) and drag any cut boundary—this temporarily activates the **Rolling Edit Tool**, sliding the cut point earlier or later between adjacent angles cleanly.

---

## 3. Grade & Clean Inside the Multicam Source (`Open in Timeline`)

Never apply identical color corrections repeatedly to 80 individual cut clips on your main edit timeline:

1. Right-click the Multi-Camera Source Sequence in the **Project** panel **`> Open in Timeline`**.
2. You now see every raw camera stacked vertically (`V1`, `V2`, `V3`) and audio tracks below (`A1`, `A2`...).
3. **Global Camera Color Grading:** Toggle eye icons off on top video tracks temporarily to see `V1`, apply **`Lumetri Color`** / LUTs once per camera layer, then turn all track eyes back on. Every cut in your edit timeline inherits the grade instantly.
4. **Clean Up Cross-Talk on `All Cameras` Edits:** At overlap/cough spots, unlink audio if needed, cut around the noise, and press **`Shift + E`** (**Enable/Disable**) to mute just that audio segment cleanly without deleting it from sync.

---

## 4. Fix Split/Interrupted Camera Files (30-Minute Camera Limits)

When a DSLR/mirrorless camera splits a 1-hour interview into multiple files alongside one continuous external WAV:

1. Drop the continuous audio and split camera segments onto a temporary prep timeline.
2. Lasso Clip 1 + audio **`> right-click > Synchronize` (`Audio`)**.
3. Razor-cut the continuous audio after Clip 1's end (if needed to isolate Clip 2's sync window), sync Clip 2 + remaining audio **`> Synchronize`**, then delete cut points between identical audio segments to rejoin the continuous mic track.
4. Replace scratch camera audio with the clean mic track, trim leading excess so all cameras align cleanly at frame `00:00`, select each stacked camera's video clips **`> right-click > Nest`** (e.g., `Gal Cam`), and treat the nested sequence as a single camera angle.

---

## 5. Build a Side-by-Side Split-Screen Multicam Angle

Give your multi-cam edit a 3rd "Both Speakers" wide/split angle:

1. Duplicate one nested camera sequence (e.g., `Split Cam`) and open it in timeline.
2. Stack the second speaker's camera layer on `V2` above `V1`.
3. In **`Effect Controls`** (or switch Program Monitor overlay selector from `Transform` to **`Crop`**), adjust `Position` and crop both layers (`50%` left / `50%` right) side-by-side.
4. *(Optional Divider Line)* **`File > New > Color Matte`** (pure white), place on `V3`, uncheck **`Uniform Scale`**, and set **`Scale Width: 1`** for a crisp vertical divider.
5. Select `Cam 1`, `Cam 2`, `Split Cam`, and audio **`> Create Multi-Camera Source Sequence`** using **`In Points`** + **`All Cameras`** audio.

---

## 6. Fast Rough Cut & 9:16 Vertical Repurposing

- **Transcript Rough Cut (`Window > Text > Transcript` or Local WhisperX):** Transcribe dialogue with speaker labels inside Premiere—or run **WhisperX** with speaker diarization (`whisperx <audio> --model small --device cpu --compute_type int8 --diarize --hf_token <TOKEN> --output_format json`) for automated local word-level multi-speaker transcripts & EDLs—filter/delete filler words (`um`, `uh`) and dead pauses (`> 0.5s`) via ripple delete, and reorder story paragraphs like a text doc *before* doing your fine angle-switching pass.
- **Audio Smoothness:** Add **`Constant Power`** (`Ctrl/Cmd + Shift + D`, `2–4` frames) across tight dialogue jump cuts.
- **9:16 Reels/Shorts (`Sequence > Auto Reframe Sequence`):** Duplicate the finished 16:9 sequence -> **`Sequence > Auto Reframe Sequence`** -> choose **9:16 Vertical** (`Default` or `Slower Motion`), then refine active-speaker tracking keyframes in `Effect Controls` where needed.
