# YouTube Upload Sign-In and Posting

## Verify the target account first

- Ask the user to name the exact YouTube account and channel before you open Studio.

- Open YouTube Studio in the browser and read the signed-in account and channel name from the page before you upload anything.

- Stop and switch accounts in the browser when the signed-in channel is not the target channel.

- Treat a signed-in wrong account as a blocker, not as a detail to fix after the upload.

## Sign in without taking secrets in chat

- Let the user enter the password, the phone number and any one-time code in the browser secure flow.

- Never ask the user to paste a password, a one-time code or a full phone number in chat.

- Read the sign-in screen as shown and tell the user only the option Google actually offers, such as a code by text message or a code by email.

- Never promise a code by email or by text until the screen offers that option.

- Check the current login state before you ask for a resend, and ask for a resend only after a code was actually requested.

- Tell the user plainly when a code was never sent because a required field is still empty.

## Plan the render before you promise a time

- Count a 10 to 15 minute film at 1080p as five to six hours of render time on this machine before you plan the day.

- Run only one film build at a time and start the next build only after the current render finishes.

- Never give the user a firm live time for a film that is still rendering.

- Report checked progress instead of a time promise and name the step that is running and the steps that remain.

- Give an honest range only when the render state supports one and say plainly when the range is uncertain.

- Keep films at 1080p and gain speed from back to back builds rather than from a lower resolution.

- Deliver captions as a separate SRT track and do not burn captions into the film.

## Verify the film is complete before you claim it is ready

- Count the rendered parts against the total planned parts before you say a film is ready.

- Name the parts that are done and the parts that are still rendering or missing, so a partial render never reads as a finished film.

- Measure the assembled file duration and compare it with the planned duration before you claim the film is complete.

- Treat a single finished part or a single file timestamp as progress only, never as proof that the whole film is done.

- Check the assembled file again after joining and encoding, and confirm its duration before you queue the upload or promise a slot.

- Report the part count and the duration you checked when you say the film is ready, so the claim can be traced to the check.

## Disclose the upload file before you upload it

- Measure the actual file with ffprobe through `muse.exec` before you upload it and record its width, height, duration and file size.

- Tell the user those checked values in plain words before you queue the upload, and name the channel the file is going to.

- Never upload a 720p file to the story channel. Upload story-channel films only in 4K, and upscale a 720p source to 4K with Lanczos before you upload it.

- Say plainly when shrinking a file to fit the browser uploader will soften the picture, and never say the quality will not change when it will.

- Name the size limit as the browser uploader limit of about 130,000,000 bytes, not as a YouTube limit, and say YouTube itself accepts far larger files.

- Offer the user the original full quality file as an alternative when shrinking would soften the picture, such as uploading the original from the phone.

- Wait for the user to confirm the disclosed resolution, size and quality trade off before you queue the upload or change its visibility.

## Upload and verify

- Queue the upload only after the completeness check in the section above passes.

- Carry the exact approved file, title, description and visibility into the browser task.

- Wait for processing to finish and read the video back after publication.

- Return the live link and name the channel it went to, or name the step that failed and why.

- Never retry an upload automatically when the result is uncertain, and check whether the first attempt already published.

## Available connectors

- Use muse.connector_search to find other connectors and muse.skill_search to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with Custom Connectors and MCPs, or build a custom connector.

## Alternatives for better results

- Keep the upload file ready and compressed before you start sign-in, so a slow login does not leave a large upload waiting.

- Ask the user to stay near the browser during sign-in, so a code or prompt can be entered at once instead of after a delay.
