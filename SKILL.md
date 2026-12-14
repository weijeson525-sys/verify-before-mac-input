# Verify Before Mac Input

## Confirm the foreground app

- Read the current foreground app and window on the Mac before you send any simulated keystrokes or clicks with `device.invoke`.

- Treat a foreground that differs from the intended app as a stop condition and do not type into it.

- Bring the intended app to the foreground and read the foreground again before you continue.

## Verify the value before you submit

- Read back the value sitting in the target field before you press enter or click submit.

- Compare the read back value character for character against the value you meant to enter.

- Stop and correct the field when the read back value differs in any character.

## Recover when the target is uncertain

- Say plainly that the target is uncertain when you cannot read the foreground app or the field value.

- Ask the user one targeted question when they hold the fact that decides the target.

- Report a wrong target submission at once with the app that received the input and the value that was entered.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use a direct API or a saved automation route for the same change when simulated input is not required.

- Take a screenshot of the target window and read it before input when the foreground read is ambiguous.
