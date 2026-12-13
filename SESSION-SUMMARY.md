# AI Content Engine - Session Summary
**Date:** 2026-12-13

## Goal
Build a unified AI content engine that generates images, videos, captions, music, and final assembly in one pipeline — no CapCut, no external editors, no manual steps.

## Architecture
- **Cursor IDE** — execution layer / MCP orchestrator
- **Director Bot** — brief to script, shot list, prompts
- **Grok Imagine API** — keyframe and character/product stills
- **Veo 3.1 via Gemini API** — image-to-video with dialogue
- **Audio** — native Veo audio / Gemini TTS + Lyria or local library
- **Captioning** — faster-whisper to styled .ass subtitles
- **Final Assembly** — FFmpeg: 2-3s cuts, audio ducking, burned captions to 9:16 MP4

## Rules (AGENT.md)
- No charges, subscription upgrades, or paid API without explicit approval
- 50% quota limit on all services (Cursor, Grok, X, GrokBot)
- Gemini only through Grok, never direct API
- Ollama first for local models; paid subscriptions only when local compute is insufficient
- Prefer free/local options before paid ones
- Never modify files without explicit approval

## Infrastructure
- **Vast.ai account** created with itamarsalamon@gmail.com
- $20 credit loaded (Visa), auto-recharge disabled
- RTX 4090 in California at $0.43/hour selected
- Google Drive sync script for outputs (VastAI-Output folder)
- Delete machines after work to avoid storage charges
- Models re-downloadable from Hugging Face, no need to save

## Key Decisions
- Open models (Flux, Wan) for uncensored, watermark-free output
- Cloud GPU rental over buying hardware (Lenovo is 15 years old, no GPU)
- Break-even vs subscriptions is ~250 clips/month; at 100 clips it's $12-16/month
- Google Photos Picker API for image selection (free, returns images directly)
- iPhone photo picker is Apple system behavior, not a bug

## Repos
- ai-engine-summary (this repo) — session notes
- nail-tech-trainer (LUNULA) — nail tech guidance app
- itamar — TikTok persona (Tamar) with scripts, videos, prompts
