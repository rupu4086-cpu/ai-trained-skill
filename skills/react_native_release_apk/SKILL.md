# React Native Release APK Build

## When this correction applies

- Apply this correction alongside [App Creation](/opt/muse/skills/app-creation/SKILL.md) whenever you build a React Native Android app through GitHub Actions.

- Use this correction when a workflow run fails, when the user asks for an APK, or when you change the build workflow, the Gradle settings, or the app resources.

- Do not use this correction for a web deploy or a Muse artifact, and use App Creation alone for those.

## Preflight before the first run

- Read the workflow file and the action docs for every setup step before the first run, and confirm each input name and value matches the action version you use.

- Check the Android SDK setup inputs, the build tools, the NDK version, and the CMake version against the project, and fix a wrong input before pushing.

- Install every build dependency the workflow needs in the workflow itself, such as Pillow for a launcher icon step, and do not assume the runner image already has it.

- Check every drawable and resource reference, and use a solid shape or a real drawable where a colour value cannot serve as a drawable, before the resource linking step runs.

- Set the Gradle Java heap high enough for the project, and check the current heap setting against the project size before you change it.

- Check every Gradle setting against the React Native version in use, and remove a setting the version no longer supports after you confirm it in the version docs.

- Check that every required package is installed, such as the Metro config package for the React Native version in use, and install a missing one before the build step runs.

- Confirm push access to the target repository before you start the build loop, and keep the GitHub App access on every repository the build needs.

- Run a local build or lint check where the machine can run it, and report plainly when local resources cannot run it instead of treating a pushed run as the first check.

## Build release and verify the bundle

- Build a release APK for delivery, and do not deliver a debug APK as the finished app, because a debug APK can miss the JavaScript bundle and fail to load on the device.

- Open the built APK and confirm the JavaScript bundle is inside it before you send the link, and check the bundle name the project uses.

- Tell the user to uninstall an older debug APK before installing the release APK, and list what is still missing, such as keys the user has not supplied, instead of calling the app finished.

- Read the run log after a failure, fix every error the log names, and rerun only after the preflight checks above pass again, instead of pushing one fix per run and waiting for the next error.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [GitHub Actions documentation](https://docs.github.com/en/actions/) for workflow syntax and action inputs. Carry the action name and version into the docs and verify each input name and default there.

## Alternatives for better results

- Build locally when the machine has enough memory and the SDK, and use GitHub Actions only when a local build cannot run.

- Ask the user to confirm the package name, the app name, and whether a release or a debug build is wanted before the first run.

- Keep one workflow for the release build and reuse it for later builds instead of writing a new workflow each time.
