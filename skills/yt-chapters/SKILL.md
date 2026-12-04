---
name: yt-chapters
description: >-
  Write YouTube chapters from a transcript, validated against YouTube's own
  rules so they actually render. Use for "add chapters", "timestamps",
  "break this video into sections".
---

# yt-chapters

```bash
python3 chapters.py transcript.srt --target 8
```

## The rules, which are not optional

A chapter list that breaks any of these silently does not become chapters at all - the block just
sits in the description doing nothing:

- The first entry must be **00:00**.
- There must be **at least three**.
- Each must be **at least 10 seconds** long.

The tool checks all three and tells you when a list is invalid rather than letting you paste it.

## Retitle every line

`chapters.py` finds the BOUNDARIES well - it scores the pauses you actually took by how much the
vocabulary shifts across them. The titles it emits are the topic words, and they are a draft. A
chapter called "Thumbnails Titles Packaging" is a placeholder. Rewrite each one as the promise of
that section, in the user's voice, three to five words.

Chapters are also a retention diagnostic: if a section cannot be named in five words, it is two
sections or it is filler.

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
