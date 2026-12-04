---
name: yt-seo
description: >-
  Write the description, tags and search-facing text for a YouTube video,
  aimed at the query a real person types. Use for "write my description",
  "tags", "SEO", "help this video get found", "nobody is finding this".
---

# yt-seo

Search is a smaller lever than packaging and a bigger one than people think for evergreen videos.
For a video aimed at the subscriber feed, say so and spend the effort on `/yt-package` instead.

## Before you write

1. Read `~/.claude/youtube/voice.md` if it exists. That is the user's voice profile: how they talk
   on camera, the words they never use, who they are talking to, what they will not claim. If it
   does not exist, ask for **three of their own videos**, read or transcribe them, infer the voice,
   and write the file. A script in the wrong voice is worse than no script, because they have to
   read it out loud.
2. Never invent a number, a result or a source. If a figure would strengthen it and you do not have
   one, ask for it or write the line without it.

## The description

- **The first two lines are the only ones anyone reads.** They show above "...more" and they are
  the search snippet. Say what the video gives them, in the words they would have typed.
- Then the link or the resource, if there is one, so it is above the fold.
- Then chapters (`/yt-chapters` writes them).
- Then the long version: what is covered, who it is for, what it assumes.

## Tags, honestly

Tags are a weak signal and YouTube has said so. Use them for disambiguation - spellings, the tool
names, the abbreviations people actually type - and stop. Fifteen is plenty. A wall of tags is not
a strategy and stuffing unrelated ones is against the terms.

## The query test

Before handing anything over, write the three search queries this video should win, and check the
title and first two description lines contain the words in those queries. If they do not, the
problem is the title, not the description.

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
