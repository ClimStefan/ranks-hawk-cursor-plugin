# Ranks Hawk — Cursor plugin

Competitor SEO intelligence for Cursor: find keyword opportunities, content gaps, and backlink
targets against the competitors you track in Ranks Hawk.

## Use in Cursor

Clone this repo (or add it via cursor.directory) and open it in Cursor — `.cursor/mcp.json` and
`.cursor/rules/ranks-hawk.mdc` are picked up automatically. Sign in with your Ranks Hawk account
when prompted (OAuth).

## What it does

Ask Cursor for your weekly SEO digest, your next content target, a backlink outreach list, a
content decay audit, or a deep-dive on a named competitor — the bundled rule and skills chain the
right Ranks Hawk tools in the right order and tell you what's worth acting on.

## Data

This plugin calls the Ranks Hawk MCP server at `www.rankshawk.com/api/mcp` on your behalf. All 15
tools are read-only and scoped to your own signed-in Ranks Hawk account — nothing is ever written
back, and no other account's data is reachable. See the
[privacy policy](https://www.rankshawk.com/privacy) for what Ranks Hawk itself collects.
