# Freefield — open-source Higgsfield-style studio on ComfyUI

Installed 2026-11-22 at the user's request (from an Instagram reel by amanarya.ai).
Source: https://github.com/neuregex/freefield (MIT, by neuregex/Sammir Femat), cloned to `~/workspace/freefield-source/`.

## What it is
A studio (web UI + CLI) of **120 apps** — image, video, VFX and audio — where every app is one
folder holding a ComfyUI workflow (`apps/<id>/app.json` + `workflow.api.json`) and every model is
open weights downloaded from Hugging Face. Verified here 2026-11-22: `npm run validate` →
"120 apps (119 ready, 1 draft) · 0 errors · 0 warnings"; `npm run apps` lists all apps.
Real GPU-made example outputs ship in the repo at `web/examples/<app>/full.mp4` (+ `card.mp4`).

## HARD LIMIT — read before promising any generation
Generation needs an **NVIDIA GPU with 24 GB+ VRAM** (CUDA 13). This VM has NO GPU (~8 GB RAM,
shared CPU), and the user's PC has no such card either. The Freefield code/CLI/studio install and
validate fine here, but **no model app can generate on this machine**. The only model-free apps
are `smoke` (solid-colour image) and `smoke-invert` (image invert) — pipeline tests, not video.
Never claim a Freefield video was generated here unless a GPU backend below actually ran it.

## Ways to actually generate (all need the user's own account/decision)
1. **Modal** (pay-per-second GPU, scales to zero): needs Node 22.6+ (have v24), Python, a Modal
   account + login, `python tools/setup_token.py`, a Hugging Face token secret, model packs
   downloaded to the `freefield-models` volume, `modal deploy infra/modal_app.py`, then
   `npm run serve` (studio on http://127.0.0.1:3000) or `npm run app -- <app-id> --set ...`.
2. **RunPod / Vast.ai one-click template**: rent a 24 GB+ GPU by the hour, 60 GB volume; the
   studio prints a passcode link; models (default packs 22.9 GB) download inside the studio.
   Terminate/destroy the instance when done or billing continues.
3. **Own GPU PC** (Windows, NVIDIA 24 GB+): one-line PowerShell installer in the README
   (`start.ps1`); Docker-based. Not possible on the user's current PC.

## Useful commands (run in ~/workspace/freefield-source)
- `npm run validate` — manifest check (0 errors expected)
- `npm run apps` — list all 120 apps with status/type
- `npm run app -- <app-id> ...` — run an app via the configured backend (.env COMFY_BASE_URL)
- `python tools/doctor.py` — Modal route preflight

## Notes
- `.env` needs FREEFIELD_MODAL_PROFILE, COMFY_BASE_URL, FREEFIELD_TOKEN (written by setup_token.py).
- Some models are licence-gated on Hugging Face (e.g. FLUX) — the studio's Models panel names
  the licence to accept and takes the user's HF token; never invent or share tokens.
- Default model packs are ~22.9 GB — do not download packs onto this VM (no GPU to use them).
