# Litmiq MCP Security Server

Remote Model Context Protocol (MCP) server from [Litmiq](https://litmiq.com/) for checking public MCP server and AI agent repositories before you connect them.

- Endpoint: `https://litmiq.com/api/mcp` (Streamable HTTP, JSON-RPC 2.0)
- Authentication: none. No API key is needed.
- Docs: https://litmiq.com/mcp
- Official MCP Registry: `com.litmiq/litmiq`

Findings are pattern-based static review signals, not proof of exploitability and not a certification.

## Tools

| Tool | What it does |
| --- | --- |
| `scan_repo` | Runs a live static security scan on a public GitHub MCP server or AI agent repository and returns a 0-100 score, an A+ to F grade, severity counts, findings with file paths, the scorecard URL and badge markdown. |
| `get_scorecard` | Looks up a repository's scorecard in the Litmiq Security Index, and falls back to a live scan if it is not indexed yet. |
| `search_security_index` | Searches the Litmiq Security Index of public MCP server and AI agent repositories by name, grade or topic. |
| `get_benchmark_stats` | Returns aggregate statistics from the Litmiq MCP security benchmark. |

The scanner reads public repository files only. It never executes the code it reads and does not contact third-party live endpoints.

## Connect

Claude Code:

```bash
claude mcp add --transport http litmiq https://litmiq.com/api/mcp
```

Cursor (`.cursor/mcp.json`), or any client that supports remote Streamable HTTP servers:

```json
{
  "mcpServers": {
    "litmiq": {
      "url": "https://litmiq.com/api/mcp"
    }
  }
}
```

Clients that only support local stdio servers can bridge to the remote endpoint with `mcp-remote`:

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

## Example prompts

- "Scan modelcontextprotocol/servers with Litmiq and summarize the high-severity findings."
- "What grade does the Litmiq Security Index give this MCP server?"
- "Show the Litmiq benchmark stats for MCP server security."

## Related

- Free web scanner: https://litmiq.com/
- Security Index: https://litmiq.com/directory/
- Benchmark report: https://litmiq.com/report/mcp-security-2026/
- MCP security checklist: https://litmiq.com/mcp-security-checklist/
- GitHub Action: https://github.com/litmiq/mcp-security-scanner
- Privacy: https://litmiq.com/privacy
- Terms: https://litmiq.com/terms

## License

MIT
