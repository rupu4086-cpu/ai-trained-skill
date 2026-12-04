# Long Detached Builds

## Start a build that can survive a restart

- Run a build that will take more than an hour as a detached resumable job and write its progress to a log file in the project folder.

- Give the job a DONE marker file that it writes only when every unit is finished and write the expected total unit count beside it before you start.

- Make each unit resumable on its own so a restart continues from the next unfinished unit instead of starting the whole build again.

- Never delete a finished unit when you restart a build and retry only the unit that was killed in place so completed work is never lost.

- Kill orphan processes from an earlier run before you restart so they do not consume memory beside the new run.

- Record the planned total and the per unit cost in time before you start so a later check can compare done units against the plan.

- Never leave a long build running only in a foreground session or only under one supervisor process because a machine restart kills both at once.

## Check the memory budget before a heavy step

- Measure free memory and the peak memory one unit needs before you start a heavy render or a long generation step.

- Run one small unit first and measure its real peak memory and its real time before you commit to the full build.

- Start the full build only when the measured peak fits inside the free memory with room left over and say plainly what you measured when you report the plan.

- Drop the resolution or drop the worker count when the peak does not fit and remeasure before you start again.

- Size each unit so one unit finishes inside the time a run usually survives and never start a unit that needs longer than that window to finish.

- Tell the user when the budget does not fit and offer the smaller resolution or the slower pace instead of starting a build that cannot advance.

## Add an external watchdog before you walk away

- Create the watchdog with cron add as a separate 30 minute check that lives outside the build process so it survives the same restart that kills the build.

- Let the check read the log timestamp and the done unit count and restart the build only when the DONE marker is absent and the build is dead or the log has stopped advancing.

- Let the check restart the supervisor too when the supervisor itself is dead and keep the check running until the DONE marker appears.

- Remove or disable the watchdog after the DONE marker appears so it does not keep restarting a finished job.

- Tell the user when a restart happened and what the check found instead of silently restarting the job again and again.

## Report checked progress only

- Report the done unit count against the total unit count and the time of the last log line every time you report progress.

- Check that the build process is still alive before you say a build is moving.

- Say a build is stalled or idle when no process is alive and the log has not advanced and never call a stale count on track.

- Name the units that are done and the units that remain so a partial build never reads as a finished build.

- Give a time range only from checked throughput and say plainly when the range is uncertain because a queue or a render is still waiting.

- Never give a firm live time for a job that is still running and never claim a job is complete from a single timestamp or a single finished unit.

- Check the assembled result again after the DONE marker appears and confirm its duration or its unit count before you say the job is ready.

## Available connectors

- Use muse.connector_search to find other connectors and muse.skill_search to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with Custom Connectors and MCPs, or build a custom connector.

## Alternatives for better results

- Split a very large build into smaller batches with a DONE marker per batch so one failed batch does not block the rest.

- Run one unit end to end first and measure its real time before you promise a range for the whole build.
