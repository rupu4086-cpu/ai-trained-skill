# Verify generated video clips before assembly

## Check each clip for integrity

- Request the expected duration and frame count for every scene before you check any clip, and keep that list beside the clip files.

- Measure each clip with ffprobe through `muse.exec` and record duration, frame count, frame rate, width and height, and compare each value with the expected value for that scene.

- Treat a clip as truncated when its duration or frame count falls materially short of the expected value, and treat a clip that will not probe or play as corrupt.

- Extract stills near the start, middle and end of each clip and look at them, and reject a clip whose subject, framing or motion does not match its scene.

- Quarantine every truncated or corrupt clip in a separate list and never assemble it silently.

## Scan every corner for marks

- Read stills from all four corners of every clip and look for provider text, logos, sparkle marks and any other baked in mark.

- Check the bottom right corner with extra care because Veo text and similar provider marks appear there, and check the opening scenes first because a mark there is seen first.

- Treat a clip as unclean when any corner mark remains after a delogo pass, and repeat the scan after the pass instead of trusting the first pass.

- Never claim a film is clean or watermark free until every scene has passed this scan, and name the checked scene count against the total when you report the result.

## Decide whether to regenerate or freeze extend

- Regenerate a truncated, corrupt or unclean clip when time and free quota allow, and check the replacement with the same integrity and corner checks.

- Use a freeze extended still only when regeneration is not possible, and prefer it for a short middle line rather than an opening scene.

- Tell the user before assembly which lines use a freeze extended still, how many seconds each one covers, and why regeneration was not used.

- Never present a freeze extended line as newly generated motion, and never hide its seconds inside the total film duration.

## Report checked counts before assembly

- Report the number of clips checked, the number passed, the number quarantined and the number freeze extended, each against the total scene count.

- Name the quarantined and freeze extended scene numbers in the report so a partial or patched film never reads as a complete clean film.

- Assemble only after every scene has a passed clip or a disclosed freeze extended still, and check the assembled duration against the planned duration.

- Keep the quarantine list with the project so a later rebuild can regenerate exactly the scenes that failed.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Regenerate the opening scenes first when many clips fail, because the opening carries the most viewer attention.

- Run the integrity check in small batches during a long build instead of waiting until all scenes are done.

- Keep a second provider as a fallback for a scene that fails twice on the first provider, and check its clips with the same method.
