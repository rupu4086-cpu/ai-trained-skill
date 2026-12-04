# Diagnose a Repeated Voice Synthesis Failure

## Stop repeating the same failed synthesis

- Record the exact error text and the exact input after the first failed synthesis.

- Treat a second failure with the same error and the same input as a signal that the input may be breaking synthesis.

- Stop whole script synthesis and stop scheduling an identical retry after that second identical failure.

## Check intelligibility before the full script

- Synthesize a short test before a long script when the language is not English, the voice is new, or the script uses proper names the voice has not read before.

- Use one or two lines from the script for the test and include the proper names and the hardest words in those lines.

- Listen to the test and compare what you hear with the written words, and transcribe the test when a written check would catch a mishearing more clearly.

- Treat a proper name heard as a different name or a line you cannot follow as a failed test even when synthesis returned no error and produced a file.

- Stop the full script after a failed test and tell the user what was misheard and which voice produced it.

- For a non-verbatim reading, try a respelling, a different voice, or a different synthesis tool, and retest the same lines before you commit to the full script.

- Keep the original wording when the user asked for a verbatim reading, and ask the user for a pronounceable respelling of the breaking token instead of changing it silently.

- Synthesize the whole script only after the test lines are heard correctly, and keep the test apart from the finished file.

## Bisect the script to find the breaking line

- Split the script into two halves and synthesize a short test from each half with /opt/hatch/bin/tts through muse.exec.

- Keep splitting the failing half until one line or one short chunk fails on its own, then test only a short line at a time during bisection.

## Fix the breaking token and retest one line

- Look first in the breaking line for repeated letter laugh tokens, sound effects, repeated punctuation, unusual spellings, and strings that are not ordinary words.

- For a non-verbatim reading, rewrite a suspect token as spaced pronounceable words, retest the single rewritten line, and synthesize the whole script only after the rewritten line succeeds.

- Keep the original wording when the user asked for a verbatim reading, and ask the user for a pronounceable respelling of the breaking token instead of changing it silently.

## Resume scheduled retries only for a transient failure

- Return to the base retry schedule only when no single line fails on its own or when the error changes between attempts.

- Never deliver empty audio or a partial render as a finished file.

## Available connectors

- Use muse.connector_search to find other connectors and muse.skill_search to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with Custom Connectors and MCPs, or build a custom connector.

## Alternatives for better results

- Use a short test line when you compare voices, so caching does not hide which voice was used.
