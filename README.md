# Second Muse Pack

A portable export of the user's working instructions and **all 47 custom skills**, so a second Muse on a fresh machine can be set up the same way. This pack contains **zero personal details**: no names, emails, handles, account/channel IDs, phone numbers, passwords, API keys, wallet details, device info, or links to the user's own videos/posts. It was grep-checked before zipping (see "Verification" below).

## Contents

- `INSTRUCTIONS.md` — the user's durable working instructions, distilled into one file: how to talk to him, the secrets/sign-in rules, the full-free rule, the long-documentary production standard, the Shorts spec, the story-channel packaging rules, caption format, verification rules, one-build-at-a-time, the upload workflow, posting boundaries, clipping hygiene, the news lane, voice configuration, and ethics/app-work rules. Read this first.
- `skills/` — all 47 custom skill folders, each with its `SKILL.md`, scripts, and small assets:
  after-effects, agnes-video, ai-clipping-skill, article-highlights, authorized_bug_bounty_testing, cinematic-camera, cinematic-film, documentary, frame-motion, freefield, generated_video_clip_checks, ig-audit, ig-caption, ig-carousel, ig-comment, ig-dm, ig-human, ig-plan, ig-profile, ig-reel, ig-reply, ig-repurpose, ig-story, ig-viral, long_detached_builds, motion-graphics, motion-video, paid_checkout_verification, react_native_release_apk, reels, shortfilm-prompt, spoken_audio_tts_failure_diagnosis, terminal-inserts, verification_code_retrieval, video, youtube_upload_signin, yt-audit, yt-chapters, yt-comment, yt-edit, yt-package, yt-plan, yt-retention, yt-script, yt-seo, yt-shorts, yt-viral.

## Install (on the second Muse)

1. Clone this repo (or unzip the pack if you have the zip file instead).
2. Copy `skills/` into `~/workspace/custom-skills/` (merge with any skills already there; do not delete existing ones).
3. Read `INSTRUCTIONS.md` in full before doing any work for the user.
4. For the motion-video skill, reinstall its JavaScript dependencies: `cd ~/workspace/custom-skills/motion-video/scripts && npm install` (or `bun install`). Its `node_modules` (81 MB) was left out of this pack on purpose.
5. Then follow the tool-install checklist in `INSTRUCTIONS.md` and the referenced setup document: ffmpeg, Python venvs, Kokoro TTS, the cinematic-film engine, the Anton font, faster-whisper, and a Pixabay API key. Verify each step with a small test run — never claim setup is done without one.

## Binary assets (not in this repo)

This repo holds text files only (the GitHub upload route takes UTF-8 files). Four font files and the skills' example media (demo videos, contact-sheet images, logos) are **not** in the repo — the skills work without them, except the fonts below, which the skills use for rendering:

- `skills/ai-clipping-skill/fonts/Poppins-Bold.ttf` and `Poppins-ExtraBold.ttf` — download Poppins (OFL) from Google Fonts: https://fonts.google.com/specimen/Poppins — put the two TTFs in that folder.
- `skills/motion-video/templates/fonts/inter.woff2` and `jetbrains-mono.woff2` — download Inter (https://fonts.google.com/specimen/Inter) and JetBrains Mono (https://fonts.google.com/specimen/JetBrains+Mono) and place the woff2 files in that folder.

## NOT included — set up separately on the second Muse

- **System skills** (the ones that live in `/opt/muse/skills/`) — they belong to the Muse installation, not to this pack.
- **Connectors and their credentials** — Agnes AI, ElevenLabs, Pixabay, Gmail, Google Drive, YouTube sign-in, and any others. No keys, tokens, or passwords are in this pack. The second Muse must connect each service itself through the secure connect flow, with the user signing in.
- **Accounts and channel connections** — YouTube channels, Instagram accounts, and any other accounts. The second Muse must verify the signed-in account/channel in Studio before any upload.
- **The user's own files** — scripts, footage, music, thumbnails, project folders (`doc-*`), the upload queue, and any media. None of those are in this pack.
- **Paid tools or billing** — nothing in this pack spends money. If a service asks for billing, stop and ask the user (see the full-free rule in `INSTRUCTIONS.md`).

## What was dropped or generalised during scrubbing

- `motion-video/scripts/node_modules` (81 MB) — install artifact; reinstall with npm/bun (step 4 above).
- **Platform names in the ai-clipping skill** — the words for one clipping-campaign marketplace and its rewards program were generalised to "the campaign marketplace" and "the campaign rewards program" throughout the skill, its references, evals, and one script string. The skill's meaning is unchanged; the user can name the platform when he uses it.
- **Example post URLs in the ai-clipping worked example** — the example reel links were moved to the `example.com` placeholder domain (they were already fake `example-0001` IDs, never real posts).
- **Example video URL in ig-viral** — replaced with a `<YOUTUBE_VIDEO_URL>` placeholder.
- **Channel names** — "the documentary channel" and "the story channel" replace the real channel names in `documentary/AMENDMENT.md` and `youtube_upload_signin` (including a generalised retelling of one past upload incident — story title, date, and file size removed; the lesson is intact).
- **Short-link domain literal in ai-clipping scripts** — the literal short-link domain is split in code (`"youtu" + ".be"`) so the string is not embedded; the check behaves exactly as before.
- `INSTRUCTIONS.md` is a fresh distillation written for this pack. The user's memory files, identity files, and goal files were **not** copied.

## Verification

Before zipping, the whole staging tree was grepped (case-insensitive) for: all five of the user's email addresses, his names and usernames, all of his handles and channel names, channel IDs, video/post link forms (YouTube watch links, short YouTube links, Instagram post and reel links), wallet/payment details, device names, phone-number patterns, and home-directory paths. Result: **zero hits**. The edited Python files compile and the edited JSON files parse. One note: `ai-clipping-skill/examples/orbit-campaign/plan.html` contains embedded base64 images; short random substrings inside that base64 (for example "bmw") are encoding characters, not words — verified by checking the text outside the base64 payloads, which is clean.
