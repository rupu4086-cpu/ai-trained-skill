# Agnes Video Generator — text to multi-scene AI video via the Agnes AI API

Installed 2026-11-22 at the user's request (github.com/lcy362/agnes-video-generator, MIT).
Source: `~/workspace/agnes-video-generator-source/` · Python venv: `~/workspace/agnes-venv/`

## What it is
A self-hosted Web UI + FastAPI service that turns text into multi-scene videos with narration
and subtitles. The heavy AI work runs on **Agnes AI's cloud API** (LLM scripting, image gen
`agnes-image-2.5-flash`, video gen, image-to-video) — so it runs fine on this GPU-less VM.
Narration uses edge-tts (free, no key). Modes: simple video, creative video, manuscript
(稿件) video, digital anchor, poetry. Subtitles via ffmpeg ASS / moviepy word-level path.

## Verified here (2026-11-22)
- Core deps installed in the venv (fastapi, moviepy, edge_tts, srt import OK). `mishkal` and
  `khatt` were skipped — Arabic-text-only extras that degrade gracefully when absent.
- Server boots and serves: `python server.py` → HTTP 200 on http://127.0.0.1:8765/.
- Install lesson: the home quota was full; freeing regenerable caches (~/.cache/pip, go-build,
  prisma, ms-playwright) and installing with `--no-cache-dir` fixed it.

## The one thing it needs: a FREE Agnes API key — CONNECTED + VERIFIED 2026-11-22
- Issued at https://platform.agnes-ai.com (free account → API Keys). Auth is
  `Authorization: Bearer <key>` against apihub.agnes-ai.com (global site).
- The user's key is held by the `custom.agnes-ai` connector (Secure Vault) — never in chat,
  never in this file. The verified working route is the connector helper
  `~/workspace/custom-connectors/custom.agnes-ai/bin/agnes.py` (see its CONNECTOR.md):
  `models` listed 13 models incl. agnes-video-2.5-flash; `video "<prompt>" <out.mp4> <secs>`
  submits, polls and downloads.
- FIRST SAMPLE VERIFIED 2026-11-22: a 5s 3D Pixar-style village scene (woman at a clay stove,
  banyan tree, sunset) at 1280×720, 24 fps, with real character motion (fire-tending, then
  stirring the pot) and consistent character/scene across frames. Delivered to the user as
  `~/workspace/your_files/agnes-sample-village-scene.mp4`.
- REAL COST IS TIME, not money: the free queue returned 503 `video_queue_full` 7 times before
  accepting, then ~8 min queued + ~3 min rendering — ~17 min for one 5s clip at a busy hour.
  The helper retries submits automatically (10 × 45s). A full 16-min story (~120-190 scenes of
  5s, or fewer at up to 12s per clip) is an overnight-scale job on one key; more free keys
  (AGNES_API_KEY_2, _3...) pool quota if the user creates them.
- App-side limits per key: ~20 shared requests/min; video submissions ~1/min per key.

## Watch out
- edge-tts voice listing hit an SSL verify failure through this VM's proxy at boot (fallback
  catalog used). If narration synthesis fails the same way, fall back to our Kokoro voices for
  narration and use Agnes for scenes only.
- First real API call is the true key test — a 401 means wrong key or wrong site (global vs
  China keys are not interchangeable).
