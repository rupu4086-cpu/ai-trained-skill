# Verification Code Retrieval

## Find the newest matching mail first

- Ask the user which service sent the code and which mailbox should receive it before you search.

- Search Gmail through its connector for that service with a narrow query and sort the results by sent time, newest first.

- Compare sent times and pick only the newest matching message, and ignore older codes from earlier attempts.

- Check every linked mailbox when the user names one mailbox and the newest code is not there, and say which mailboxes you checked.

- Name the sent time of the newest message in plain words before you open it, so the user can confirm it is fresh.

## Tell a number match apart from a code

- Read the message type before you describe it, and treat a Google sign-in prompt that shows a number to match on a phone as a number match, not a code.

- Treat a short numeric code from the service itself as a code only when the message names that service and the code purpose.

- Say plainly which kind you found, and never report a number match as a code the user can type in.

- Never try to recover code digits from a placeholder in a tool result, and never ask the user to paste a code, a password or a phone number in chat.

## Open the fresh mail for the user to read

- Open the newest message in the browser for the user to read, and carry its sent time and sender into the browser task.

- Say once that only the user can read the digits in the browser, and then stop narrating browser steps while the user reads them.

- Wait for the user to confirm they entered the code, and ask for a resend only after a code was actually requested and the fresh mail did not arrive.

- Stop and check the mailbox again when the user says the mail you opened is old, and do not reopen the same old message.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for searching and reading the mailbox that received the code.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to read the code from a push notification or the service app when the mailbox is slow, and use the newest mail only to confirm the sender and time.

- Keep the service name and mailbox in the first message, so a later search does not start from an old thread.
