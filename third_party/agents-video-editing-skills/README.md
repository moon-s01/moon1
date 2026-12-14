# Imported local video skills

These skills are stored under `.agents/skills/` so Codex can discover them when this repository is opened.

Source: [iamaanahmad/agents-video-editing-skills](https://github.com/iamaanahmad/agents-video-editing-skills)  
Pinned upstream commit: [46b6dc3e4f8a5e2104d18ac13190d0d8a2fea932](https://github.com/iamaanahmad/agents-video-editing-skills/commit/46b6dc3e4f8a5e2104d18ac13190d0d8a2fea932)  
License: MIT. The upstream `LICENSE` and `NOTICE.md` are kept in this folder for attribution.

## Included

- `ffmpeg-essentials`: local media conversion, trim, resize and reframe recipes.
- `captions-subtitles`: local Whisper transcription, SRT/ASS styling and burn-in.
- `vertical-shorts`: 9:16 framing, UI safe zones and Shorts structure.
- `motion-design-craft`: motion timing, legibility and visual hierarchy.
- `video-qa`: export checks; includes a small Python probe script using ffprobe.

## Cost and prerequisites

No paid API or plugin is required by these included skills. The caption workflow uses locally run Whisper packages and downloaded models; that uses local storage/compute, not an API credit. Rendering and QA need FFmpeg/ffprobe installed locally. Some upstream skills not copied here describe optional paid cloud services; those are excluded.
