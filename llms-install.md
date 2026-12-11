# Install the Property How Much MCP server

It is a remote server. There is nothing to download or build, and it needs no API key.

- Address: `https://mcp.propertyhowmuch.sg/mcp`
- Transport: streamable HTTP
- Sign-in: OAuth 2.1 with a Property How Much account. The client registers itself (dynamic client registration or a client ID metadata document). A free account works.

Add it to the MCP settings of the client:

```json
{
    "mcpServers": {
        "property-how-much": {
            "type": "streamableHttp",
            "url": "https://mcp.propertyhowmuch.sg/mcp"
        }
    }
}
```

Then start the sign-in from the client (for Cline: open MCP Servers, select property-how-much, then Authenticate). The browser opens the Property How Much sign-in page. After the sign-in, the tools `search`, `get`, `analyze`, `compare` and `history` are ready.

To check it: ask "What did Clavon condo sell for this year?"
