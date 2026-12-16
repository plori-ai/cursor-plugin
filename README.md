# Plori Cursor plugin

Use [Plori](https://plori.ai) in Cursor to search public X and Reddit posts.
Generate speech and images.
Render HTML scenes as MP4 videos.
Check your prepaid balance.

The plugin connects Cursor to 8 tools at `https://api.plori.ai/mcp` through `mcp.json`.
Sign in with OAuth 2.1 or use a Plori API key.
The [bundled skill](skills/plori/SKILL.md) explains how to connect and use the tools.
It matches the [skill served by Plori](https://plori.ai/.well-known/agent-skills/plori/SKILL.md).

## Install

1. In Cursor, open the Marketplace and search for Plori.
2. Install the plugin.
3. Sign in when Cursor asks, on first use of a Plori tool.

To verify the connection for free, ask the agent to show your Plori balance with `get_credits`.
Plori charges your prepaid balance at cost for speech and image generation.

## Add only the MCP server

1. Select [Add to Cursor](https://cursor.com/install-mcp?name=plori&config=eyJ1cmwiOiJodHRwczovL2FwaS5wbG9yaS5haS9tY3AifQ%3D%3D).
2. Cursor prompts you to enable the server, then opens the sign-in.

See the [connection guide](https://plori.ai/mcp) for other MCP clients.
