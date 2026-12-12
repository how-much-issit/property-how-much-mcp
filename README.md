# Property How Much MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-how-much-issit-property-how-much-mcp-e460f5cc/badge.svg)](https://www.tensorblock.co/mcp/servers/github-how-much-issit-property-how-much-mcp-e460f5cc)

**[propertyhowmuch.sg/mcp](https://www.propertyhowmuch.sg/mcp)**: ask your AI app what Singapore condos and ECs really sold for.

Property How Much has the sale prices of every Singapore private condo and executive condo (EC), from URA's records of private home sales, updated daily. This repository holds the plugin files for the AI apps that take plugins. The server itself is remote:

```
https://mcp.propertyhowmuch.sg/mcp
```

- Transport: streamable HTTP
- Sign-in: OAuth with a Property How Much account. You need no API key. A free account comes with free lookups; Lite and Premium have no limit.
- Data: private condos and ECs only. No HDB flats, landed homes or rents.

## What you can ask

- "What did Clavon sell for this year, by bedroom type?"
- "Freehold condos near Bukit Batok MRT, cheapest $psf first."
- "How did resales at The Clement Canopy do? How many sold at a loss?"
- "Compare Parc Esta and Treasure at Tampines."
- "Condos with TOP in 2027 in District 19."

## Tools

| Tool | What it does |
| --- | --- |
| `search` | Reads your words: one condo gives its prices; a set gives each condo's figures; a place name gives the choices with typed ids |
| `get` | One condo or place by its id |
| `analyze` | Ranks, filters and sums up a set of condos, or gives the profit and loss of its resales by year bought, year sold, years held or bedrooms |
| `compare` | Two condos or two places side by side |
| `history` | The sales of one unit (Premium) |

All tools are read-only.

## Install

### Claude Code

```
/plugin marketplace add how-much-issit/property-how-much-mcp
/plugin install property-how-much@property-how-much
```

Or add the server alone: `claude mcp add --transport http property-how-much https://mcp.propertyhowmuch.sg/mcp`, then type `/mcp` to sign in.

### Claude (web, desktop and mobile)

Settings → Connectors → Add custom connector. Paste `https://mcp.propertyhowmuch.sg/mcp`, then sign in.

### Cursor

Add this repository as a plugin, or add the server to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "property-how-much": { "url": "https://mcp.propertyhowmuch.sg/mcp" } } }
```

### GitHub Copilot CLI

```
copilot plugin install how-much-issit/property-how-much-mcp
```

Copilot reads `plugin.json` and `mcp.json` (the Agent Plugins format). The server asks you to sign in with your Property How Much account.

### VS Code

[Install in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522property-how-much%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.propertyhowmuch.sg%252Fmcp%2522%257D) or [install in VS Code Insiders](https://vscode.dev/redirect?url=vscode-insiders%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522property-how-much%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.propertyhowmuch.sg%252Fmcp%2522%257D). VS Code opens the server's details; select Install, then sign in.

Or add it to `.vscode/mcp.json`:

```json
{ "servers": { "property-how-much": { "type": "http", "url": "https://mcp.propertyhowmuch.sg/mcp" } } }
```

### Gemini CLI

```
gemini extensions install https://github.com/how-much-issit/property-how-much-mcp
```

Then run `/mcp auth property-how-much`.

### Codex

```
codex mcp add property-how-much --url https://mcp.propertyhowmuch.sg/mcp
codex mcp login property-how-much
```

### Muse Code

Add to `~/.config/muse/settings.json` (it must contain `"schema_version": 1`):

```json
{ "mcp_servers": { "property-how-much": { "transport": "streamable_http", "url": "https://mcp.propertyhowmuch.sg/mcp" } } }
```

Then run `muse mcp login property-how-much`.

### Raycast

Run the **Install MCP Server** command. Choose the HTTP transport, enter `https://mcp.propertyhowmuch.sg/mcp`, save, then select **Sign In**.

### Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=property-how-much&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.propertyhowmuch.sg%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

Select the badge to add the server to Kiro, then sign in when Kiro asks.

### ChatGPT, Perplexity, Windsurf, Cline and more

The steps for each app are on [propertyhowmuch.sg/mcp](https://www.propertyhowmuch.sg/mcp#connect).

## Files

| File | For |
| --- | --- |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` | Claude Code plugin |
| `plugin.json`, `mcp.json` | Agent Plugins format: GitHub Copilot, VS Code and other clients that read it |
| `.cursor-plugin/plugin.json`, `mcp.json` | Cursor plugin |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extension |
| `skills/singapore-condo-prices/SKILL.md` | The skill that tells the AI which tool to call |
| `server.json` | The entry in the official MCP Registry (`sg.propertyhowmuch/property-how-much`) |
| `llms-install.md` | Install steps for agents such as Cline |

## Links

- How to connect each app: https://www.propertyhowmuch.sg/mcp
- Privacy policy: https://www.propertyhowmuch.sg/privacy-policy
- Terms: https://www.propertyhowmuch.sg/tos
- Contact: hello@propertyhowmuch.sg

## License

MIT, for the files in this repository. The data stays with Property How Much.
