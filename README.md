# @pipeworx/entsog-gas

European gas transmission network data from the ENTSOG Transparency Platform: find an entry or exit point by name or country, then read its daily physical flow (or allocation, nomination, capacity) for a date range, with unit and direction.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 2054+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `entsog_search_points(query?, country?, direction?, has_data_only?, limit?)` -- find entry/exit points (interconnection points, terminals, storage, production) by name, operator or country. Returns point key, operator key, direction, country and whether the point publishes data. "Europipe" and "Norsea" match the publisher's terminal codes (EPT, NPT).
- `entsog_gas_flow(point, from, to?, indicator?, operator_key?, direction?)` -- daily series for a point and gas-day range. One series per operator and direction, each day with the publisher's unit (kWh/d), a GWh/d value and the provisional/confirmed status. Errors (never an empty success) when nothing is published for the range.

## Auth

Keyless.

## Data sources

- ENTSOG (European Network of Transmission System Operators for Gas), Transparency Platform: point directory and operational data.

A gas day runs 06:00 to 06:00 CET and is labelled by its start date. Each operator reports its own side of a point, so one physical location appears as several series (for example both German operators and the Dutch operator at Emden). Values start provisional and become confirmed later. Some points are listed in the directory but publish no data for a given indicator or day (the Norwegian operator's Dornum and Emden points, and the Emden NPT points, returned nothing on 2026-11-24); the tool says so and lists the points that did report.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "entsog-gas": {
      "url": "https://gateway.pipeworx.io/entsog-gas/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/entsog-gas/mcp` returns the tools in the table
above **plus the shared Pipeworx meta-tools** — `ask_pipeworx`,
`discover_tools`, `search_within`, `remember`/`recall` and the rest of the
gateway-wide set. So the tool count you see is larger than this table: a
single-pack endpoint currently lists roughly 30 shared tools alongside the
pack's own. The connection's `initialize` response states its exact scope, and
is the authoritative answer for a given day.

This is deliberate, not multiplexing by accident. The meta-tools are what let a
scoped connection answer a question this pack does not cover — via
`ask_pipeworx`, which routes across the whole catalog — without you adding a
second MCP server. There is currently no way to mount a pack endpoint without
them; if the extra schemas cost you more context than the routing is worth,
connect to the full gateway once rather than to several pack endpoints.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 2054+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one.

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/entsog_search_points \
  -H 'Content-Type: application/json' \
  -d '{"query":"Dornum"}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/entsog_search_points`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-entsog-gas` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/entsog-gas/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "entsog-gas": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-entsog-gas"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Entsog Gas data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
