---
name: ffmpeg-video-pipeline
description: Process, encode, mix audio, merge voiceovers, burn captions, and optimize MP4 video files using FFmpeg and FFprobe.
---

# FFmpeg Pipeline Rules
- Always inspect input media first with \fprobe -v error -show_format -show_streams <file>\.
- Export web/social-ready MP4 using H.264 (\-c:v libx264 -pix_fmt yuv420p -crf 18 -preset medium\) and AAC audio (\-c:a aac -b:a 192k\).
- Normalize voiceover loudness to \-14 LUFS\ using \-af loudnorm=I=-14:TP=-1.5:LRA=11\.
- Duck background music under narration using \sidechaincompress\ or lowered volume filters.
- Never overwrite the original source file; always output to a new filename.
