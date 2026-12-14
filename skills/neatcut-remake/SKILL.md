---
name: neatcut-remake
description: Analyze a reference product demo video's hook timing, zoom cadence, callout rhythm, and visual hierarchy into a structured .neatcut/DEMO.md Keep/Replace playbook, then apply that pacing to the user's own Neatcut project.
metadata:
  skillProtocolVersion: "1.0.0"
  dependsOn: "neatcut-core"
  license: "MIT"
---

# `neatcut-remake` — Reference Pacing & Structure Remake

Extracts the **structural rhythm** (hook timing, shot duration distribution, zoom push/pull cadence, caption density, and chapter pacing) from a reference demo video—without copying proprietary visual assets or claims—codifies it into `.neatcut/DEMO.md`, and applies that rhythm to the user's own Neatcut project.

Always follow [`neatcut-core`](../neatcut-core/SKILL.md) invariants.

---

## Step-by-Step Workflow

### Phase 1 — Deconstruct Reference Pacing
1. Inspect the reference video (either imported into the Neatcut media library via `import_media` + `analyze_media` / `look_at_media`, or provided as timestamps/notes by the user).
2. Measure and document 5 structural dimensions:
   - **Hook Window (`0s – Xs`)**: How quickly does the reference show the end result before explaining setup?
   - **Shot & Cut Cadence**: Average seconds between visual state changes or cuts.
   - **Camera Zoom Rhythm**: Typical zoom scale (`1.35x–1.85x`), hold duration (`2.0s–4.5s`), and ease curves (`easeIn`, `easeOut`).
   - **Callout & Caption Density**: Words per callout card (`<= 7` words), caption vertical placement, and active-word highlight usage.
   - **Canvas Packaging**: Padding ratio (`32pt–64pt`), corner rounding, shadow depth, and presenter presence (`virtual_2d` / `waveform_badge` / `hidden`).

### Phase 2 — Write `.neatcut/DEMO.md` (`Keep` vs `Replace`)
Write or update `.neatcut/DEMO.md` in the user's workspace (modeled on [`templates/DEMO.example.md`](../../templates/DEMO.example.md)):
- **`Keep` Section**: Only structural timing, zoom envelope parameters, chapter beat durations, and safe-zone layout ratios.
- **`Replace` Section**: Map each beat to the user's **actual product screens, real `git diff` capabilities, and `.neatcut/BRANDKIT.md` Approved Product Claims**. Never copy competitor trademarks, slogans, unverified claims, or copyrighted artwork.

Present the `.neatcut/DEMO.md` beat table briefly if the user asked to review the remake plan before recording or cutting.

### Phase 3 — Apply Remake Blueprint to User's Project
Depending on whether the user already recorded footage or wants to record fresh:

- **Case A — Fresh Guided Recording**:
  - Feed the `.neatcut/DEMO.md` chapter script directly into `capture_prepare_session(enableVoicePacedTTS: true, ...)` following [`neatcut-pr-to-demo`](../neatcut-pr-to-demo/SKILL.md), matching each beat's target duration via `synthesizedStepDurations`.
- **Case B — Existing Footage on Timeline**:
  1. Call `project_get_state(projectId: "active")` and `media_inspect(projectId: "active", includeCaptions: true, includeSilences: true, includeClickClusters: true, filmstripFps: 1.0)`.
  2. Build an atomic `edit_propose_batch` -> `edit_apply_batch` transaction that:
     - Trims excess dead air (`trim_range` with `0.15s` breath padding, respecting `<= 40%` duration cut guard) to match the target beat durations.
     - Applies the reference canvas packaging (`set_canvas_frame` padding, cornerRadius, shadowIntensity).
     - Places rhythmic `upsert_zoom_span` pushes aligned to `clickClusters` at the blueprint's target scale & ease curves (skipping `lockedItemIds`).
     - Adds beat-aligned `upsert_callout_card` headlines and `style_caption_runs`.
  3. Run `quality_check` and deliver via `export_job` once all checks pass.
