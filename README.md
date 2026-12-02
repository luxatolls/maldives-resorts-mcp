<p align="center"><img src="logo.png" width="120" height="120" alt="LuxAtolls"></p>

# LuxAtolls Maldives Resorts: MCP server

A public, read-only [Model Context Protocol](https://modelcontextprotocol.io/) server from LuxAtolls. LuxAtolls, the publisher of this plugin, runs [luxatolls.com](https://luxatolls.com/), a commercial Maldives resort comparison and booking site. It gives an AI assistant the facts on every Maldives resort on LuxAtolls: the starting price each resort page shows, the transfer from Malé and its cost, meal plans, villa types, house-reef ratings, marine life, review ratings and who each resort suits. It also covers restaurant menus with prices, atoll guides, flights to Malé and the resorts that have not opened yet. No account, no key, no cost.

This repository holds no server code. It has the plugin package (`plugin.json`, `mcp.json`, a Claude Code manifest), a trip-planning skill and the registry entry (`server.json`). LuxAtolls hosts the server.

- **Endpoint:** `https://luxatolls.com/api/mcp`
- **Transport:** Streamable HTTP, plain JSON answers, no sessions
- **Protocol:** 2026-07-28, and the `initialize` handshake of 2025-11-25, 2025-06-18 and 2025-03-26
- **Authentication:** none
- **Registry name:** `com.luxatolls/resorts`
- **Server card:** <https://luxatolls.com/api/mcp/server-card>
- **Documentation:** <https://luxatolls.com/mcp/>

Quick check from a terminal:

```sh
curl -s https://luxatolls.com/api/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Connect

Each app's menus change from time to time. Wherever an app adds a remote MCP server, the address is `https://luxatolls.com/api/mcp`, the transport is Streamable HTTP (often just "HTTP"), and there is nothing to sign in to.

### Claude

Add a custom connector in Claude's connector settings with the name `LuxAtolls` and the URL `https://luxatolls.com/api/mcp`, and leave authentication off. Then turn it on for a chat.

### ChatGPT

Where your plan allows custom MCP servers, add one with the URL `https://luxatolls.com/api/mcp` and no authentication, then choose it from the tools in a new chat.

### Claude Code

Add the server:

```sh
claude mcp add --transport http luxatolls https://luxatolls.com/api/mcp
```

Or install it as a plugin, with the trip-planning skill:

```sh
claude plugin marketplace add luxatolls/maldives-resorts-mcp
claude plugin install luxatolls@luxatolls
```

### Cursor

Add the server to `~/.cursor/mcp.json`, or to `.cursor/mcp.json` for one project:

```json
{
  "mcpServers": {
    "luxatolls": {
      "url": "https://luxatolls.com/api/mcp"
    }
  }
}
```

### VS Code

Run `MCP: Add Server` from the Command Palette, choose HTTP and paste the address. Or add it to `.vscode/mcp.json`:

```json
{
  "servers": {
    "luxatolls": {
      "type": "http",
      "url": "https://luxatolls.com/api/mcp"
    }
  }
}
```

### Codex

Add it to `~/.codex/config.toml`:

```toml
[mcp_servers.luxatolls]
url = "https://luxatolls.com/api/mcp"
```

### Gemini CLI

Add it to `~/.gemini/settings.json`. Use `httpUrl`, which is Streamable HTTP:

```json
{
  "mcpServers": {
    "luxatolls": {
      "httpUrl": "https://luxatolls.com/api/mcp"
    }
  }
}
```

### Hermes Agent and other Agent Plugins clients

This repository is an [Agent Plugins](https://agent-plugins.org/) v1 package (`plugin.json`, `mcp.json` and `skills/`). In Hermes Agent:

```sh
hermes plugins install luxatolls/maldives-resorts-mcp --no-enable
hermes plugins enable luxatolls
```

The package marks the server as untrusted, so Hermes asks before any tool call that is not annotated read-only. Every LuxAtolls tool is annotated read-only.

## Tools

All eleven only read.

| Tool | What it answers |
| --- | --- |
| `search_resorts` | Shortlist by atoll, hotel group, star rating, transfer, meal plan, who the resort suits, house-reef rating, marine life, a ceiling on the starting price, and free text. |
| `get_resort` | One resort's facts as its page states them: starting price and basis, transfer and its cost, meal plans and supplements, villa types, restaurants and bars, reef and marine life, facilities, reviews, awards and who it suits. FAQs on request. |
| `resolve_resort` | A resort name as someone wrote it, misspelled or former, turned into slugs with a match score. |
| `compare_resorts` | Two to six resorts side by side, with the restaurant and bar counts each resort page states. |
| `similar_resorts` | The resort page's own picks first, then the nearest by style or by distance. |
| `list_atolls` | The atolls with resorts, their lowest starting price and how they are reached. |
| `get_atoll` | One atoll's guide: transfers and their cost, what it is known for, its season, its resorts. |
| `list_menus` | The resort restaurant menus LuxAtolls has transcribed, with their range of dish prices. |
| `get_menu` | One restaurant's menu: dishes and prices, set menus, notes, the resort's source and the month captured. |
| `list_new_resorts` | The announced resorts not yet open: expected opening, status, what is confirmed and what is unknown. |
| `get_flights` | Flights to Malé from the cities LuxAtolls covers: fastest journey, nonstops, routings, fares, tips. |

Every resort, menu, atoll and flight guide in an answer carries the address of its page on luxatolls.com.

## Example questions

1. "Which Maldives resorts under $600 a night can I reach by speedboat and have a house reef rated 8 or higher?"
2. "Compare Soneva Jani and JOALI Maldives on price, transfer, dining and house reef."
3. "Where in Baa Atoll can I stay to see manta rays, and when is the season?"
4. "Which Maldives resorts have a Japanese restaurant, and what do the dishes cost at Zuma at Waldorf Astoria?"
5. "What is the fastest way from New York to the Maldives, and will I land in time for a seaplane?"
6. "Which new Maldives resorts are due to open in 2027, and how firm are the dates?"

## Prices

One price per resort: the starting price its LuxAtolls page shows, in US dollars per villa per night, with its basis. Other villas, dates, offers and availability are priced in a quote at <https://luxatolls.com/quote/>. Menu, meal-plan and transfer prices are a guide, as the pages say: resorts can change them.

## What it does not do

It cannot book, hold or change anything, and it gives no prices for particular dates and no availability. For those, [ask LuxAtolls for a quote](https://luxatolls.com/quote/). Please do not send personal or payment details to these tools.

## Skill

`skills/luxatolls-maldives-trip-planner/SKILL.md` teaches an assistant to plan a Maldives resort holiday with these tools: which tool answers which question, how to read the prices, transfers and reef ratings, and when to hand over for a quote. It needs the server above connected.

Install it with the [skills CLI](https://skills.sh/):

```sh
npx skills add luxatolls/maldives-resorts-mcp
```

The Claude Code plugin above includes it.

## Limits

- Up to 120 requests a minute from one address. Past that the server answers `429` with a `Retry-After` header.
- Requests of up to 64 KB.

## Privacy

The server counts its use (the day, the tool, and the name the client application gives itself) and keeps nothing about the person asking: no address, and not what was asked. Requests pass through the hosting provider's logs like every page of the site. See the [privacy policy](https://luxatolls.com/privacy-policy/) and [terms and conditions](https://luxatolls.com/terms-conditions/).

## Links

- Website: [luxatolls.com](https://luxatolls.com/)
- MCP documentation: [luxatolls.com/mcp](https://luxatolls.com/mcp/)
- Quote: [luxatolls.com/quote](https://luxatolls.com/quote/)
- Contact: hello@luxatolls.com

The MIT license covers the files in this repository, not the data the server returns. Product names belong to their owners; LuxAtolls is not affiliated with Anthropic, OpenAI, Anysphere, Microsoft, Google or Nous Research.
