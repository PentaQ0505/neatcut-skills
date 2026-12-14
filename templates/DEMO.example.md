# Neatcut Demo Playbook (`.neatcut/DEMO.md`)
# Generated or maintained by `neatcut-remake` and `neatcut-pr-to-demo`.

## Demo Metadata
- **Title**: Release v1.4 — Instant Privacy Redaction & Voice-Paced Walkthrough
- **Target Duration**: `45s – 60s`
- **Primary Aspect**: `16:9` (`1080p60`), plus `9:16` vertical cutdown & `gif_high_palette` README preview
- **Target Window**: `Neatcut` (or local dev app window)

## Pacing & Rhythm Blueprint (`Keep` vs `Replace`)
### Keep (Structural Cadence from Reference)
- **00.0s – 04.0s (Hook)**: Open immediately on the finished outcome with a `1.45x` smooth spring zoom onto the active result—no static splash slide.
- **04.0s – 18.0s (Problem -> Core Action 1)**: Show the single keyboard shortcut or UI action (`⌘K`), holding zoom for `2.4s` around click clusters (`easeIn=0.35s`, `easeOut=0.45s`).
- **18.0s – 36.0s (Core Action 2 + Proof)**: Demonstrate live verification with concise 1-line callout cards (`<= 7` words per card) positioned away from the bottom-right avatar bubble.
- **36.0s – 48.0s (Wrap & CTA)**: Pull back to `1.0x` full-frame overview with a clean closing chapter marker.

### Replace (Project-Specific Content)
- Replace reference app UI with our live repository feature from the current branch.
- Replace reference voiceover with factual narration grounded strictly in `git diff` and `.neatcut/BRANDKIT.md` Approved Product Claims.

## Chapter & Step Script (Voice-Paced TTS + Invisible Teleprompter)
1. **[Step 0 — Hook]** "Shipping a product demo shouldn't risk leaking credentials or retaking ten times."
2. **[Step 1 — Spatial Redaction]** "Drag an `@region` box over sensitive config lines; Neatcut bakes the mask in source coordinates before any camera zoom."
3. **[Step 2 — Voice-Paced Action]** "Follow each voice-paced cue in the invisible prompter while your target window keeps keyboard focus."
4. **[Step 3 — Export Gate]** "Run the built-in quality check and export crisp 60fps MP4 and README GIFs in one pass."
