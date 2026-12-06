# Muse Gadget Capability Check

## Check the SDK on disk first

- List the gadget SDK tree in the local Muse Gadget SDK checkout before answering any question about board identity, firmware behavior, or device support. The SDK is upstream (Meta Muse Gadget SDK) and is not shipped in this repo; locally it lives at `muse-gadget-mods/sdk/`, beside the `muse-gadget/` section of this repo.

- Read the board definition file for the exact board in hand before naming its chip, buttons, or flashing route, and treat the flasher output and the board file as primary evidence over a product listing or a remembered board name.

- Search the community device skills under the SDK checkout's `skills/` folder for the device or brand before saying a device is supported or unsupported.

- Report a capability as absent only after that search comes back empty, and name the search you ran so the user can see the basis.

- Label any device skill you find as untested until it has actually run, and run it only on the user's go with a read-back and, for audio or controls, a listen or state check.

## Separate the control routes

- Distinguish three routes before recommending one, the gadget SDK skill, Apple Home through HomeKit on the user's iPhone, and a hub or gateway the device itself requires.

- Check hardware generation and transport before naming a hub fix, because a hub from one generation cannot drive devices from another and Bluetooth only devices need their own gateway path.

- Treat a virtual machine on the agent side as unable to reach devices on the home local network unless a verified bridge exists in the SDK or in a live probe, and never claim a tunnel or bridge exists without reading it in the source.

- State which route you verified, which route you did not check, and what remains unverified, instead of blending them into one capability claim.

## Verify firmware and avatar claims in the source

- Read the firmware or SDK source for button mapping before telling the user which button talks, sleeps, or powers off, and correct the mapping from the source when the user's on-device report conflicts with your earlier statement.

- Distinguish a temporary picture overlay on the gadget screen from a synced avatar change before claiming an avatar update, and say plainly that an overlay clears on tap or talk.

- Check the avatar sync conditions in the source, including link connection state and retry timing, before calling a sync failure a build defect.

- Present platform limits found in the source, such as a static synced image with no mouth or gesture animation, as platform limits rather than faults to fix.

## Present the result

- Lead with what the disk check found, naming the board file or skill folder you read, then give the recommendation that follows from it.

- Correct an earlier wrong capability claim in one plain sentence, save the correction to memory the same turn, and do not repeat the corrected claim later in the session.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user for the exact on-device symptom or a screenshot of the flasher or app state when the disk evidence and the device report disagree, and trust the device report as the lead to investigate.

- Run a harmless live read through the verified route before any control change, so a reachable state proves the route before you rely on it.
