# Installing the Ordinex MCP server (for AI coding agents)

Ordinex is a **remote** MCP server. There is nothing to clone, build or run locally:
add one entry to the MCP settings that points at the server URL.

- Server URL: `https://mcp.ordinexdata.com/mcp`
- Transport: Streamable HTTP
- Auth: a free API key sent as `Authorization: Bearer <key>`

## Steps

1. Ask the user for their Ordinex API key. If they have none, tell them to get one for free at
   <https://mcp.ordinexdata.com/signup> (email sign-in link, no password, no payment). The key
   starts with `dmcp_` and is shown once on their dashboard. Never invent a key.
2. Add this server to the MCP settings file (for Cline: `cline_mcp_settings.json`), keeping any
   servers that are already there:

```json
{
  "mcpServers": {
    "ordinex": {
      "type": "streamableHttp",
      "url": "https://mcp.ordinexdata.com/mcp",
      "headers": { "Authorization": "Bearer dmcp_..." }
    }
  }
}
```

3. Check the connection by calling a tool, for example `get_commodity_prices` with
   `{ "series": "henry_hub" }`. A result with `source` and `as_of` means it works. A
   401 error means the key is missing or wrong.

## Notes

- Free beta: 500 tool calls per day and 30 per minute per key.
- All tools are read-only. Data: European imbalance prices (ENTSO-E), European gas storage
  (GIE AGSI+), ERCOT power prices, EIA gas/oil prices and US gas storage, and SEC-based
  financials, scores, insider trades and 8-K events for ~4,300 US companies.
- Clients that support OAuth for remote servers (Claude, Claude Code) can connect without a
  key: the server asks the user to sign in with their email.
