# Loftsize MCP server

Plan a DIY loft bed for your room and ceiling: headroom, clearance, checks, a 3D plan link.

Remote MCP server, Streamable HTTP, **no sign-in**: `https://loftsize.com/mcp`. Official MCP Registry name: `com.loftsize/loftsize`. Docs: https://loftsize.com/agents

## Tools

- `plan_loft_bed`: Use this when someone wants to build a loft bed, or asks whether one fits their ceiling, how high it can be, or whether a desk, sofa or storage fits under it. Give the ceiling height, optionally the room size, the mattress and what goes underneath, in inches or centimetres. Returns the plan's heights (mattress top, sit-up headroom, clearance underneath, guard top), the floor it takes with the ladder, each check (headroom, underneath, mattress and guard, fits the room, ladder landing, bracing) as pass, tight or fail with one-tap fixes and their links, notes, the safety lines, the size of the cut list, a link that opens the plan in 3D (free) and the Builder's pack order link ($12 or 12 €). Do not use for bunk beds, ready-made beds or load ratings. Free.
- `list_loft_bed_example_plans`: Use this when someone wants to browse example DIY loft bed plans before giving their own room: twin, full and queen (US) or 90 to 160 cm (Germany, Italy), each with a desk, sofa or storage underneath. Returns each example with its mattress, what goes underneath, the ceiling heights it is shown at, whether every check passes at each, and a link to its page. Do not use to size a bed for a specific room (use plan_loft_bed). Free.

## Connect

- **Claude** (web, desktop, mobile): Settings › Connectors › Add custom connector › `https://loftsize.com/mcp?src=site`
- **Claude Code**: `claude mcp add --transport http loftsize https://loftsize.com/mcp`, or as a plugin: `/plugin marketplace add angelocastellani/loftsize-mcp` then `/plugin install loftsize@loftsize-mcp`
- **Gemini CLI**: `gemini extensions install https://github.com/angelocastellani/loftsize-mcp`
- **Cursor**: [Add to Cursor](https://cursor.com/en/install-mcp?name=loftsize&config=eyJ1cmwiOiJodHRwczovL2xvZnRzaXplLmNvbS9tY3A/c3JjPWN1cnNvciJ9)
- **VS Code**: [Install in VS Code](https://insiders.vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522loftsize%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Floftsize.com%252Fmcp%253Fsrc%253Dvscode%2522%257D)
- **ChatGPT**: Settings › Apps › Advanced settings › Developer mode › Create app › `https://loftsize.com/mcp?src=chatgpt`
- **Any agent with skills**: `npx skills add angelocastellani/loftsize-mcp` (skill `loft-bed-plans`)
- **No MCP?** POST JSON to `https://loftsize.com/agent-api/v1/<tool>` ([OpenAPI](https://loftsize.com/agent-api/v1/openapi.json)).

## Privacy and support

The server logs each call (time, tool, the client app's name, a daily hash of the network address) to count use; it does not keep what you ask. Privacy: https://loftsize.com/privacy · Support: hello@loftsize.com · Run by Shoshin Labs.

This repo holds only the manifests and docs that let agents install the hosted server; the service itself runs at https://loftsize.com.
