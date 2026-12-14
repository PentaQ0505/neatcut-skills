---
name: neatcut-pr-to-demo
description: Turn a Git diff, pull request, or feature branch into a voice-paced, privacy-audited release demo video in Neatcut. Use when the user asks to record or produce a product release video, PR walkthrough, or changelog demo.
metadata:
  skillProtocolVersion: "1.0.0"
  dependsOn: "neatcut-core"
  license: "MIT"
---

# `neatcut-pr-to-demo` — PR / Git Diff to Controlled Release Demo

Produces a crisp, factual `45s–75s` product demo video from a repository's code changes using Neatcut's invisible teleprompter, Voice-Paced TTS narration, zero-wake virtual presenter, and deterministic Metal compositor.

Always follow [`neatcut-core`](../neatcut-core/SKILL.md) invariants (`expectedRevision`, `idempotencyKey`, zero `real_camera`, pre-zoom source-space redactions).

---

## Step-by-Step Workflow

### Phase 1 — Ground Facts in Code & `.neatcut/BRANDKIT.md`
1. Inspect the active branch or PR changes (`git status`, `git diff`, or PR summary) to extract **2 to 4 user-visible outcomes** (what changed, which shortcut/button triggers it, and what result appears).
2. Check whether `.neatcut/BRANDKIT.md` (or `.neatcut/DEMO.md`) exists in the workspace:
   - If present, load its **Approved Product Claims**, visual tokens (`padding`, `cornerRadius`, `aspect`), preferred `avatarMode` (`virtual_2d` / `waveform_badge` / `hidden`), and `voiceId`.
   - **Zero-Hallucination Rule**: Never invent benchmark numbers, unshipped features, or pricing claims outside `git diff` and `BRANDKIT.md` Approved Product Claims.
3. Draft a concise, **100% human-conversational 4-step script** (`35s–60s` total, `1` short spoken sentence per step, `8–16` Chinese chars or `<= 18` English words per clause):
   - **Anti-Robotic Tone Mandate (Critical for Voiceover Quality)**:
     - Write the way a real founder talks casually to a colleague over coffee — **NEVER** write stiff brochure/press-release prose (strictly ban robotic filler like *"赋能 / 全链路 / 旨在 / 点击下方按钮即可实现…"* or *"Seamlessly empowering end-to-end workflows…"*).
     - Use natural conversational punctuation (short clauses with `,` / `，` so TTS inserts natural `150ms–220ms` breathing pauses).
   - **Voice Engine Strategy (Avoiding Low-Quality Robotic Default Voices)**:
     - Prefer the user's configured high-realism conversational or **10-second cloned personal voice** (`Doubao Seed-TTS`, `MiniMax speech-02-hd`, `Fish Audio`, `CosyVoice`, `ElevenLabs`, or `gpt-4o-mini-tts`) when available in Neatcut Settings.
     - If recording offline with macOS built-in voices, treat it as a **Scratch Timing Guide Voice** to lock exact UI step durations during automated capture — then remind the user they can swap the entire track in 1 click (`narration_manage(action: "swap_voice")`) to their cloned voice or casually overdub their real voice in the Script tab after watching the finished cut!
   - **Step 0 (Hook, ~4s)**: State the concrete user outcome in plain words.
   - **Step 1 (Setup / Trigger, ~10s)**: Show the entry action or command.
   - **Step 2 (Core Result, ~15s)**: Show the live transformation or verification.
   - **Step 3 (Wrap, ~8s)**: Summarize what shipped in this release.

### Phase 2 — Discover Target Window (or Launch Clean Web Stage) & Prepare Voice-Paced Session
1. Choose the cleanest capture stage (`AGT-009`):
   - **For Web App / Localhost Demos (Recommended)**: Pass `"cleanWebStageURL": "http://localhost:3000"` directly to `capture_prepare_session` to launch Neatcut's built-in **`CleanWebStageWindow`** (`WKWebView` with zero browser bookmarks, zero extension icons, and zero personal autofill clutter) at a standardized golden aspect ratio (`1440×900` or `1280×800`).
   - **For Native macOS App Demos**: Call `capture_list_targets(kind: "window")` to locate the target window (`windowId`, `appName`, `title`), and pass `"standardizeWindowSize": { "width": 1440, "height": 900 }` so Neatcut automatically centers and normalizes the target window before recording (gracefully keeping original bounds if Accessibility resize is unavailable).
