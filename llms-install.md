# Install Litmiq MCP Security Server

Litmiq is a remote MCP server. There is nothing to clone or build.

1. Add this to the MCP settings:

```json
{
  "mcpServers": {
    "litmiq": {
      "url": "https://litmiq.com/api/mcp"
    }
  }
}
```

If the client only supports stdio servers, use:

```json
{
  "mcpServers": {
    "litmiq": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://litmiq.com/api/mcp"]
    }
  }
}
```

2. No API key or environment variable is required.
3. Verify by asking: "Use Litmiq to scan modelcontextprotocol/servers".
