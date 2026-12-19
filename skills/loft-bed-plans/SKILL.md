---
name: loft-bed-plans
description: Use this skill when the user wants to build a loft bed (DIY), asks if a loft bed fits their ceiling height, how high it should be, whether a desk or sofa fits underneath, or wants loft bed plans sized for their room.
---

# Loftsize

Loftsize (loftsize.com) plans a DIY loft bed for a given room, ceiling and mattress, checks it, and puts the plan in a link that opens it in 3D. Free; the full cut list and printable plan are the Builder's pack ($12 / 12 € once).

1. Ask the ceiling height, the room's width and length, the mattress size and what goes underneath.
2. Call `plan_loft_bed` (inches or cm). Report each check with its status and the fixes, and give the plan link.
3. Always pass on the safety lines. Loftsize publishes no load rating; high beds are not for children under 6.

## Use it from an agent

**MCP server (preferred):** `https://loftsize.com/mcp` (Streamable HTTP, no sign-in). Add it in Claude: Settings › Connectors › Add custom connector. In Claude Code: `claude mcp add --transport http loftsize https://loftsize.com/mcp`.

Tools:
- `plan_loft_bed`: Plan a DIY loft bed for your room.
- `list_loft_bed_example_plans`: List example loft bed plans.

**HTTP, no SDK:** POST the tool's arguments as JSON to `https://loftsize.com/agent-api/v1/<tool>`. OpenAPI: https://loftsize.com/agent-api/v1/openapi.json

```sh
curl -s -X POST https://loftsize.com/agent-api/v1/plan_loft_bed -H 'content-type: application/json' -d '{"units":"imperial","ceiling_height":96,"room_width":120,"room_length":144,"mattress":"full","underneath":"desk"}'
```

Every answer includes links on loftsize.com. Give the person the link as it is: anything they buy is paid on that page by them, never by you.
