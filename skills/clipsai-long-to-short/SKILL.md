---
name: clipsai-long-to-short
description: Method reference for turning long spoken videos (podcast/interview/speech) into vertical clips with ClipsAI — transcript-based clip finding + speaker-aware 16:9 to 9:16 reframing. Read before any long-to-short repurposing job.
---
# ClipsAI Long-to-Short (method only, tool NOT installed)
- Repo: ClipsAI/clipsai (MIT; fork sportsman0027/clipsai). Free/local, no per-minute billing.
- Why not installed (checked 2026-12-30): upstream unmaintained since ~Jan 2024, pip install breaks on new Python (pinned Pillow), needs WhisperX + libmagic + Hugging Face token for diarization, GPU ideal.
- Method to reuse with our own stack: word-timestamp transcript (faster-whisper already installed) -> semantic topic boundaries -> clip list -> speaker-tracked vertical crop (ffmpeg). Our `clips` skill covers the workflow; use this only as reference.
