---
name: yt-retention
description: >-
  Read a YouTube Studio audience-retention export and find where viewers
  actually leave, then say what to change. Use for "why do people stop
  watching", "my retention is bad", a pasted retention chart or CSV, or "fix
  my pacing".
---

# yt-retention

The retention graph is the only honest feedback YouTube gives you. Almost nobody exports it.

```bash
python3 retention.py retention.csv --duration 600
python3 retention.py retention.csv --transcript transcript.srt
```

Getting the file: Studio -> a video -> Analytics -> Engagement -> the audience-retention chart ->
the download icon -> "Audience retention".

## Three different problems

- **HOOK LEAK** - what is lost in the first 30 seconds. Under 25% is healthy. This is always the
  first thing to fix and it is always the first fifteen seconds of script, never the edit.
- **CLIFFS** - single steep drops. A cliff is a moment: a topic change with no signposting, a
  sponsor read, a long setup. With `--transcript` the tool prints what was being said there, which
  is what makes the report actionable instead of interesting.
- **SLIDE** - the steady bleed across the middle. A flat slide is pacing. The fix is cutting, not
  rewriting.

## What to hand back

Name the single biggest leak and one change for it. Not a list of five. Then, only if asked, the
rest. And if the hook leak is healthy and the slide is flat, say the video is fine and the problem
is packaging - send them to `/yt-package`.

## The gate

Nothing here publishes. This skill writes and you publish. Every output ends in a block the user
copies, and the last line of every run is the question: **ship it, or change it?**

---

## Muse adaptation note (added on install, 2026-11-01 — original skill above is unchanged)

- This skill is installed as `~/workspace/custom-skills/yt-*/` (trigger: "yt-script", "YouTube script", "advanced script writer"). The full source repo is kept separately at `~/workspace/youtube-agent-skill-source/`; do not overwrite the existing `ig-*` skills or the `~/workspace/reel-studio-kit/` project.
- In Muse, do NOT assume an ElevenLabs/OpenAI key or a YouTube login: no such key has been provided or stored for this user. Use Muse's built-in TTS or the user's own recording for voice, and local tools for captions, unless the user explicitly provides a key through the secure flow.
- Default script language for this user is Hinglish unless English is explicitly asked for; for The World Explained documentaries, English was explicitly confirmed.
- Nothing is published to YouTube by this skill; the user uploads. Never ask for a YouTube password or log in on the user's behalf.
- Voice profile: `~/workspace/youtube/voice.md` is a blank template for the user to fill; until then, infer voice from the user's confirmed style (direct, concrete, no greeting-led hooks, list-style captions) and do not invent claims, numbers, or sources.
