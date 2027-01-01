# Litmiq MCP & AI Agent Security Server

Litmiq is a security grading and monitoring platform for Model Context Protocol (MCP) servers and AI agents. It scans repositories for static security review signals, publishes A+ to F scorecards and an open specification, enforces runtime tool-call policy with Guard, and monitors teams' MCP inventories continuously.

## Live Endpoints

- **Public MCP server (Streamable HTTP, no API key required):** `https://litmiq.com/api/mcp`
- **Workspace MCP server (OAuth for monitored repos):** `https://app.litmiq.com/mcp`
- **Public Grades REST API:** `https://litmiq.com/api/v1/grade` (OpenAPI: `https://litmiq.com/openapi.json`)
- **Official MCP Registry ID:** `com.litmiq/litmiq` (v2.1.0)

## Available Tools

- `scan_repo`: Scan any public GitHub MCP server or AI agent repository live and return its MCP-Score grade (A+ to F) and findings.
- `get_scorecard`: Retrieve an indexed repository's full scorecard, rule breakdown, and README badge markdown.
- `search_security_index`: Filter the Litmiq Security Index by keyword, grade, or language.
- `get_benchmark_stats`: Return current ecosystem-wide MCP security statistics.
- `compare_servers`: Compare 2 to 4 indexed repositories side by side.
- `check_lethal_trifecta`: Check whether a set of MCP servers combines private data access, untrusted input, and external egress.

## Client Configuration

### Claude Desktop / Cursor / VS Code

```json
{
  "mcpServers": {
    "litmiq": {
      "url": "https://litmiq.com/api/mcp"
    }
  }
}
```

### Open Standard and Datasets

- Specification: [MCP-Score v1.0](https://github.com/litmiq/mcp-score) and https://litmiq.com/methodology/
- Hugging Face Dataset: https://huggingface.co/datasets/litmiq/mcp-security-index
- Kaggle Dataset: https://www.kaggle.com/datasets/litmiq/litmiq-mcp-and-ai-agent-security-index

> Findings are static review signals for human review, not a certification or audit.
