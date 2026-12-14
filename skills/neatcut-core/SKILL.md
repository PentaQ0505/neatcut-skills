---
name: neatcut-core
description: Core protocol, RationalTime math, optimistic locking, idempotency, human-lock respect, and privacy redlines for controlling Neatcut via MCP (skillProtocolVersion 1.0.0). Always load this baseline before running any Neatcut recording or editing workflow.
metadata:
  skillProtocolVersion: "1.0.0"
  license: "MIT"
---

# Neatcut Core Protocol & Safety Baseline (`v1.0.0`)

Use this skill whenever interacting with **Neatcut**'s MCP server (`neatcut`). Every higher-level Neatcut workflow (`neatcut-pr-to-demo`, `neatcut-talking-head`, `neatcut-privacy-audit`, `neatcut-social-cutdowns`, `neatcut-remake`) inherits the invariants defined here.

---

## 1. Mandatory State-First & Optimistic Lock Loop

Never guess clip IDs, durations, or revision numbers. Follow this deterministic transaction loop:

1. **Read State**: Call `project_get_state(projectId: "active")` to obtain:
   - `revision` (integer optimistic lock token)
   - `skillProtocolVersion` (verify major version `1.x` compatibility)
   - `durationSeconds` and `durationRational` (`value / 60000`, `RationalTime` timescale `60000`)
   - `lockedItemIds` (human-refined items with `autoLock == true`)
   - `avatarSpec` (`mode` and `cameraTrackPrivacyState`)
2. **Read Spatial Pointers & Redacted Media**:
   - Call `workspace_get_pointers(projectId: "active")` when the user refers to "here", "this box", or `@region(t, x, y, w, h)` drawn on the canvas.
   - Call `media_inspect(projectId: "active", includeCaptions: true, includeSilences: true, silencePreset: "naturalLecture", includeClickClusters: true, filmstripFps: 1.0)` to inspect speech, pauses (using `"tightFast"`, `"naturalLecture"`, or `"relaxedPacing"`), click clusters, and up to `24` privacy-redacted frames per call.
3. **Dry-Run Non-Trivial Batches**:
   - Call `edit_propose_batch(projectId: "active", expectedRevision: rev, operations: [...])` to check duration delta, micro-fragment warnings (`< 0.30s`), and `skippedLockedItems` without mutating the timeline.
4. **Atomic Commit with Idempotency & Zero-Extra-Token Inline Self-Check**:
   - Call `edit_apply_batch(projectId: "active", expectedRevision: rev, idempotencyKey: "<uuid-v4>", reason: "<concise audit summary>", operations: [...])`.
   - Every `edit_apply_batch` creates a pre-transaction checkpoint, lands as **one atomic Undo step** via Neatcut's `CoreCommandBus`, and **returns an inline self-inspection receipt in the same response**:
     - `txId`, `newRevision`, `checkpointId`
     - `durationStats`: `{beforeSec, afterSec, deltaSec}`
     - `skippedLockedItems`: locked items preserved via `EDT-004`
     - `inlineQualityReport`: `{clippedSpeechWarnings[], redactionGapWarnings[], microFragmentWarnings[]}` (where each `clippedSpeechWarnings` entry reports `cutTimelineSeconds`, `affectedWordOrSnippet`, `boundaryVoiceEnergyDB` in the `±60ms` `300Hz–3.4kHz` vocal band, and `suggestedExpandPaddingMs`!).
   - Inspect `inlineQualityReport.clippedSpeechWarnings` immediately: if a cut sliced active speech (`boundaryVoiceEnergyDB > -34 dBFS`), revert or widen breath padding by `suggestedExpandPaddingMs` without needing extra `media_inspect` / `quality_check` round-trips!

---

## 2. Error Recovery & Circuit Breakers

| Status / Code | Meaning | Required Agent Action |
| :--- | :--- | :--- |
| **`409` (`revision_conflict`)** | The user edited the timeline in the desktop UI after you read `revision`. | Re-call `project_get_state`, re-align timestamps against the updated timeline, and preserve any newly added `lockedItemIds`. Never force-overwrite. |
| **`skippedLockedItems` non-empty** | One or more target zoom spans, redactions, or narration segments were manually adjusted by the user (`autoLock = true`). | Respect the skip silently or report which user-locked items were preserved. Never delete and recreate a locked item to bypass `autoLock`. |
| **`202` (`needs_human_review`)** | Batch removes `> 40%` of total timeline duration or attempts to remove/shrink a privacy redaction. | Stop mutating and ask the user in chat to confirm or click **Approve** on the pending review banner inside Neatcut. |
| **`403` (`real_camera_forbidden` / `sandbox_violation` / `revoked_by_human`)** | Attempted physical camera wakeup, path traversal outside `exports/`, or user pressed `⌘⇧Esc` emergency takeover. | Immediately stop automated actions and defer to the user. Do not retry `real_camera` or alternate file paths. |
| **Network timeout during `edit_apply_batch`** | Uncertain delivery. | Retry with the **exact same `idempotencyKey`** (cached across 500 recent calls) so Neatcut replays the prior result without double-applying cuts. |

