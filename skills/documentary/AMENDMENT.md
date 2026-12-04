# Local amendment — Documentary skill (installed 2026-11-26)

Base skill: `SKILL.md` (Claude Code skill "documentary", prompts-only blueprint
generator). Read it alongside this note.

## Free-tool mapping for this workspace (FULL-FREE rule stands)

The base skill recommends paid models. Do NOT use them here — map each step to
the free pipeline already in use:

- **Asset stills** → Pixabay API (real licence-checked photos) first; Agnes AI
  free image/video for missing shots. No Nano Banana / GPT Image.
- **Video blocks** → the skill assumes 30s Seedance blocks. Our routes max out
  at 8s (Flow Veo 3.1 Lite) / 12s (Agnes): split each 30s block into
  consecutive clips at the block's SEQUENCE timecodes, same references and
  same style suffix in every clip (the skill already describes this fallback
  for Kling/Veo — use it as the default here).
  **FLOW IS EXCLUDED (user, 2026-11-26): Google Flow is ONLY for the story channel's cartoon story — never use Flow for documentaries or anything else.**
  For documentaries, video comes from Pixabay real footage + Agnes + the
  cinematic-film code renders, never Flow.
- **Narration** → Kokoro local TTS (bm_george for documentaries), never
  ElevenLabs/SeedAudio (paid). Voice card direction still applies.
- **Edit** → ffmpeg assembly per the documentary channel's pipeline
  (cinematic-film skill); SRT as a separate track, never burned.

## What to keep from the skill

- The planning discipline: minute-by-minute timeline, style-suffix lock
  (verbatim in every prompt), asset registry with word-for-word character
  descriptors, curiosity loops, clock-time overlays.
- The output template (case file → scene table → asset registry → scene
  packs → narration master → edit checklist).

## What NOT to adopt

- The 30s-block economics (Seedance) — our blocks are 8–12s clips.
- Any paid model recommendation. If the skill text names one, treat it as
  "use the free mapped equivalent above".
