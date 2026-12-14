---
name: neatcut-social-cutdowns
description: Derive 9:16 vertical shorts (TikTok, Reels, Shorts, Xiaohongshu), 1:1 square feed videos (X, LinkedIn), and high-DPI adaptive-palette README/PR GIFs from a 16:9 Neatcut master project while enforcing platform UI safe zones.
metadata:
  skillProtocolVersion: "1.0.0"
  dependsOn: "neatcut-core"
  license: "MIT"
---

# `neatcut-social-cutdowns` — Multi-Platform Aspect & GIF Cutdowns

Adapts a finished `16:9` Neatcut demo into platform-native `9:16` vertical shorts, `1:1` social feed videos, and crisp GitHub `README.md` / Pull Request `gif_high_palette` loops without cropping off active cursor focus or burying captions behind mobile app chrome.

Always follow [`neatcut-core`](../neatcut-core/SKILL.md) invariants.

---

## Platform Safe-Zone & Framing Rules

| Deliverable | Aspect / Preset | Layout & Safe-Zone Contract |
| :--- | :--- | :--- |
| **Vertical Short** (Shorts / Reels / TikTok / 小红书) | `aspect: "9:16"` + `preset: "1080p60"` | Reserve top `14%` for a persistent 1-line `hookTitle` (`Instrument Serif` / `Geist`, `<= 8` words); elevate captions above the bottom **`16%` UI safe zone** (`positionY <= 0.76`) so platform author handles/buttons never cover subtitles; increase click-cluster zoom scale by `+0.25x` (`1.65x–2.0x`) so desktop UI text remains legible on mobile screens. |
| **Square Social Feed** (X / LinkedIn / Product Hunt) | `aspect: "1:1"` + `preset: "1080p60"` | Centered balanced padding (`36pt`), captions at `positionY: 0.82`, avatar scaled cleanly to corner without covering active focal area. |
| **GitHub README / PR Loop** | `aspect: "16:9"` (or `"1:1"`) + `preset: "gif_high_palette"` | Keep clip duration tight (`6s–18s` core highlight), `subtitleMode: "burn_in"` if silent reading is critical, exported via Neatcut's two-pass adaptive palette generator (`gif_high_palette`) for crisp Retina UI edges. |

---

## Step-by-Step Workflow

### 1. Verify Master Project & Create Reversible Checkpoint
1. Call `project_get_state(projectId: "active")` and confirm the master `16:9` cut passes `quality_check`.
2. Record the current `revision` and latest `checkpointId` (or run a no-op / baseline save) so you can cleanly export each derived aspect variant and restore the `16:9` master afterward via `edit_revert` if the user wants to keep `16:9` active in their window!

### 2. Derive & Export `9:16` Vertical Cutdown
1. Call `media_inspect(projectId: "active", includeClickClusters: true)` to identify focal areas.
2. Apply an atomic `edit_apply_batch` containing:
   - `{"op": "derive_aspect_variant", "aspect": "9:16", "elevateCaptionsForSafeZone": true, "hookTitle": "<concise 5-8 word hook>"}`
   - `{"op": "style_caption_runs", "size": 58, "positionY": 0.74, "highlightActiveWord": true}` (strictly above bottom `16%` overlay zone!)
   - Upgraded `upsert_zoom_span` focus tracking (`scale: 1.75`) on key UI actions for mobile readability (respecting any `skippedLockedItems`).
3. Run `quality_check` to verify zero caption overflow on the `9:16` canvas.
4. Export via `export_job(projectId: "active", action: "start", preset: "1080p60", subtitleMode: "burn_in", outputFileName: "cutdown-vertical-9x16.mp4")` and wait for `"completed"`.

### 3. Derive & Export `1:1` Square Feed Variant (When Requested)
1. Apply `{"op": "derive_aspect_variant", "aspect": "1:1", "elevateCaptionsForSafeZone": false}` + `{"op": "style_caption_runs", "size": 60, "positionY": 0.82, "highlightActiveWord": true}`.
2. Run `quality_check`, then export via `export_job(..., preset: "1080p60", subtitleMode: "burn_in", outputFileName: "cutdown-square-1x1.mp4")`.

### 4. Export High-DPI README / PR GIF (`gif_high_palette`)
1. When generating a GitHub README or PR preview GIF, select or trim to the highest-signal `8s–15s` action loop (or use the user's In/Out range from `workspace_get_pointers`).
2. Call `export_job(projectId: "active", action: "start", preset: "gif_high_palette", subtitleMode: "burn_in", outputFileName: "demo-preview.gif")` and poll until `"completed"`.

### 5. Restore Master Aspect (Optional Courtesy)
If the user asked for social cutdown files while continuing to edit their `16:9` master project, call `edit_revert` back to the pre-cutdown `16:9` checkpoint (after all export jobs finish!) and report all exported file paths under `<project>/exports/`.
