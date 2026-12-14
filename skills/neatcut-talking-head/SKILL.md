---
name: neatcut-talking-head
description: Edit and polish talking-head or technical walkthrough recordings in Neatcut—trimming dead air with natural breath padding, fixing technical terminology in captions, styling active-word highlights, and placing callout cards away from the presenter avatar.
metadata:
  skillProtocolVersion: "1.0.0"
  dependsOn: "neatcut-core"
  license: "MIT"
---

# `neatcut-talking-head` — Technical Walkthrough & Talking-Head Polish

Transforms raw voiceover or talking-head screen walkthroughs into tight, natural, broadcast-grade tutorials without robotic jump-cuts or mid-syllable clipping.

Always follow [`neatcut-core`](../neatcut-core/SKILL.md) invariants (`expectedRevision`, `idempotencyKey`, `skippedLockedItems` respect, `<= 40%` cut circuit breaker).

---

## Step-by-Step Workflow

### 1. Inspect Composite Storyboard, Word Timestamps, Silences & Avatar Placement
1. Call `project_get_state(projectId: "active")` to read `revision`, `durationSeconds`, `avatarSpec` (which corner/mode/`side_by_side` layout the presenter occupies), and `lockedItemIds`.
2. Call `media_inspect(projectId: "active", includeCaptions: true, includeWordTimestamps: true, includeSilences: true, includeClickClusters: true, includeAudioVisualStoryboard: true, filmstripFps: 0.5)` so you can inspect the single composite audio-visual `storyboardImagePath` (thumbnails + 10ms dB waveform + word timestamps + click ticks) and accurately spot verbal slips (`嗯/呃`, repeated retakes) alongside dead air.

### 2. Natural Breath-Preserving Silence Removal (`SilenceTrimPreset`)
Choose one of Neatcut's three calibrated speech-pacing presets (`silencePreset` in `media_inspect` or `{"op": "trim_silence_preset", "preset": ...}`) or filter `silenceRanges` manually:
- **3 Speech Pacing Presets (`AUD-002`)**:
  - `"tightFast"` (`快节奏`): `-36 dB` threshold · `0.35s` min pause · `0.08s` breath padding (short-form social clips).
  - `"naturalLecture"` (`自然讲解`, default): `-40 dB` threshold · `0.60s` min pause · `0.15s` breath padding (product demos & technical tutorials).
  - `"relaxedPacing"` (`舒缓留白`): `-44 dB` threshold · `0.95s` min pause · `0.24s` breath padding (deep-dive narrative walkthroughs).
- **Manual `trim_range` acoustic hygiene**:
  - Keep `padBefore >= 0.15` and `padAfter >= 0.15` for standard tutorials so `150ms` of room tone remains around spoken consonants.
  - Never place two cuts closer than `0.30s` apart; merge or skip tiny trims that would leave `< 0.30s` video slivers.
  - Sort `trim_range` operations in **descending chronological order** (from end of timeline toward `0.0s`) or batch via `ripple_delete_ranges` / `trim_silence_preset`.
- **Single-Round Inline Cut-Boundary Self-Check (`AGT-004`)**:
  - Immediately inspect `durationStats` and `inlineQualityReport.clippedSpeechWarnings` returned inside `edit_apply_batch`! If any cut reports `clippedSpeechWarnings` (`±60ms` vocal energy peak & `suggestedExpandPaddingMs`), revert via `edit_revert(checkpointId)` and expand padding by `suggestedExpandPaddingMs` in one deterministic retry without extra inspection calls.

### 3. Dry-Run Against the `> 40%` Circuit Breaker
1. Call `edit_propose_batch(projectId: "active", expectedRevision: rev, operations: trimOps)`.
2. Check `cutRatio` and `requiresHumanReview`:
   - If `cutRatio > 0.40` (e.g. a raw take with long idle pauses while waiting for builds), **split into two logical passes** or explicitly ask the user before submitting so they understand why Neatcut's `202 needs_human_review` safety gate triggers.
   - Verify `warnings` contains zero `< 0.30s` micro-fragments.

### 4. Terminology Correction, Captions & Avatar-Safe Callouts
After applying silence trims (and reading the new `revision` from `edit_apply_batch` / `project_get_state`):
1. **Fix Domain Terminology**: Scan caption phrases for misheard technical identifiers (e.g., framework names, CLI flags, product names from `README.md` or `.neatcut/BRANDKIT.md`) and emit `update_caption_text` operations (`{"op": "update_caption_text", "at": t, "text": corrected}`).
2. **If a Spoken Sentence Needs Re-Recording Without Retaking**:
   - Use `narration_manage(projectId: "active", expectedRevision: rev, action: "resynthesize_segment", segmentId: segId, newText: updatedSentence, autoFreezeFit: true)` so Neatcut synthesizes the updated line and automatically extends a clean still-frame (`VOX-005`) if the new phrasing is slightly longer.
3. **Avatar-Avoiding Callout Cards**:
   - Place `upsert_callout_card` summaries (`<= 7` words) at chapter transitions:
     - When avatar is `bottom_right` (default): place callouts at `positionX: 0.22, positionY: 0.16` (top-left) or `positionX: 0.78, positionY: 0.16` (top-right).
     - Never place callouts in the bottom `25%` (`positionY > 0.72`) where captions (`positionY: 0.80`) or avatar bubbles sit.
4. **Voice Enhancement, Royalty-Free BGM Ducking & Caption Styling**:
   - Enable studio voice isolation & optional auto-ducking BGM when raw mic audio has room echo: `{"op": "configure_audio_polish_and_bgm", "voiceEnhanceEnabled": true, "voiceEnhanceMix": 60, "bgmTrackId": "builtin_lofi", "autoDuckingEnabled": true}`.
   - Include `{"op": "style_caption_runs", "size": 62, "positionY": 0.80, "highlightActiveWord": true}`.

### 5. Pre-Delivery Quality Verification
Run `quality_check(projectId: "active", expectedRevision: latestRev)` and confirm zero mid-word cut warnings and zero out-of-bounds captions before reporting completion or starting `export_job`.
