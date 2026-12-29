---
name: whisper-captions
description: Generate word-level transcripts and SRT/JSON subtitles from voiceover audio using Whisper for synced animated captions.
---

# Whisper Transcription Rules
- Transcribe narration locally with word timestamps enabled (e.g., \whisper audio.wav --word_timestamps True --output_format json\).
- Convert word-level timings into 1–3 word punchy caption chunks for vertical reels or full phrase blocks for 16:9 YouTube explainers.
- Keep captions strictly inside platform safe areas (avoid bottom 20% UI overlap on Reels/Shorts/TikTok).
- Verify spelling of proper nouns, Tagalog/English terms, and technical jargon in the generated transcript before animating.
