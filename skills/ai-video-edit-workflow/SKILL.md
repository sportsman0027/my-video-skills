---
name: ai-video-edit-workflow
description: Five-step AI video-edit pipeline for talking-head/raw footage — transcribe, cut silences, add B-roll, captions, render. Use when editing raw recorded video into a Short/reel.
---
# AI Video Edit Workflow (verified tools in this VM, 2026-12-30)
1. Transcribe: faster-whisper (tools-venv) with word timestamps.
2. Cut silences/fillers: auto-editor 31.11.0 (tools-venv) or ffmpeg silencedetect; keep natural breath, no tail-padding.
3. B-roll: insert matching visual on each spoken claim (motion-broll skill); spoken thing must show.
4. Captions: remotion-captions / subtitles-captions skills; thin professional text, word-timed.
5. Render: ffmpeg 9.1 / Remotion; verify frames + loudness before delivery.
All five steps already available locally — no paid editor needed.
