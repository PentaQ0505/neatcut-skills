# Neatcut Workspace BrandKit (`.neatcut/BRANDKIT.md`)
# Copy this file to `.neatcut/BRANDKIT.md` in your repository so `neatcut-pr-to-demo`
# and `neatcut-social-cutdowns` apply consistent visual packaging and factual guardrails.

## Brand Identity
- **Product Name**: Neatcut Studio
- **Tagline**: Clear, privacy-first technical product demos on macOS
- **Default Aspect**: `16:9`
- **Preferred Export Preset**: `1080p60`

## Canvas & Packaging Tokens
- **Background Preset**: `graphite-warm` (`#141312` -> `#1C1B19`)
- **Canvas Padding**: `48` pt
- **Window Corner Radius**: `18` pt
- **Shadow Intensity**: `0.42`
- **Primary Accent Hex**: `#E8713A`
- **Highlight Ring Hex**: `#F59E0B`

## Typography (`SIL OFL 1.1` Commercial-Safe Canvas Fonts Only)
- **Headline Font**: `Instrument Serif`
- **UI & Caption Font**: `Geist`
- **Code & Shortcut Callout Font**: `JetBrains Mono`
- **CJK Fallback Font**: `Source Han Sans SC`

## Presenter & Voice Defaults
- **Avatar Mode**: `virtual_2d` (Never `real_camera` in automated sessions)
- **Avatar Preset ID**: `founder-minimal-2d`
- **Avatar Corner**: `bottom_right`
- **Voice ID**: `auto` (macOS offline neural voice; zero cloud key required)
- **Speaking Pace**: `165` WPM

## Approved Product Claims (Factual Guardrails)
Agents generating voiceover scripts or callout titles MUST restrict product claims to verified facts listed below plus concrete changes present in `git diff`:
1. Invisible floating teleprompter stays excluded from screen capture (`sharingType = .none`) and never steals keyboard focus (`canBecomeKey = false`).
2. Voice-paced narration plays cue audio locally while isolating Neatcut's own process audio from recorded system sound.
3. Non-camera modes (`virtual_2d`, `waveform_badge`, `hidden`) never instantiate physical camera inputs (zero green LED activation).
4. Privacy redactions bake in unzoomed source coordinates before camera zoom and persist across preview, MCP inspection, and final export.

## Privacy Redaction Rules
- Always blur `.env` files, Settings > Voice & API credential fields, personal email addresses, internal staging hostnames (`*.internal.example`), and cloud console account IDs before exporting.
