---
name: yt-shorts
description: >-
  Find the Shorts hiding inside a long video and write them, using the
  transcript to pick self-contained moments. Use for "cut this into shorts",
  "clip this", "repurpose this video", "what should I clip".
---

# yt-shorts

A Short cut out of a long video is not a clip of the best moment. It is a moment that **survives
without the video around it**, which is a much smaller set.

## Picking

Read the transcript and find spans of 20-55 seconds where all three are true:

1. It opens on a complete thought. If the first sentence needs the previous minute, it is not a Short.
2. There is a turn in it - a claim, then something that complicates or proves it.
3. It ends on a line, not a trail-off.

Rank the candidates and show the user the top five with their timecodes and first line, so they can
reject one without reading the whole transcript.

## Writing each one

- **A NEW first line.** The long video's line assumes context this viewer does not have. Write the
  replacement and run it through `../yt-script/hookscore.py`.
- **On-screen text for the first two seconds**, different words from the spoken line.
- **A loop point**: what the last line sets up so the first line answers it.
- Vertical framing note - what gets cropped out of a 16:9 frame and whether that matters.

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