---

## 3. Controlled `PatchOp` Reference (`edit_propose_batch` / `edit_apply_batch`)

Each element in `operations` is a JSON object with `"op"`:

- `trim_silence_preset`: `{"op": "trim_silence_preset", "preset": "naturalLecture"}`
  - Applies Neatcut's local DSP silence trimmer with one of the three `AUD-002` pacing presets: `"tightFast"` (`-36 dB / 0.35s / 0.08s`), `"naturalLecture"` (`-40 dB / 0.60s / 0.15s`, default), or `"relaxedPacing"` (`-44 dB / 0.95s / 0.24s`).
- `trim_range`: `{"op": "trim_range", "start": 4.20, "end": 5.35, "padBefore": 0.15, "padAfter": 0.15}`
  - Removes `[start + padBefore, end - padAfter]` with ripple closure. Avoid leaving clips shorter than `0.30s`.
- `upsert_zoom_span`: `{"op": "upsert_zoom_span", "id": "<optional-uuid>", "start": 6.0, "end": 9.2, "scale": 1.65, "focusX": 0.72, "focusY": 0.34, "easeIn": 0.35, "easeOut": 0.45}`
  - Coordinates `focusX`, `focusY` are normalized `[0.0, 1.0]` in **unzoomed source coordinates**.
- `remove_zoom_span`: `{"op": "remove_zoom_span", "id": "<uuid>"}` (skipped if human-locked).
- `add_redaction_blur`: `{"op": "add_redaction_blur", "start": 0.0, "end": 12.5, "x": 0.12, "y": 0.18, "width": 0.36, "height": 0.08, "style": "gaussianBlur", "radius": 28.0}`
  - Coordinates `x, y, width, height` are normalized `[0.0, 1.0]` in **unzoomed source space** (baked before camera zoom!). `style` supports `"gaussianBlur"`, `"pixelate"`, or `"solidMask"`.
- `upsert_callout_card`: `{"op": "upsert_callout_card", "text": "⌘K Command Palette", "start": 10.0, "end": 13.0, "positionX": 0.25, "positionY": 0.16}`
- `update_caption_text`: `{"op": "update_caption_text", "at": 7.4, "text": "ScreenCaptureKit fMP4 writer"}`
- `style_caption_runs`: `{"op": "style_caption_runs", "size": 62, "positionY": 0.80, "highlightActiveWord": true}`
- `set_canvas_frame`: `{"op": "set_canvas_frame", "aspect": "16:9", "padding": 48, "cornerRadius": 18, "shadowIntensity": 0.42}`
- `set_avatar_presentation`: `{"op": "set_avatar_presentation", "mode": "virtual_2d", "presetId": "founder-minimal-2d"}`
  - Allowed `mode` values over MCP: `"virtual_2d"`, `"waveform_badge"`, `"hidden"`. Never `"real_camera"`.
- `derive_aspect_variant`: `{"op": "derive_aspect_variant", "aspect": "9:16", "elevateCaptionsForSafeZone": true, "hookTitle": "Zero-Leak Demos in 60s"}`

---

## 4. Four Non-Negotiable Product Redlines

1. **Zero Physical Camera Activation**: Never pass `avatarMode: "real_camera"` to `capture_prepare_session` or `set_avatar_presentation`.
2. **Source-Space Privacy Redaction First**: Always specify redaction boxes in unzoomed `[0, 1]` source coordinates covering the entire exposure window (plus `0.10s` safety margin on both ends). Never ask to remove an existing redaction.
3. **Commercial Font Hygiene**: Only reference `SIL OFL 1.1` commercial-safe fonts (`Geist`, `Geist Mono`, `JetBrains Mono`, `Instrument Serif`, `Caveat`, `Source Han Sans SC`, `Source Han Serif SC`) on rendered video canvas titles/captions—never macOS system `SF Pro` or `PingFang SC`.
4. **Quality Gate Before Delivery**: Always run `quality_check` and resolve any blocking errors before calling `export_job(action: "start", ...)`.
