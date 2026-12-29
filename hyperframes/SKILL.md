---
name: hyperframes
description: Build, validate, and render HTML/CSS/JS video compositions to MP4 using HyperFrames. Use for animated explainers, reels, kinetic typography, charts, and motion graphics.
---

# HyperFrames Production Rules
- Build each video as a deterministic HTML composition with a root element using \data-composition-id\, \data-width\, \data-height\, and \data-duration\.
- Use \1080x1920\ (9:16) for vertical reels/shorts or \1920x1080\ (16:9) for YouTube explainers at 30 fps.
- Register one paused GSAP timeline on \window.__timelines[""]\.
- Never use \Math.random()\ (unseeded), \Date.now()\, or infinite \epeat: -1\.
- Animate transforms (\x\, \y\, \scale\, \otation\) and \opacity\ only—never \	op\, \left\, \width\, or \height\.
- Always validate before rendering: run \
px hyperframes check --json\ and inspect snapshots.
- Finish by rendering to MP4 only after FFmpeg/FFprobe checks pass (\
px hyperframes doctor --json\).
