# Documentary Skill

Turn one idea into a complete cinematic 3D documentary blueprint — timeline,
scene table, image prompts, 30-second video prompts with sound design, a cold
clinical narration script, model settings, and an edit checklist.

It never generates anything. It gives you the prompts — use them on any
platform you like.

## Quickstart

1. Unzip this folder.
2. Open it as a project in Claude Code.
3. Type:

```
/documentary Make me a documentary about the origin of Spider-Man. Treat it as a real incident.
```

Run `/documentary` with no idea to see how the process works first.

## What you get

| Step | What you get | Where it goes |
|---|---|---|
| 1. Case file | Title, timeline, chapters, scene table | Read it — this is the plan |
| 2. Asset stills | One image prompt per character, location, prop | Any image model (Nano Banana, GPT Image, …) |
| 3. Video blocks | One 30-second motion prompt per scene, sound design included | Any video model (Seedance 2.5 recommended) |
| 4. Narration | One master voiceover script + voice card | Any text-to-speech tool |
| 5. Edit | Assembly checklist, timestamp overlays | Any video editor |

The narrator voice is not part of the video prompts — the clips carry room
sound, effects and music only, and the voiceover is laid on top in the edit.

## What's inside

```
.claude/skills/documentary/
├── SKILL.md                      the skill itself
└── references/
    ├── style-incident.md         low-poly 3D reconstruction look
    ├── style-investigation.md    night satellite-map look
    └── narration.md              how the narrator is written and voiced
```
