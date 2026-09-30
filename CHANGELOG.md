# Changelog

All notable changes to this plugin will be documented here.

## 1.0.0 — initial release

- Added the `uphex` MCP server pointing at UpHex's hosted Streamable HTTP endpoint (`https://app.uphex.com/api/mcp`), with `"placement": "server"` so Grok Bot (desktop and mobile) dials it through the hosted MCP path.
- Auth uses OAuth 2.1 with UpHex user login (PKCE S256, dynamic client registration at `https://app.uphex.com/oauth/register`). No API key or client ID to configure. Scopes: `mcp:read`, `mcp:write`.
- Added the `uphex` skill with ID-resolution, scope, and launch-confirmation guidance.
- Logo: UpHex's official hexagon mark (vector SVG from the UpHex app assets) on a 192×192 white tile.
