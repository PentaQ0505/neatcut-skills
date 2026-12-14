---
name: neatcut-privacy-audit
description: Audit a Neatcut timeline for exposed API keys, tokens, passwords, personal emails, internal URLs/IPs, or user-marked @region boxes, and apply pre-zoom unzoomed source-space privacy redaction masks across full exposure intervals.
metadata:
  skillProtocolVersion: "1.0.0"
  dependsOn: "neatcut-core"
  license: "MIT"
---

# `neatcut-privacy-audit` — Zero-Leak Source-Space Privacy Redaction

Performs a thorough visual + spatial pointer security audit across a Neatcut project and bakes `SourceRedactionRegion` masks in **unzoomed source coordinates** before camera zoom (`Stage 2` of Neatcut's deterministic Metal `TimelineCompositor`), guaranteeing zero secret leakage across preview, zoom push-ins, contact sheets, and exports.

Always follow [`neatcut-core`](../neatcut-core/SKILL.md) invariants.

---

## Mandatory Monotonic Privacy Rules

1. **Never Remove or Shrink Existing Redactions**: Privacy masks are strictly additive during agent sessions. Never delete, shorten, or shrink any existing `redaction` item.
2. **Unzoomed Source-Space Coordinates (`[0.0, 1.0]`)**: Every `add_redaction_blur` rectangle (`x, y, width, height`) is normalized against the unzoomed source frame (`(0,0)` top-left to `(1,1)` bottom-right). Because Neatcut bakes redactions *before* applying `CameraZoomSpan` transforms, a single source-space mask tracks every zoom pan/push automatically with zero pixel drift.
3. **Generous Temporal & Spatial Padding**:
   - **Temporal margin**: Extend `start = max(0, firstSeen - 0.25)` and `end = min(duration, lastSeen + 0.25)` so window fade-ins, scrolling transitions, and cut boundaries never flash 1 unredacted frame (`EXC-07`).
   - **Spatial margin**: Pad bounding boxes by `+0.015` (`1.5%` of frame width/height) around sensitive text so blur filter edges never leave outer glyphs readable.

---

## Step-by-Step Audit Workflow

### Step 1 — Honor User `@region` Spatial Pointers First
1. Call `project_get_state(projectId: "active")` and `workspace_get_pointers(projectId: "active")`.
2. If `spatialRegions` contains any user-drawn `@region(t, x, y, w, h)` boxes:
   - Those coordinates are **already normalized in unzoomed source space**!
   - Determine how long that UI surface stays on screen around timestamp `t` (using `media_inspect` at `1.0 fps` around `[max(0, t - 5), min(duration, t + 10)]`), and create an `add_redaction_blur` operation covering the full exposure interval.

### Step 2 — Segmented `1.0 fps` Redacted Filmstrip + On-Device Vision OCR Coordinate Sweep (`FX-014` / `AGT-003`)
Because `media_inspect` caps output at `24` frames per call (`maxFramesCap = 24`), scan longer videos in contiguous `24s` windows (`[0, 24]`, `[24, 48]`, … at `filmstripFps: 1.0`, **`includeFrameOCR: true`**):

- **Zero-Guess Bounding Boxes**: Use `ocrBlocks[]` (`{timestamp, text, confidence, sourceNormRect}`) returned by Neatcut's local Apple `Vision` (`VNRecognizeTextRequest`) engine to obtain exact unzoomed source-space rectangles for detected strings instead of guessing pixel coordinates visually!
- Note that Neatcut also automatically applies Stage 2 source-space redactions to the Launch Hub `thumbnail.jpg` cover, `storyboard.jpg`, and all `media_inspect` outputs so redacted secrets never leak through project thumbnails or subsequent OCR queries.

Inspect each returned frame, `ocrBlocks[]`, and caption transcript for:
1. **Credentials & Secrets**: `.env` values, `Authorization` headers, OAuth client secrets, webhook URLs, SSH keys, CLI tokens, cloud console secret rows, or settings API key fields.
2. **Personal & Customer PII**: Personal email addresses, phone numbers, street addresses, customer names/IDs in admin dashboards, billing card digits, or browser autofill popups.
3. **Internal Infrastructure**: Private staging URLs, internal IPv4/IPv6 addresses, database connection strings, or local user home directory paths if the user asked for clean public anonymity.

### Step 3 — Choose Appropriate Mask Style
- `"gaussianBlur"` (`"radius": 28.0` to `36.0`): Default clean editorial look for blurred UI sidebars, email lists, and account headers.
- `"pixelate"` (`"radius": 20.0`): High-salience mosaic when deliberately signaling "redacted credential" in security tutorials.
- `"solidMask"`: Maximum zero-entropy opaque redaction block for high-contrast terminal tokens or single-character secrets where zero luminance hints may remain.

### Step 4 — Apply Atomically & Re-Verify Visually
1. Dry-run via `edit_propose_batch`, then commit via `edit_apply_batch` with `reason: "Privacy audit: redact sensitive regions in source space"`.
2. **Closed-Loop Verification**: Call `media_inspect` again at the redacted timestamps (`filmstripFps: 1.0`)! Because `media_inspect` renders through `TimelineCompositor` with redactions baked in, visually confirm every sensitive string is 100% illegible in the returned frames.
3. Run `quality_check(projectId: "active")` to verify cut-boundary coverage (`0` redaction boundary warnings) and sealed camera track isolation (`0` sealed camera references).