2. Call `capture_prepare_session` with:
   ```json
   {
     "targetWindowId": 12345,
     "standardizeWindowSize": { "width": 1440, "height": 900 },
     "teleprompterScriptMarkdown": "1. Ship clean release demos straight from your branch.\n2. Press Command-K to open the bilingual command palette.\n3. Apply automatic click-cluster zoom and source-space privacy masks.\n4. Pass the built-in quality check and export 60fps MP4 in one click.",
     "enableVoicePacedTTS": true,
     "ttsVoiceId": "auto",
     "wpm": 165,
     "avatarMode": "virtual_2d",
     "avatarLayoutMode": "pip",
     "avatarPresetId": "founder-minimal-2d",
     "brandKitPath": ".neatcut/BRANDKIT.md",
     "canvasAspect": "16:9"
   }
   ```
   - **Important**: Never pass `"real_camera"` for `avatarMode` (hard-blocked with `403`). Use `"avatarLayoutMode": "side_by_side"` when the target UI has dense corner controls that should remain 100% unoccluded.
   - Read back `sessionId` and `synthesizedStepDurations` (exact seconds for each synthesized step sentence!). Use `synthesizedStepDurations[i] + 0.35s` as the exact wait window per step so UI actions stay 100% synchronized with the spoken narration without rushing or trailing silence.

### Phase 3 — Drive or Guide the Recording (`capture_control`)
Remind the user that Neatcut shows a non-capturable red border around the recorded target window and that pressing **`⌘⇧Esc`** revokes automation in `< 50ms` at any moment.

1. Start capture:
   - `capture_control(sessionId: sid, action: "start")`
2. For each step `i` (`0 ..< stepCount`):
   - Trigger isolated step narration cue (Neatcut's `excludesCurrentProcessAudio = true` guarantees local cue playback never bleeds into recorded system audio, while its clean digital narration track aligns automatically on the timeline):
     `capture_control(sessionId: sid, action: "play_step_narration", stepIndex: i)`
   - Tag a chapter marker for clean navigation & chapter export:
     `capture_control(sessionId: sid, action: "add_marker", markerLabel: "Step \(i + 1)")`
   - Perform (or prompt the user to perform, or execute via `capture_control(sessionId: sid, action: "run_web_playbook_step", webAction: ...)` inside `CleanWebStageWindow`) the single UI action for step `i`, pacing for `synthesizedStepDurations[i] + 0.35` seconds.
   - If any call returns `403` (`revoked_by_human`), **stop immediately** and hand control back to the user.
3. Finalize & ingest into the timeline:
   - `capture_control(sessionId: sid, action: "stop")`

### Phase 4 — Post-Capture Storyboard Inspection, Audio Polish, Zoom & Privacy Check
1. Call `project_get_state(projectId: "active")` and `media_inspect(projectId: "active", includeCaptions: true, includeWordTimestamps: true, includeSilences: true, includeClickClusters: true, includeFrameOCR: true, includeAudioVisualStoryboard: true, filmstripFps: 1.0)` to review the composite audio-visual storyboard (`storyboardImagePath`) and exact UI button/text coordinates (`ocrBlocks`).
2. Inspect returned frames and `ocrBlocks` for any accidental secret/PII exposure (run the [`neatcut-privacy-audit`](../neatcut-privacy-audit/SKILL.md) checklist if anything sensitive appears).
3. Build one atomic `edit_apply_batch` (dry-running with `edit_propose_batch` first) to:
   - Add smooth `upsert_zoom_span` focus pushes (`scale: 1.45–1.75`, `easeIn: 0.35`, `easeOut: 0.45`) on key `clickClusters` that aren't already covered by human-locked zooms.
   - Optionally enable subtle royalty-free background music with automatic speech ducking via `configure_audio_polish_and_bgm(bgmTrackId: "builtin_ambient", bgmBaseVolume: 18, autoDuckingEnabled: true)`.
   - Add concise `upsert_callout_card` labels (`<= 6` words) positioned away from the avatar corner.
   - Enable word-highlighted captions via `style_caption_runs(size: 60, positionY: 0.80, highlightActiveWord: true)`.

### Phase 5 — Quality Gate & Sandboxed Export
1. Call `quality_check(projectId: "active", expectedRevision: rev)` and verify `passed == true` (`0` offline assets, `0` sealed camera leaks, `0` exposed redaction boundaries, `0` out-of-bounds captions).
2. Call `export_job(projectId: "active", action: "start", preset: "1080p60", subtitleMode: "both", outputFileName: "release-demo-1080p60.mp4")` and poll `export_job(action: "status", jobId: ...)` until `"completed"`.
3. Optionally export a `gif_high_palette` preview (`release-demo-readme.gif`) for attaching directly to the GitHub Pull Request description.
