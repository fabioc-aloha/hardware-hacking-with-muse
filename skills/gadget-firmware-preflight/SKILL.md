# Muse Gadget Firmware Preflight

## Build the checklist from the change

- List every feature the build is meant to change before you build it, and turn each one into a check you can pass or fail from the source, the build log, or the built binary.

- Add a check for every feature the build touches even when the change looks small, because a small change can drop a fragment the device needs.

- Treat a feature as untested until a check proves it, and never call a build ready on the strength of a clean compile alone.

- Keep the checklist with the build version it belongs to, so a later build does not reuse a pass from an earlier one.

## Verify the binary and its assets before handoff

- Search the built binary for the voice fragment when the build is meant to carry voice, and read the build log to confirm the fragment was included rather than left out.

- Check that an asset pack loads and that its epoch or version changes after a rebuild, and compare the pack size against the free memory the build log reports before you hand the build over.

- Read the source for the clock handler the build depends on, confirm the handler is present in the built binary, and read the device log for a set time before you call the clock fixed.

- Read the source for the idle timer and confirm a touch resets it, so the panel does not darken while the user is still using it.

- Search the built binary for the reset command when the build is meant to carry one, because a command that is linked out will fail silently on the device.

- Fetch the file the user will actually download and compare its bytes with the file you built, and bump the version query on the manifest when the bytes change so a cached copy cannot stand in for the new build.

- Distinguish a service-side sync failure from a build defect, and do not rebuild firmware to fix a sync state the service reports as unavailable.

## Name the edition and the version once

- Write one version string for the build and use that same string in the filename, the manifest, and the message you send the user.

- Name the edition in the filename and in the message, such as Standard or Freddy clips, so the user cannot flash one edition while expecting the other.

- Ask the user which edition they flashed when a report conflicts with the build you sent, and do not diagnose the wrong edition as a defect in the right one.

- Keep the settings for one edition separate from the settings for the other, and say which edition a setting belongs to when you report it.

## Report what is verified and what is not

- Report the preflight as a short list of passed checks, failed checks, and checks that still need the device, and name the source for each pass.

- Hand the build over only when every check that can run on disk has passed, and say plainly which checks still need a flash and a device log.

- Tell the user the exact on-device step to run for each check that still needs the device, and ask for the log line or the screen result rather than a general report that it works.

- Record a failed preflight check in the same turn, with the build version and the check that failed, so the next build starts from the failure rather than from a fresh guess.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user for the exact on-device symptom and the console or log lines around it when a disk check and a device report disagree, and trust the device report as the lead to investigate.

- Run the systematic debugging method when a preflight check fails in a way you do not understand, rather than shipping another build with a different guess.

- Use the gadget capability check when the question is whether the board or a connected device can do something at all, and use this preflight when the question is whether this build carries the feature it claims to carry.
