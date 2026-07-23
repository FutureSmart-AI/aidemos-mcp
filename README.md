# FutureSmart AI Demos — MCP Server

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.aidemos%2Fcatalogue-blue)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.aidemos/catalogue)

A public, **read-only** [Model Context Protocol](https://modelcontextprotocol.io) server that gives any
AI agent structured, **evidence-backed** access to the [FutureSmart AI Demos](https://aidemos.com)
catalogue: AI-tool reviews, rankings ("best X for Y"), how-to use cases, head-to-head comparisons,
and toolkits.

Every ranking is backed by a queryable **evidence graph** — real observation cells
(tool × test-scenario × criterion → verdict, score, researcher note, and the actual input/output
screenshots that prove it). Agents don't just get opinions; they get the ground truth behind them.

- **Endpoint:** `https://mcp.aidemos.com/mcp`
- **Transport:** Streamable HTTP (JSON-RPC 2.0)
- **Auth:** none — all data is already-public catalogue content
- **Registry:** [`com.aidemos/catalogue`](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.aidemos/catalogue) in the official MCP Registry

## Add it to your client

### Claude Code (CLI)

```bash
claude mcp add --transport http aidemos https://mcp.aidemos.com/mcp
```

### Cursor

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "aidemos": {
      "url": "https://mcp.aidemos.com/mcp"
    }
  }
}
```

### VS Code / Codex & other clients (via mcp-remote)

For clients that speak stdio, bridge to the remote server:

```json
{
  "mcpServers": {
    "aidemos": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.aidemos.com/mcp"]
    }
  }
}
```

### Claude Desktop

Settings → Connectors → Add custom connector → URL `https://mcp.aidemos.com/mcp`.

## Tools (16 verbs)

| Tool | What it does |
|---|---|
| `search` | Keyword / semantic / hybrid search across the whole catalogue |
| `list_use_cases` | List how-to use-case guides |
| `list_rankings` | List "best X" ranking pages |
| `list_tools` | List AI-tool pages |
| `list_compares` | List head-to-head comparison pages |
| `list_toolkits` | List curated toolkit bundles |
| `list_personas` | List personas with per-type page counts |
| `list_categories` | List the category vocabulary in use |
| `tools_in_ranking` | Ranked tools (rank + badge) for a ranking |
| `rankings_for_tool` | Every ranking a given tool appears in |
| `get_persona` | Everything tagged to a persona |
| `get_tool` | Full tool detail (scores, pricing, review) |
| `get_ranking` | Full ranking detail (criteria, verdicts, winner) |
| `get_use_case` | Full use-case guide |
| `get_evidence` | Query the evidence graph — cells + real artifacts |
| `compare_tools` | Evidence-aligned, same-input comparison of two tools |

## Quick test

```bash
curl -s -X POST https://mcp.aidemos.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## About

Built by [FutureSmart AI](https://futuresmart.ai). The catalogue and this MCP server are part of
[AI Demos](https://aidemos.com) — structured, evidence-first intelligence about AI tools.
