# Litmiq MCP Security Server

Remote Model Context Protocol (MCP) server from [Litmiq](https://litmiq.com/) for checking public MCP server and AI agent repositories and reviewing MCP client configurations before you connect them.

- Endpoint: `https://litmiq.com/api/mcp` (Streamable HTTP, JSON-RPC 2.0, v2.1.0)
- Authentication: none. No API key is needed.
- Rate limits: no hard per-minute or per-day quota is enforced beyond fair use (standard Cloudflare edge protections apply).
- Docs: https://litmiq.com/mcp
- Official MCP Registry: `com.litmiq/litmiq`

Findings and grades (0-100, A+ to F) are summaries of matched pattern-based static review rules, not proof of exploitability and not an assurance of safety or certification.

## Tools

All 7 tools are annotated `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`.

| Tool | `openWorldHint` | What it does |
| --- | --- | --- |
| `scan_repo` | `true` | Runs a live static security scan on a public GitHub MCP server or AI agent repository (fetches up to 12 public files from GitHub) and returns a 0-100 score, an A+ to F grade, severity counts, findings with file paths, the scorecard URL and badge markdown. |
| `get_scorecard` | `true` | Looks up a repository's pre-computed scorecard in the Litmiq Security Index, and falls back to a live scan if it is not indexed yet. |
| `search_security_index` | `true` | Searches and filters the public Litmiq Security Index of graded MCP server and AI agent repositories by name, grade or topic. |
| `get_benchmark_stats` | `true` | Returns aggregate statistics from the Litmiq MCP & AI Agent Security Benchmark. |
| `check_mcp_config` | `false` | Reviews an MCP client configuration JSON (`claude_desktop_config.json`, `.cursor/mcp.json`, `.mcp.json`, `.vscode/mcp.json`, etc.; up to 40,000 characters) for hardcoded secrets, unpinned runners, non-local HTTP URLs and similar review signals. Replace plaintext secrets with placeholders before calling. |
| `compare_servers` | `false` | Compares 2 to 4 repositories from the public Litmiq Security Index side by side (grade, score, findings and category signals). |
| `check_lethal_trifecta` | `false` | Checks whether a set of MCP servers used in one session combines private data access, untrusted content and external communication. |

The scanner never executes the code it reads and does not contact third-party live endpoints beyond reading public GitHub repository files for `scan_repo`.

## Connect

### Claude Code plugin

Adds the Litmiq tools and a skill that checks a server before you connect it. Inside Claude Code:

```text
/plugin marketplace add litmiq/mcp-security-server
/plugin install litmiq@litmiq
```

Then ask "Is microsoft/playwright-mcp safe to connect?" or run `/litmiq:check-mcp-server`.

To add only the server, without the plugin:

```bash
claude mcp add --transport http litmiq https://litmiq.com/api/mcp
```

### Gemini CLI extension

```bash
gemini extensions install https://github.com/litmiq/mcp-security-server
```

### Cursor and other clients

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

## Privacy and Data Egress

- `scan_repo`, `get_scorecard`, `search_security_index`, `get_benchmark_stats`, and `compare_servers` send the repository name (`owner/repo`) or search text to `https://litmiq.com/api/mcp`. For `scan_repo`, the hosted service fetches up to 12 public files from GitHub.
- `check_mcp_config` transmits up to 40,000 characters of the MCP client configuration JSON you pass to `https://litmiq.com/api/mcp`. Replace any plaintext secrets or tokens with placeholders before calling.
- `check_lethal_trifecta` transmits the session's server list to `https://litmiq.com/api/mcp`.
- See the [privacy policy](https://litmiq.com/privacy).

## Example prompts

- "Scan modelcontextprotocol/servers with Litmiq and summarize the high-severity findings."
- "What grade does the Litmiq Security Index give this MCP server?"
- "Compare modelcontextprotocol/servers and microsoft/playwright-mcp with Litmiq."
- "Show the Litmiq benchmark stats for MCP server security."

## Related

- Free web scanner: https://litmiq.com/
- Security Index: https://litmiq.com/directory/
- Benchmark report: https://litmiq.com/report/mcp-security-2026/
- MCP security checklist: https://litmiq.com/mcp-security-checklist/
- GitHub Action: https://github.com/litmiq/mcp-security-scanner
- VS Code and Cursor extension: https://github.com/litmiq/vscode-litmiq
- Privacy: https://litmiq.com/privacy
- Terms: https://litmiq.com/terms

## License

MIT
