# VALORANT Creator Studio

Permanent AI video editing studio and creative knowledge base for VALORANT content creation, Omen cinematics, gameplay montages, and Instagram Reels.

## Studio Structure

- `00_REFERENCES/` — Reference reels and inspiration videos for style analysis and pacing extraction.
- `01_RAW_FOOTAGE/` — Original unmodified gameplay captures, Omen cinematics, and voice-line clips (never overwritten).
- `02_AUDIO/` — Music tracks, beat maps, sound effects (SFX), risers, hits, and authentic voice lines.
- `03_BRAND_KIT/` — Creator identity, username/logo, colour palette, typography, caption design, watermarks, and visual assets.
- `04_EDITING_STYLES/` — Permanent editing knowledge base: master style, Omen cinematic rules, montage rules, captions, transitions, sound design, colour grading, motion graphics, and changelog.
- `05_PROJECTS/` — Active and archived project workspaces (inspect notes, EDLs, HyperFrames/FFmpeg compositions, intermediate renders).
- `06_APPROVED_VIDEOS/` — Explicitly approved edits and locked scene references.
- `07_EXPORTS/` — Final deliverables (`Final/`) and review previews (`Previews/`).

## Operating Principles

1. **Preserve Originals**: Never overwrite or modify source media in `01_RAW_FOOTAGE/` or `02_AUDIO/`.
2. **Authentic Assets Only**: Prioritise original gameplay footage and official VALORANT cinematics/voice lines. Never invent voice lines or fake replacement gameplay.
3. **Approval Gate**: Always render a review preview first and wait for explicit user approval before exporting to `07_EXPORTS/Final/` and archiving to `06_APPROVED_VIDEOS/`.
4. **Style Continuity**: Preserve approved preferences in `04_EDITING_STYLES/` and record every approved update in `04_EDITING_STYLES/CHANGELOG.md`.

