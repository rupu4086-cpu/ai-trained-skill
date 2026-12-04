# Authorized Bug Bounty Testing

## Read the program rules first

- Read the full program policy before you suggest any tool or target URL.

- List the in-scope targets and the out-of-scope items from that policy and check every proposed test against both lists.

- Treat an automated scanner as forbidden for a production target unless the policy text for that exact program explicitly permits it within stated limits.

- Ask the user to confirm the program name, the exact target, and that they are signed in to that program before you give testing steps.

- Stop and recheck the policy when the user switches programs, because a method that was safe for one program can be forbidden by the next program.

## Test manually and lightly

- Guide the user to test from their own system and their own program account, and do not log in or test a live target for them.

- Use only the test accounts the program provides, and never use a real account, real user data, or a real financial transaction.

- Add the identification header the program requires to every request when the program requires one, using the user supplied username as a placeholder value in the example command.

- Test one parameter at a time with a manual browser or proxy check, and verify the result before you move to the next parameter.

- Skip brute force, rate limit testing, order flow abuse, password or setting changes, account locking, privilege escalation, and denial of service testing unless the policy explicitly allows that exact activity.

- Stop testing and report through the program channel at once when testing reaches critical or admin access, and do not explore further.

- Never ask for, repeat, or store a password, one time code, or test credential, and tell the user to change it on the site itself and enable two factor authentication when one appears in chat.

## Report one issue well

- Coach the user to find and verify the issue themselves, and do not hand them a ready made live bug to submit.

- Submit one issue per report with clear reproduction steps, the expected result, the actual result, and a proof of concept.

- Attach screenshots or a video that show the issue without exposing real user data or credentials.

- Report only through the program platform, and never disclose the issue publicly without written consent from the program.

- Check duplicates and known issues in the policy before submission, and say plainly when a finding looks like a duplicate or an out-of-scope item.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [HackerOne](https://hackerone.com) for program policies, scope, and report submission. Carry the program name into the browser task and verify the scope and out-of-scope list there.

- [Bugcrowd](https://bugcrowd.com) for program policies, scope, and report submission. Carry the program name into the browser task and verify the scope and out-of-scope list there.

## Alternatives for better results

- Practise first on a lab platform such as TryHackMe or HackTheBox when the user has no confirmed live finding yet.

- Start with low or medium severity checks that the program accepts, and build to harder checks only after a clean report.

- Ask the user to show the policy text or a screenshot of the scope when the policy is unclear, and wait for that check before giving tool steps.
